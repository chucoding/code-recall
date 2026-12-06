---
type: generation-flow
title: 플래시카드 생성·번역·질문 재생성 경로
description: 오늘의 사용자 덱을 조회할 때 캐시, 반대 언어 번역, 즉석 생성을 선택하는 순서와 사용자 사전 생성·랜딩 데모 캐시의 별도 생성 및 저장 경로를 설명한다.
tags: [flashcard, generation, github, openai, firestore]
sources:
  - id: openwiki-source-43482a23192c1b4cd832a0a3
    resource: repo://app/src/features/flashcard/lib/deck-size.ts
  - id: openwiki-source-c33b33487dc43a2b94fbff20
    resource: repo://app/src/features/flashcard/model/use-demo-flashcards.ts
  - id: openwiki-source-38581190ff5761f7869b5cfa
    resource: repo://app/src/features/flashcard/model/useTodayFlashcards.ts
  - id: openwiki-source-160c92eb52fdd31b0ea9d6a9
    resource: repo://app/src/pages/FlashCardViewer.tsx
  - id: openwiki-source-f9502e5a567f58ff0bf3a756
    resource: repo://app/src/pages/LandingDemo.tsx
  - id: openwiki-source-c4371dcf561815a8869a8951
    resource: repo://functions/src/ai-guard.ts
  - id: openwiki-source-f156ae50cd10545e0fcc37c4
    resource: repo://functions/src/demo-flashcards.ts
  - id: openwiki-source-5a4dfd84d0c43f8e8e449364
    resource: repo://functions/src/flashcard-deck-size.ts
  - id: openwiki-source-658fd29abbfa6aaa597050c9
    resource: repo://functions/src/flashcard-generation.ts
  - id: openwiki-source-bcaca72a0469dfd8f568b3ca
    resource: repo://functions/src/flashcard-pregeneration.ts
  - id: openwiki-source-aa514403247ea10f60f7e50c
    resource: repo://functions/src/regenerateQuestion.ts
  - id: openwiki-source-667eb5d8c6e8dd4c13cc4171
    resource: repo://functions/src/translateFlashcards.ts
  - id: openwiki-source-541ae8313cfd3a449526d707
    resource: repo://functions/src/trending.ts
verified:
  - by: openwiki/0.7.0
    at: 2026-12-06T22:07:19.319Z
generated: { by: "openwiki/0.7.0", at: "2026-12-06T22:07:19.319Z" }
---

사용자 날짜 덱, 사용자별 사전 생성, 랜딩 데모는 모두 GitHub 커밋을 AI 질문·답변 카드로 바꾼다. 그러나 **커밋을 고르는 규칙, GitHub를 호출하는 위치, 저장 위치**는 서로 다르다. 로그인 앱은 오늘 문서의 언어별 덱을 우선 사용하고, 랜딩은 공개 데모 캐시를 먼저 읽는다. Firestore의 소유권과 권한 경계는 [Firestore 데이터 경계](../architecture/firestore-data-boundary.md)를 참고한다.

## 먼저 결정할 경로

| 경로 | 진입 시점 | 커밋 선택과 GitHub 경계 | 결과 위치 |
|---|---|---|---|
| 로그인 앱 즉석 생성 | `useTodayFlashcards`에서 두 언어 덱이 모두 없을 때 | 브라우저가 선택 저장소의 Free 1·7일 전, Pro 1·7·30일 전 범위에서 변경 파일이 있는 첫 커밋을 찾고, 상세 diff를 만든다. AI만 `openaiChatCompletions`로 요청한다. | `users/{uid}/flashcards/{YYYY-MM-DD}`의 `data_ko` 또는 `data_en` |
| 사용자별 사전 생성 | 매시 스케줄러가 현지 시각 0–6시의 최근 활동 사용자 태스크를 넣을 때 | Functions가 사용자 GitHub 토큰으로 위와 같은 저장소 × 복습 날짜와 첫 변경 커밋 규칙을 수행한다. | 같은 사용자 날짜 문서의 해당 언어 필드 |
| 랜딩 데모 사전 생성 | 매일 09:00 KST Trending 갱신 뒤 | Functions가 기본 브랜치의 최근 세 커밋을 공개 GitHub API로 읽는다. 커밋마다 첫 카드만 쓴다. | 공개 읽기 `demoFlashcards/{owner}__{repo}__{lang}` |
| 랜딩 데모 즉석 생성 | 기본 브랜치 캐시가 없거나 읽기 실패, 또는 URL에 `@branch`가 있을 때 | 브라우저가 Public API로 최근 세 커밋과 상세를 읽고 AI를 호출한다. | Firestore에 쓰지 않고 React Query 캐시만 사용 |

```mermaid
flowchart TD
  Today["로그인 앱 오늘 덱 요청"] --> Current{"현재 언어 덱 있음"}
  Current -->|"예"| UserDeck["사용자 날짜 덱 사용"]
  Current -->|"아니오"| Opposite{"반대 언어 덱 있음"}
  Opposite -->|"예"| Translate["translateFlashcards"]
  Translate --> UserWrite["예산 축소 후 현재 언어 필드 병합 저장"]
  Opposite -->|"아니오"| BrowserGit["브라우저 GitHub 조회와 diff"]
  BrowserGit --> PublicAI["openaiChatCompletions"]
  PublicAI --> UserWrite
  Scheduler["매시 스케줄러와 Cloud Tasks"] --> ServerGit["Functions GitHub 조회와 diff"]
  ServerGit --> SharedAI["requestFlashcardCompletion"]
  SharedAI --> PregenWrite["사용자 날짜 덱 저장"]
  Trending["09시 KST Trending 갱신"] --> DemoGit["Functions 기본 브랜치 최근 세 커밋"]
  DemoGit --> SharedAI
  SharedAI --> DemoCache["demoFlashcards 언어별 캐시"]
  Landing["랜딩 저장소 요청"] --> DemoHit{"기본 브랜치 캐시 있음"}
  DemoHit -->|"예"| DemoCache
  DemoHit -->|"아니오"| BrowserDemo["브라우저 GitHub와 AI 즉석 생성"]
```

*오늘 덱의 캐시·번역·즉석 생성 우선순위와, 사전 생성 및 랜딩 데모의 분리된 GitHub·저장 경로를 보여 준다.*

## 로그인 앱: 오늘 덱의 언어 우선순위

`useTodayFlashcards`는 먼저 사용자 문서에서 선택 저장소가 있는지 확인한다. 저장소가 없으면 기존 덱도 읽지 않고 `hasData = false`로 끝난다. 저장소가 있으면 브라우저의 IANA 시간대와 표시 언어를 사용자 문서에 best-effort로 기록한다. 이 설정은 사전 생성 서버가 사용자 기준의 날짜와 언어를 정하는 입력이다.

오늘 날짜 문서를 읽은 다음의 우선순위는 고정되어 있다.

1. 현재 표시 언어의 비어 있지 않은 `data_ko` 또는 `data_en`이 있으면 그것을 사용하고 생성하지 않는다. 이전 카드에 `branch`가 빠진 경우에만 기본 브랜치를 보강해 같은 언어 필드를 병합 저장한다. 이 보강이 실패해도 이미 읽은 덱은 표시한다.
2. 현재 언어 덱이 없고 반대 언어 덱이 있으면 `translateFlashcards`를 호출한다. GitHub를 다시 읽거나 새 카드를 생성하지 않으며, 번역 결과를 현재 언어 필드에 저장한다.
3. 두 덱 모두 없을 때만 즉석 생성한다. 저장소별, 복습 날짜별로 순서대로 조회하며 각 날짜 범위에서 파일 변경이 있는 첫 커밋의 diff만 카드화한다. 한 조합의 GitHub·AI·JSON 오류는 로그 후 다음 조합으로 넘어간다.
4. 하나 이상의 카드가 있으면 크기 예산에 맞춘 후 해당 언어 필드만 `merge` 저장한다. 번역 결과가 비었거나 전체 생성 결과가 비면, 또는 상위 흐름이 실패하면 화면은 오늘 덱 없음 상태가 된다.

앱 즉석 생성의 GitHub 단계는 서버 공용 모듈을 쓰지 않는다. `getCommits`와 `getFilename`으로 브라우저에서 diff를 만든 뒤, `chatCompletions`가 인증 헤더를 포함해 공개 HTTP 함수 `openaiChatCompletions`를 호출한다. 이 함수는 텍스트 검증과 호출량 제한 뒤에 공용 OpenAI 생성 단계를 호출하고, 기존 앱 형태로 정규화해 응답한다. 공개 AI 함수의 한도와 선차감 실패 의미는 [공개 AI 함수 호출 경계](../architecture/ai-call-guard.md)에 있다.

### 번역의 저장·실패 의미

`translateFlashcards`는 최대 200장에 대해 question·answer만 배치 번역하고, 응답의 같은 인덱스를 원본 카드에 붙인다. 따라서 `highlights`와 `metadata`는 유지되며, 번역 결과 수가 모자라는 인덱스는 원문 question·answer를 유지한다. 카드 수가 200장을 넘거나 question·answer JSON 본문이 120,000자를 넘으면 대응 관계를 깨지 않도록 자르지 않고 413으로 거부한다.

번역 저장은 반대 언어 덱의 직렬화 바이트를 문서 안전 상한에서 뺀 값과 언어별 기본 예산 중 작은 값을 사용한다. 번역 함수 오류나 413은 이 훅의 상위 `catch`로 가므로 기존 반대 언어를 대신 표시하지 않고 오늘 덱 없음 상태가 된다. 두 언어 덱은 같은 문서에 공존하므로 이 제약이 필요하다.

## 사용자별 사전 생성: 대기 시간 단축과 경합 방지

사전 생성은 별도 덱 모델이 아니라 앱 즉석 생성보다 먼저 같은 날짜 문서를 채우는 보완 경로다. 매시 스케줄러는 언어·유효한 시간대·저장소 설정이 있는 사용자 중 최근 7일 활동했고 사용자 현지 시각이 0–6시인 대상을 찾는다. 완료 기록이 없는 대상만 Cloud Tasks에 넣고, 태스크는 사용자 GitHub 토큰으로 저장소 × 등급별 복습 날짜를 병렬 생성하되 결과 카드의 순서는 저장소, 날짜 순서를 유지한다.

생성 함수는 시작 전에 `data_ko`와 `data_en` 중 **어느 하나라도** 비어 있지 않은지 검사하고, 생성 뒤 Firestore 트랜잭션 안에서 다시 검사한다. 따라서 앱이 자정 직후 먼저 생성하거나 번역 저장하면 사전 생성은 덮어쓰지 않는다. 반대로 사전 생성은 한 언어 덱이 있으면 다른 언어 필드를 미리 채우지 않으며, 그 일은 앱의 언어 전환 번역 경로가 담당한다.

`flashcardPregeneration/{uid}` 완료 기록은 클라이언트 규칙에 없어서 Admin SDK만 접근한다. `saved`, 앱이 먼저 쓴 `exists`, 커밋이 없는 `empty`, 설정 누락 또는 무효 GitHub 토큰의 `unavailable`만 완료로 기록한다. 일부 조합 실패를 포함해 덱이 비어 있으면 확정적인 `empty`가 아니므로 예외를 내 완료 처리하지 않는다. Cloud Tasks 재시도와 새벽 구간의 다음 스케줄 시각이 다시 시도할 수 있다. 세부 태스크·재시도 정책은 [오늘의 플래시카드 사전 생성](pregeneration.md)에 있다.

## 랜딩 데모: 공개 캐시와 브라우저 fallback

`refreshTrendingRepos`는 매일 09:00 KST에 Trending Top 10을 수집한다. 파싱 결과가 다섯 개보다 적으면 기존 Trending 목록과 데모 카드를 그대로 둔다. 충분하면 먼저 `meta/trendingRepos`를 저장하고, 이어 각 저장소의 데모 카드를 만든다. 카드 생성 실패는 이미 갱신한 목록을 되돌리지 않는다.

데모 사전 생성은 저장소를 순차 처리하고, 한 저장소 안에서는 최근 세 커밋을 병렬로 처리한다. 한국어·영어 각각에서 커밋당 생성된 첫 항목 한 장만 보관한다. AI 입력은 커밋 제목, 최대 다섯 파일, 최대 두 patch의 400자 미리보기이며, 카드의 `rawDiff`와 파일 메타데이터는 최대 열 파일·patch당 4,000자로 별도 제한한다. JSON UTF-8 크기가 900,000 bytes를 넘는 언어 문서는 저장하지 않는다. 이번 Trending 목록에 없는 언어별 캐시는 생성 뒤 삭제한다.

랜딩의 `useDemoFlashcards`는 URL을 파싱해 **명시적 `@branch`가 없는 경우에만** 언어별 캐시를 읽는다. 문서 부재, 빈 카드, 네트워크·권한 읽기 오류는 모두 `null`로 취급되어 브라우저 즉석 생성으로 간다. 즉석 생성은 GitHub 404를 저장소 없음으로, 다른 GitHub 실패를 API 실패로, 커밋 없음은 별도 오류로 사용자에게 보낸다. 반면 각 커밋의 AI 호출 또는 파싱만 실패하면 해당 커밋의 제목·파일 목록을 쓴 fallback 질문·답변을 만들어 세 장의 데모를 계속 표시한다. 같은 URL을 다시 요청할 때는 성공한 React Query 캐시를 재사용하고 실패했던 요청만 다시 시도한다.

## 서버가 공유하는 GitHub·AI 생성 계약

사용자 사전 생성과 서버 데모 사전 생성은 `functions/src/flashcard-generation.ts`의 GitHub 상세 조회, diff 구성, Structured Outputs 호출·파싱을 공유한다. 로그인 앱 즉석 생성과 랜딩 fallback은 GitHub 조회를 브라우저에서 별도로 구현하지만, 둘 다 `openaiChatCompletions`를 통해 같은 카드 응답 스키마와 모델 호출로 합류한다.

| 단계 | 서버 공통 계약 | 경로별 차이와 실패 |
|---|---|---|
| GitHub 인증·브랜치 | 토큰이 있으면 Bearer 인증, 없으면 데모 User-Agent를 쓴다. 401은 `GitHubAuthError`다. 기본 브랜치 조회의 일반 실패는 브랜치 없이 계속하지만 401은 전파한다. | 사용자 사전 생성은 토큰 무효를 `unavailable`로 완료한다. 서버 데모는 토큰 없이 공개 저장소만 읽는다. 브라우저 경로는 Public API 구현을 별도로 가진다. |
| 커밋 상세·diff | 목록에 없는 `files`와 patch는 커밋 상세에서 읽고 `formatCommitDiff`가 제목·짧은 SHA·파일 상태·patch의 Markdown diff를 만든다. | 사용자 사전 생성은 전체 diff를 AI 입력과 `rawDiff`로 쓴다. 서버 데모는 짧은 요약을 AI 입력으로, 제한된 diff를 카드 뒷면용으로 쓴다. |
| 모델 호출 | `requestFlashcardCompletion`은 입력을 30,000자로 절단하고 `question`, `answer`, `highlights` Structured Outputs를 요청한다. | API 키 누락 또는 OpenAI 실패는 오류다. 공개 HTTP 경로는 할당량을 먼저 소비하므로 호출 실패가 할당량을 되돌리지는 않는다. |
| 파싱 | 문자열 question·answer가 아닌 항목을 버리고, 문자열인 비어 있지 않은 highlights만 남긴다. | 잘못된 JSON은 호출 오류다. 서버 데모는 해당 커밋을 건너뛰고, 사용자 사전 생성은 실패 조합으로 집계한다. 앱 즉석 생성도 해당 조합을 건너뛴다. |

## 저장 크기와 재생성 가능성

앱과 Functions는 별도 패키지여서 날짜 범위, 사용자 덱 형태, 축소 정책을 복제한다. 두 쪽은 900,000-byte 문서 안전 상한과 언어별 450,000-byte 예산을 적용한다. 저장 직전에는 `rawDiff`를 최대 30,000자부터 절반씩 줄이고, 그래도 크면 `rawDiff` 없이 저장한다. `files[].patch`는 저장에서 빼고 파일 목록도 최대 20개로 제한한다. diff가 제거된 카드는 질문 재생성 버튼이 나타나지 않는다. 전체 규칙은 [덱 문서 크기 예산](deck-size-budget.md)에 있다.

## 생성 후: 질문 재생성은 별도 쓰기 경로

```mermaid
flowchart LR
  Card["카드 뒷면"] --> Diff{"rawDiff 있음"}
  Diff -->|"아니오"| Hidden["재생성 버튼 숨김"]
  Diff -->|"예"| Request["regenerateCardQuestion"]
  Request --> Result["새 question과 highlights"]
  Result --> Viewer{"카드 화면"}
  Viewer -->|"로그인"| Persist["현재 언어 사용자 날짜 덱 병합 저장"]
  Viewer -->|"랜딩 데모"| Query["React Query 캐시만 교체"]
```

*같은 재생성 API 결과가 로그인 덱에는 영속화되고, 랜딩 데모에는 브라우저 세션의 쿼리 캐시만 바꾸는 경로를 보여 준다.*

`FlashCardPlayer`는 `rawDiff`가 있는 카드에만 재생성 버튼을 노출한다. `regenerateCardQuestion`은 rawDiff, 기존 question·answer와 최대 열 개의 다른 질문을 받아 답변은 바꾸지 않고 새 question·highlights를 반환한다. 로그인 요청은 ID 토큰으로 사용자를 확인하고 Free 3회/일, Pro 20회/일의 서버 전용 카운터를 KST 날짜로 관리한다. 성공하면 `FlashCardViewer`가 현재 언어의 사용자 날짜 덱에 저장한다.

랜딩은 브라우저 `demoDeviceId`를 보내며 해시된 ID의 별도 서버 카운터로 하루 한 번만 재생성할 수 있다. 성공한 변경과 카드 삭제·되돌리기는 `replaceCards`로 React Query 캐시만 바꾸므로 공개 `demoFlashcards` 문서를 수정하지 않는다. 429 한도 오류에서는 가입 유도 토스트를, 그 밖의 오류에서는 오류 토스트를 보인다. 재생성 API는 생성·번역과 다른 일일 한도와 4,096 completion-token 상한을 사용한다.

## 변경·운영 점검

- 카드 스키마, 프롬프트 또는 모델을 바꾸면 공용 서버 생성뿐 아니라 앱의 `FlashcardStructuredOutput`, 브라우저 데모 fallback, 번역과 재생성의 별도 스키마를 함께 점검한다.
- 복습 날짜·덱 필드·축소 규칙을 바꾸면 앱 즉석 생성과 서버 사전 생성의 복제 계약, 같은 문서에 공존하는 두 언어 덱의 합산 예산을 함께 바꾼다.
- 데모 캐시 변경은 기본 브랜치 hit, 캐시 읽기 실패, 빈 캐시, `@branch` 우회, 즉석 생성의 GitHub 실패와 AI fallback을 확인한다.
- 사전 생성 변경은 앱과의 트랜잭션 경합, 401의 `unavailable`, 빈 결과의 `empty`, 부분 실패의 재시도 가능성을 확인한다.
- 현재 `functions/`와 `app/`에는 테스트 파일이 없다. 계약 변경 시에는 유효·비정상 JSON, 번역 413, 덱 예산 경계, 사전 생성 경합, 캐시 hit/miss·`@branch` 우회, 재생성의 영속/비영속 분기를 fixture 기반 단위 또는 Emulator 테스트로 추가하는 것이 안전하다.

```bash
pnpm --prefix functions run lint
pnpm --prefix functions run build
```
