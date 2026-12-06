---
type: generation-workflow
title: 사용자 일별 덱 사전 생성
description: 사용자 타임존의 새벽에 최근 활동 사용자의 오늘 덱을 Cloud Tasks로 생성해 첫 화면의 GitHub·AI 대기를 줄이는 서버 워크플로를 설명한다. 대상 선정, 앱과의 저장 경쟁, 완료 기록 및 재시도 경계를 다룬다.
tags: [flashcard, scheduler, cloud-tasks, firestore]
sources:
  - id: openwiki-source-38581190ff5761f7869b5cfa
    resource: repo://app/src/features/flashcard/model/useTodayFlashcards.ts
  - id: openwiki-source-60b51f83565a4de6497fc329
    resource: repo://firestore.rules
  - id: openwiki-source-5a4dfd84d0c43f8e8e449364
    resource: repo://functions/src/flashcard-deck-size.ts
  - id: openwiki-source-bcaca72a0469dfd8f568b3ca
    resource: repo://functions/src/flashcard-pregeneration.ts
  - id: openwiki-source-94f067e411507438068e4aeb
    resource: repo://functions/src/index.ts
  - id: openwiki-source-7b16b1573c8ef4417ee924bc
    resource: repo://functions/src/timezone.ts
generated: { by: "openwiki/0.7.0", at: "2026-12-06T22:07:19.319Z" }
verified:
  - by: openwiki/0.7.0
    at: 2026-12-06T22:07:19.319Z
---

## 목적과 경계

앱의 `useTodayFlashcards`는 먼저 `users/{uid}/flashcards/{YYYY-MM-DD}`에서 현재 언어 덱을 읽는다. 없으면 반대 언어 덱을 번역해 채우고, 양쪽 덱이 모두 없을 때만 브라우저가 저장소별·복습 날짜별 GitHub 조회와 AI 생성을 수행한다. 사전 생성은 이 **캐시 미스의 첫 화면 대기**를 줄이기 위해 사용자의 현지 날짜가 바뀐 뒤 서버가 같은 날짜 문서의 덱을 먼저 채우는 보완 경로다. 사전 생성 대상이 아니거나 생성에 실패해도 앱의 즉시 생성 경로는 그대로 작동한다. 생성 경로와 언어 전환의 우선순위는 [카드 생성 경로](generation-paths.md)를 참고한다.

앱은 열릴 때 현재 표시 언어(`ko` 또는 `en`)와 브라우저가 보고한 IANA 시간대를 `users/{uid}`에 best-effort로 동기화한다. 서버는 이 값으로 `dateKey`와 카드 언어를 정하고, `Intl`로 현지 날짜 경계를 계산한다. 따라서 복습 대상일의 커밋 조회 범위는 현지 자정부터 다음 자정 직전까지이며 서머타임 전환일에도 해당 시간대의 경계를 따른다.

- **공유 덱 문서:** 서버는 선택 언어의 `data_ko` 또는 `data_en`만 병합 저장한다. 단, 어느 언어든 비어 있지 않은 덱이 있으면 생성하지 않는다. 나머지 언어를 나중에 채우는 책임은 앱의 번역 경로에 있다.
- **서버 전용 완료 상태:** `flashcardPregeneration/{uid}`는 사용자·날짜의 처리가 확정됐음을 기록한다. 이 컬렉션에는 클라이언트 접근을 허용하는 Firestore 규칙이 없으므로 Admin SDK만 읽고 쓴다. 소유권 경계는 [Firestore 데이터 경계](../architecture/firestore-data-boundary.md)를 참고한다.
- **공유 생성 계약:** Free는 `[1, 7]`, Pro는 `[1, 7, 30]`일 전을 대상으로 한다. 서버는 저장 전 `fitFlashcardDeckToBudget`으로 덱을 축소한다. 크기 예산과 양 언어 덱의 공존 규칙은 [덱 문서 크기 예산](deck-size-budget.md)에 있다.

## 스케줄러, 큐, 저장 경쟁

`functions/src/index.ts`는 `scheduleFlashcardPregeneration`과 `pregenerateUserFlashcards`를 배포한다. 전자는 `asia-northeast3`에서 매시 정각(`0 * * * *`) 실행되어 대상만 Cloud Tasks에 넣고, 후자는 사용자 한 명의 GitHub·AI 작업과 저장을 맡는다. Functions 전역 인스턴스 상한은 10개이고 큐의 동시 디스패치는 5개다. 저장소는 규칙상 최대 5개이고 Pro의 복습 날짜는 최대 3개이므로, 태스크 하나는 최대 15개 조합을 병렬로 처리할 수 있다. 이 제한은 OpenAI 호출량과 비용을 조절하는 운영 경계다.

```mermaid
sequenceDiagram
  participant Scheduler as 매시 스케줄러
  participant Users as Firestore users
  participant Status as 완료 기록
  participant Queue as Cloud Tasks
  participant Task as 사용자 태스크
  participant Deck as 날짜 덱
  participant App as 앱 즉시 생성

  Scheduler->>Users: 언어·시간대·저장소 조회
  Scheduler->>Scheduler: 현지 새벽, 완료 없음, 최근 활동 선별
  Scheduler->>Status: 같은 dateKey 완료 기록 일괄 조회
  Scheduler->>Queue: uid, dateKey, localHour 등록
  Queue->>Task: 최대 동시 5개로 디스패치
  Task->>Status: 이미 같은 날짜 완료인지 확인
  Task->>Users: 설정과 GitHub 토큰 확인
  Task->>Deck: 어느 언어든 기존 덱인지 확인
  par 앱과 태스크가 함께 시작
    App->>Deck: 즉시 생성 결과 저장
  and 서버 생성
    Task->>Task: 저장소와 복습 날짜 조합 병렬 생성
  end
  Task->>Deck: 트랜잭션에서 덱 재확인
  alt 서버가 먼저 저장
    Task->>Deck: 언어 필드 병합 저장
    Task->>Status: saved 기록
  else 앱이 먼저 저장했거나 기존 덱 존재
    Task->>Status: exists 기록
  else 빈 결과이며 실패 없음
    Task->>Status: empty 기록
  else 설정 또는 GitHub 인증 문제
    Task->>Status: unavailable 기록
  else 일시 오류 또는 부분 실패로 빈 결과
    Task-->>Queue: 예외로 재시도 요청
  end
```

*스케줄러의 대상 선정, 제한된 큐 실행, 앱과 서버의 저장 경쟁, 그리고 확정 결과와 재시도 분기를 보여 준다.*

### 대상 선정: 비용과 정확성의 두 단계

스케줄러는 `users`에서 `language in ["ko", "en"]`인 문서의 `timezone`, `language`, `repositories`만 읽는다. 다음 조건을 모두 통과한 사용자를 **큐 후보**로 만든다.

1. `timezone`은 런타임이 인식하는 IANA 시간대이고, 언어는 `ko` 또는 `en`이며, 선택 저장소가 하나 이상이어야 한다. 시간대 또는 언어가 없으면 언어와 현지 날짜를 추측하지 않는다.
2. 스케줄 시각을 사용자의 현지 시각으로 바꿨을 때 0시 이상 6시 미만이어야 한다. 자정 한 번이 아닌 6시간 창이므로 스케줄러나 큐가 한 시각을 놓쳐도 다음 정각에 따라잡을 수 있다.
3. 완료 기록의 `dateKey`가 후보의 현지 오늘과 같으면 제외한다. 완료 기록은 사용자당 한 문서이며 최대 100개씩 `getAll`로 확인한다.
4. Firebase Auth의 `lastRefreshTime`을 우선하고 없으면 `lastSignInTime`을 사용해, 기준 시각에서 최근 7일 이내 활동한 사용자만 남긴다. 열린 앱의 토큰은 주기적으로 갱신되므로 별도 활동 필드 없이 유휴 계정의 GitHub·AI 비용을 피한다.

`githubToken`은 스케줄러의 선택 필드에는 포함되지 않으므로 큐 후보 단계에서는 확인하지 않는다. 태스크가 사용자 문서를 다시 읽을 때 비어 있지 않은 문자열 토큰까지 확인하며, 없으면 GitHub·AI 호출을 하지 않고 `unavailable`으로 확정한다. 즉 실제 생성 가능 대상은 유효 시간대·언어·저장소, 새벽 창, 미완료 상태, 최근 활동, GitHub 토큰을 모두 만족해야 한다. 토큰 자체의 GitHub 접근과 401 의미는 [GitHub 접근](../integrations/github-access.md)을 참고한다.

등록 본문은 `uid`, 현지 `dateKey`, `localHour`이고 ID는 `${uid}-${dateKey}-h${localHour}`다. 같은 정각의 스케줄러 재실행은 `functions/task-already-exists`를 성공적으로 건너뛰므로 중복 등록하지 않는다. 다음 정각에는 다른 ID를 쓰므로 아직 완료되지 않은 사용자를 다시 등록할 수 있다. enqueue 실패가 하나라도 있으면 스케줄러는 예외를 던진다. 스케줄러 자체는 최대 3회, 최소 60초·최대 1,800초 간격으로 재시도하며, 결정적 ID 덕분에 이미 넣은 태스크도 안전하다.

## 태스크의 생성과 저장 규칙

태스크는 시작 시 완료 기록을 다시 확인한다. 이전 시각의 태스크가 늦게 완료된 뒤 다음 시각 태스크가 도착한 경우를 막기 위함이다. 이어 사용자 문서에서 설정과 `githubToken`을 읽는다. 설정 또는 토큰이 없으면 재시도로 바뀌지 않는 상태로 보고 `unavailable`을 기록하고 종료한다.

설정된 저장소별로 병렬 실행하고, 각 저장소 안에서도 복습 날짜별로 병렬 실행한다. 브랜치가 설정되지 않았으면 GitHub 기본 브랜치를 조회하되, 일반 조회 실패는 브랜치를 생략해 GitHub 기본값 조회로 계속한다. 각 조합은 사용자 시간대의 해당 하루에서 변경 파일이 있는 첫 커밋을 찾고, 상세 커밋의 diff를 공용 `generateFlashcardItems`에 보낸다. GitHub 401은 `GitHubAuthError`로 구분한다. GitHub 조회, diff 형식, OpenAI Structured Outputs 계약은 [카드 생성 경로](generation-paths.md)를 참고한다.

일반 읽기는 불필요한 AI 호출을 줄이고, 저장 트랜잭션의 재검사는 앱과의 경쟁에서 데이터 손실을 막는다. `hasDeck`은 `data_ko`와 `data_en` 중 하나라도 비어 있지 않은 배열인지 검사한다.

1. 일반 읽기에서 기존 덱을 발견하면 AI 호출 없이 `exists`를 기록한다.
2. 생성 결과가 있으면 덱 크기를 맞춘 뒤 트랜잭션 안에서 다시 `hasDeck`을 검사한다. 여전히 없을 때만 선택 언어 필드를 `{merge: true}`로 저장하고 `saved`를 기록한다.
3. 트랜잭션 사이에 앱이 먼저 저장했다면 트랜잭션은 쓰지 않고 `false`를 반환하며 태스크는 `exists`를 기록한다. 따라서 서버는 앱이 생성한 어느 언어 덱도 덮어쓰지 않는다.

이 마지막 재검사는 최적화가 아니라 불변식이다. 사전 생성의 일반 읽기와 앱의 캐시 미스 판정 사이에는 시간이 있으므로, 일반 읽기만으로는 앱이 먼저 저장한 덱을 보호할 수 없다.

## 완료 기록과 실패 의미

덱 문서가 없다는 사실만으로는 **카드가 될 커밋이 없었다**는 것과 **아직 생성하지 않았거나 실패했다**는 것을 구별할 수 없다. 전자를 완료로 취급하지 않으면 커밋 없는 활성 사용자를 매시 다시 조회·생성한다. 반대로 후자를 완료로 취급하면 일시 장애 뒤 덱이 그날 영구히 비게 된다. 그래서 작업이 확정적으로 끝난 경우에만 별도 완료 기록에 `{ dateKey, outcome, updatedAt }`를 쓴다.

| `outcome` | 확정 의미 | 이후 처리 |
|---|---|---|
| `saved` | 축소한 카드 덱을 서버가 저장했다 | 같은 날짜 후보에서 제외 |
| `exists` | 앱 또는 다른 경로가 먼저 비어 있지 않은 덱을 저장했다 | 같은 날짜 후보에서 제외 |
| `empty` | 모든 조합이 정상적으로 끝났지만 카드가 하나도 없었다 | 커밋 없음으로 확정하고 같은 날짜 후보에서 제외 |
| `unavailable` | 설정·GitHub 토큰이 없거나 GitHub 토큰이 무효다 | 재시도해도 바뀌지 않는 문제로 보고 같은 날짜 후보에서 제외 |

조합별 일반 오류는 로그를 남기고 다른 조합을 계속 생성하며 `failedCount`를 올린다. 모든 결과가 비었고 실패도 없을 때만 `empty`다. 일부 조합이 실패한 채 덱이 비었으면 실패한 조합에 카드가 될 커밋이 있었을 수 있으므로 완료 기록을 쓰지 않고 예외를 던진다. GitHub 인증 오류는 결정적 실패로 `unavailable`으로 끝낸다. 그 밖에 OpenAI·GitHub 네트워크·파싱 같은 오류가 태스크까지 전파되면 Cloud Tasks가 최대 3회, 최소 120초 backoff로 재시도한다. 세 번 모두 실패해도 완료 기록이 없으므로 새벽 창 안의 다음 정각 스케줄러가 새 ID의 태스크를 다시 넣을 수 있다.

카드가 일부라도 만들어진 경우에는 부분 실패 수가 있어도 그 덱을 저장하고 `saved`로 완료한다. 이는 사용 가능한 첫 화면 결과를 보존하는 선택이다. 반대로 **부분 실패 + 빈 결과**만 미처리로 남기는 것이 빈 덱과 실패를 혼동하지 않는 핵심 불변식이다.

## 변경 및 운영 점검

- 시간대·언어 동기화는 앱의 best-effort `updateDoc`이다. `users` 규칙은 두 필드를 클라이언트 허용 목록과 형식 검증에 포함한다. 필드명이나 허용 언어를 바꾸면 앱, 규칙, 서버의 `readPregenerationSettings`를 함께 바꾼다.
- 복습 간격, `FlashcardData` 메타데이터, 덱 축소 정책은 앱과 Functions에 복제돼 있다. 한쪽만 바꾸면 즉시 생성과 사전 생성이 같은 날짜 문서에 다른 계약의 데이터를 기록한다.
- 큐 이름은 `pregenerateUserFlashcards` export 이름과 큐 경로가 일치해야 한다. 리전, 동시 실행 수, 540초 timeout, 재시도 값은 비용·OpenAI 속도 제한·새벽 창 완료율의 trade-off이므로 부하 근거 없이 따로 조정하지 않는다.
- 배포 전 Functions를 빌드·정적 검사한다. Emulator와 배포 절차는 [로컬 개발 및 배포](../operations/local-development-and-deployment.md)를 따른다.

```bash
pnpm --prefix functions run lint
pnpm --prefix functions run build
```

현재 `functions/`와 `app/`에는 전용 테스트 파일이 없다. 이 워크플로를 변경할 때는 Emulator 또는 의존성 mock으로 최소한 다음을 검증하는 테스트를 추가하는 것이 안전하다: 시간대 경계와 서머타임 날짜 범위, 7일 활동 필터와 완료 사용자 제외, 같은 태스크 ID의 멱등 등록, 앱 저장과 트랜잭션 저장의 경쟁, `empty`와 부분 실패의 구분, GitHub 401의 `unavailable`, 태스크 예외가 완료 기록 없이 재시도되는 경로.
