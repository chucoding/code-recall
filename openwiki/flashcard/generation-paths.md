---
type: generation-flow
title: 플래시카드 생성·번역·재생성 경로
description: 로그인 사용자의 날짜별 덱, 언어 전환 번역, 사용자·랜딩 데모 사전 생성과 실시간 fallback의 분기, 저장 조건 및 실패 결과를 설명한다.
tags: [flashcard, generation, github, openai, firestore]
sources:
  - id: openwiki-source-43482a23192c1b4cd832a0a3
    resource: repo://app/src/features/flashcard/lib/deck-size.ts
  - id: openwiki-source-f74fb9e99a836f2ffbeec264
    resource: repo://app/src/features/flashcard/lib/demoFlashcards.ts
  - id: openwiki-source-c33b33487dc43a2b94fbff20
    resource: repo://app/src/features/flashcard/model/use-demo-flashcards.ts
  - id: openwiki-source-38581190ff5761f7869b5cfa
    resource: repo://app/src/features/flashcard/model/useTodayFlashcards.ts
  - id: openwiki-source-160c92eb52fdd31b0ea9d6a9
    resource: repo://app/src/pages/FlashCardViewer.tsx
  - id: openwiki-source-f9502e5a567f58ff0bf3a756
    resource: repo://app/src/pages/LandingDemo.tsx
  - id: openwiki-source-60b51f83565a4de6497fc329
    resource: repo://firestore.rules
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
  - id: openwiki-source-efe599ca5965128ca94a8620
    resource: repo://functions/src/openai.ts
  - id: openwiki-source-aa514403247ea10f60f7e50c
    resource: repo://functions/src/regenerateQuestion.ts
  - id: openwiki-source-667eb5d8c6e8dd4c13cc4171
    resource: repo://functions/src/translateFlashcards.ts
  - id: openwiki-source-541ae8313cfd3a449526d707
    resource: repo://functions/src/trending.ts
verified:
  - by: openwiki/0.7.0
    at: 2026-12-14T05:21:44.239Z
generated: { by: "openwiki/0.7.0", at: "2026-12-14T05:21:44.239Z" }
---

로그인 사용자의 오늘 덱과 랜딩 데모는 모두 GitHub 커밋을 질문·답변 카드로 만들지만, **생성 주체·커밋 범위·영속 위치**가 다르다. 로그인 경로는 이미 저장된 현재 언어 덱을 우선하고, 없을 때만 반대 언어 덱을 번역하거나 브라우저에서 생성한다. 서버는 같은 사용자 날짜 덱을 새벽에 선행 생성할 수 있으며, 랜딩은 Trending 저장소용 공개 캐시를 우선 사용한다. 데이터 소유권과 읽기 권한은 [Firestore 데이터 경계](../architecture/firestore-data-boundary.md)를 참고한다.

## 사용자 경험 기준의 경로

| 상황 | 우선 동작 | 영속화 | 실패 시 사용자 결과 |
|---|---|---|---|
| 로그인 후 오늘 카드 열기 | 현재 표시 언어의 `data_ko` 또는 `data_en`을 읽음 | 기존 사용자 날짜 문서 유지 | 저장소가 없거나 덱이 비면 카드 없음 상태 |
| 현재 언어 덱만 없음 | 반대 언어 덱 전체를 번역 | 번역된 언어 필드만 `merge` 저장 | 번역 실패는 로드 실패로 처리되어 카드 없음 상태 |
| 두 언어 덱 모두 없음 | 선택 저장소와 등급별 복습 날짜를 대상으로 브라우저 즉시 생성 | 생성된 언어 필드만 `merge` 저장 | 조합별 오류는 건너뛰며, 카드가 하나도 없거나 상위 요청이 실패하면 카드 없음 상태 |
| 랜딩의 기본 브랜치 저장소 | `demoFlashcards` 공개 캐시를 먼저 조회 | 읽기만 함 | 캐시가 없거나 읽기 실패하면 브라우저 즉시 생성 |
| 랜딩의 `@branch` 지정 저장소 | 캐시를 건너뛰고 지정 브랜치에서 즉시 생성 | Firestore에는 저장하지 않고 React Query 캐시에만 보관 | GitHub 오류는 오류 메시지, 개별 AI 실패는 커밋 정보 기반 fallback 카드 |

```mermaid
flowchart TD
  Entry["로그인 사용자 오늘 덱 요청"] --> Repos{"선택 저장소 존재"}
  Repos -->|"아니오"| Empty["카드 없음"]
  Repos -->|"예"| Current{"현재 언어 덱 존재"}
  Current -->|"예"| Read["저장된 덱 표시"]
  Current -->|"아니오"| Other{"반대 언어 덱 존재"}
  Other -->|"예"| Translate["translateFlashcards"]
  Translate --> Fit["크기 축소 후 언어 필드 병합 저장"]
  Fit --> Read
  Other -->|"아니오"| BrowserGen["브라우저 GitHub 조회와 AI 생성"]
  BrowserGen --> HasCards{"카드 생성됨"}
  HasCards -->|"예"| Save["언어 필드 병합 저장"]
  Save --> Read
  HasCards -->|"아니오 또는 실패"| Empty
```

*로그인 사용자는 저장된 현재 언어, 번역, 즉시 생성 순으로 한 날짜 문서의 언어별 덱을 채운다.*

### 오늘 덱: 캐시 적중, 번역, 즉시 생성

`useTodayFlashcards`는 먼저 사용자 문서의 선택 저장소를 확인한다. 저장소가 있어야 현재 표시 언어를 `ko` 또는 `en`으로 정하고, 브라우저의 IANA 시간대와 표시 언어를 사용자 문서에 best-effort로 동기화한다. 이 설정은 서버 사전 생성의 사용자별 날짜·언어 입력이다.

오늘 날짜 문서 `users/{uid}/flashcards/{YYYY-MM-DD}`의 우선순위는 다음과 같다.

1. 현재 언어 배열이 비어 있지 않으면 그 덱을 사용하고 생성하지 않는다. 카드에 브랜치가 없으면 기본 브랜치를 찾아 해당 언어 덱을 best-effort로 다시 저장할 수 있다.
2. 현재 언어가 없고 반대 언어 덱이 있으면 `translateFlashcards`를 호출한다. 번역 결과는 원본 카드의 인덱스에 붙으므로 `highlights`와 `metadata`는 유지된다. 기존 반대 언어 덱의 직렬화 크기를 빼서 계산한 남은 예산과 언어별 기본 예산 중 작은 값으로 축소한 뒤, 새 언어 필드만 저장한다.
3. 두 언어 덱 모두 없을 때에만 즉시 생성한다. Free는 1일·7일 전, Pro는 1일·7일·30일 전의 날짜를 각 선택 저장소에 적용한다. 브라우저 시간대에서 해당 날짜의 커밋을 조회하고, 변경 파일이 있는 첫 커밋만 카드 입력으로 선택한다. 한 저장소·날짜 조합의 GitHub·AI·파싱 실패는 로그만 남기고 다음 조합을 계속한다.
4. 하나 이상의 카드가 생겼을 때만 축소 후 현재 언어 필드를 `merge` 저장한다. 빈 결과는 문서를 만들지 않으며, 최상위 오류도 `hasData = false`로 끝난다.

브라우저의 `chatCompletions`는 인증 헤더가 있으면 함께 보내고 요청 시간 제한을 둔다. 함수가 비정상 HTTP 상태를 반환하거나 시간이 만료되면 예외가 되어 위의 조합 실패 또는 상위 로드 실패 경로로 들어간다. 공개 함수의 호출 한도와 선차감 의미는 [공개 AI 함수 호출 경계](../architecture/ai-call-guard.md)에 있다.

## 서버가 앞당기는 사용자 덱

사전 생성은 별도 덱 모델이 아니라 앱이 읽을 같은 날짜 문서를 먼저 채우는 보완 경로다. 매시 실행되는 스케줄러는 유효한 시간대·언어·저장소가 있고 최근 7일 안에 활동한 사용자 중 현지 시각이 0시 이상 6시 미만인 사용자를 골라 Cloud Tasks에 넣는다. 설정이나 GitHub 토큰이 없는 사용자는 생성 대상이 될 수 없다.

작업은 사용자 시간대 기준 날짜 범위로 저장소 × 복습 날짜를 병렬 생성하지만, 반환된 덱의 순서는 저장소, 날짜 순으로 유지한다. 앱의 즉시 생성과 복습 간격은 같지만, 날짜 경계는 앱 브라우저 시간대가 아니라 저장된 사용자 시간대라는 점에 유의한다.

```mermaid
flowchart TD
  Hourly["매시 스케줄러"] --> Candidate["새벽 구간의 최근 활동 사용자 선별"]
  Candidate --> Done{"오늘 완료 기록 존재"}
  Done -->|"예"| Skip["태스크 생략"]
  Done -->|"아니오"| Queue["Cloud Tasks 등록"]
  Queue --> Worker["사용자별 덱 생성"]
  Worker --> Existing{"어느 언어든 덱 존재"}
  Existing -->|"예"| Exists["exists 완료 기록"]
  Existing -->|"아니오"| Build["GitHub와 AI로 덱 구성"]
  Build --> Result{"카드와 실패 조합"}
  Result -->|"카드 없음, 실패 없음"| EmptyDone["empty 완료 기록"]
  Result -->|"카드 없음, 실패 있음"| Retry["예외로 태스크와 다음 시각 재시도"]
  Result -->|"카드 있음"| Tx["트랜잭션에서 덱 재확인"]
  Tx --> Saved["저장 또는 exists 완료 기록"]
```

*사전 생성은 확정된 빈 결과만 완료로 기록하고, 앱과 경쟁하는 저장은 트랜잭션에서 다시 보호한다.*

생성 전 읽기와 저장 트랜잭션 안에서 모두 `data_ko`·`data_en` 중 비어 있지 않은 덱이 있는지 확인한다. 따라서 앱이 자정 직후 어느 언어든 먼저 저장하면 서버는 그 문서를 덮어쓰지 않는다. `flashcardPregeneration/{uid}`의 서버 전용 완료 기록은 다음을 구분한다.

- `saved`: 서버가 축소한 덱을 저장했다.
- `exists`: 앱 또는 다른 작업이 이미 덱을 만들었다.
- `empty`: 모든 조합이 성공적으로 확인되었지만 카드화할 커밋이 없었다.
- `unavailable`: 설정 누락 또는 유효하지 않은 GitHub 인증처럼 재시도로 해결되지 않는 상태다.

덱이 비었는데 일부 조합은 실패했다면 완료로 기록하지 않고 예외를 던진다. Cloud Tasks 재시도 후에도 끝나지 않으면 새벽 구간의 다음 스케줄이 다시 태스크를 넣을 수 있다. 세부 스케줄과 운영 제약은 [오늘의 플래시카드 사전 생성](pregeneration.md)에 있다.

## 랜딩 데모: 공개 캐시와 즉시 fallback

매일 09:00 KST의 `refreshTrendingRepos`는 GitHub Trending HTML에서 최대 10개를 수집한다. 파싱 결과가 5개보다 적으면 기존 목록과 카드 캐시를 보존한다. 충분하면 `meta/trendingRepos`를 먼저 갱신하고, 이어서 저장소별 데모 카드를 만들며, 이 후속 단계의 실패는 목록 갱신을 되돌리지 않는다.

```mermaid
flowchart TD
  Refresh["09:00 KST Trending 갱신"] --> Valid{"최소 5개 확보"}
  Valid -->|"아니오"| Keep["기존 목록과 카드 캐시 유지"]
  Valid -->|"예"| List["Trending 목록 저장"]
  List --> PreGen["저장소별 데모 사전 생성"]
  PreGen --> Cache["언어별 demoFlashcards 저장"]
  Request["랜딩 저장소 요청"] --> Branch{"명시적 브랜치"}
  Branch -->|"아니오"| ReadCache["공개 캐시 읽기"]
  ReadCache --> Hit{"유효한 카드 존재"}
  Hit -->|"예"| Show["캐시 카드 표시"]
  Hit -->|"아니오"| Live["브라우저 실시간 생성"]
  Branch -->|"예"| Live
  Live --> QueryCache["React Query 캐시에만 보관"]
  QueryCache --> Show
```

*Trending 갱신은 목록을 먼저 보존하고, 랜딩 요청은 기본 브랜치일 때만 공개 카드 캐시를 사용한다.*

사전 생성은 각 저장소의 기본 브랜치에서 최근 세 커밋을 읽어 한국어와 영어 각각에 대해 **커밋당 첫 카드 한 장**을 `demoFlashcards/{owner}__{repo}__{lang}`에 저장한다. 저장소는 OpenAI 속도 제한을 피하려고 순차 처리하고, 한 저장소 안의 커밋은 병렬 처리한다. AI 입력은 커밋 메시지, 최대 5개 파일, patch가 있는 최대 2개 파일의 짧은 미리보기다. 뒷면과 재생성에 쓰는 `rawDiff`·파일 메타데이터는 별도의 더 큰 제한으로 저장하며, 문서 JSON UTF-8 크기가 900,000 bytes를 넘으면 그 언어 캐시는 저장하지 않는다. 이번 Trending 목록에서 빠진 저장소의 언어별 캐시는 정리한다.

랜딩은 `@branch`가 없는 유효한 저장소 URL에서만 캐시를 읽는다. 캐시 문서가 없거나 비었거나 읽지 못하면 `generateDemoFlashcards`가 GitHub Public API와 `openaiChatCompletions`로 최근 세 커밋을 즉시 처리한다. 이 fallback은 Firestore에 쓰지 않는다. 개별 AI 요청이 실패해도 해당 커밋의 메시지·파일 정보를 이용한 fallback 질문·답변을 만들어, GitHub 조회가 성공한 데모가 빈 화면이 되는 것을 피한다. 반면 URL이 잘못되었거나 GitHub 조회가 실패하거나 커밋이 없으면 hook의 오류 메시지가 랜딩에 표시된다. 같은 저장소·언어의 성공 결과와 화면 편집은 React Query 키에 남고, 같은 요청을 다시 눌렀을 때는 실패한 경우에만 다시 시도한다.

## 공통 GitHub·AI 생성 계약

서버 즉시 생성, 사용자 사전 생성, 데모 사전 생성은 `functions/src/flashcard-generation.ts`의 GitHub 조회·diff 구성·모델 호출을 공유한다. 사용자 토큰이 있으면 GitHub Bearer 인증을 쓰고, 없으면 데모 User-Agent로 공개 저장소를 읽는다. 401은 `GitHubAuthError`로 구분된다. 기본 브랜치 조회의 일반 오류는 브랜치 없이 후속 조회를 계속하지만 인증 오류는 전파되어 사용자 사전 생성에서 `unavailable` 처리된다.

| 단계 | 계약과 경로별 결과 |
|---|---|
| 커밋 상세화 | 목록 응답에는 파일 diff가 없으므로 상세 커밋을 다시 읽는다. `formatCommitDiff`는 메시지, 짧은 SHA, 파일 상태와 patch를 Markdown diff로 만든다. 파일이 없으면 카드 입력이 없다. |
| 모델 호출 | `requestFlashcardCompletion`은 입력을 30,000자로 절단하고 OpenAI Structured Outputs에 `question`, `answer`, `highlights`를 요청한다. 키 미설정·모델 오류는 호출 실패다. |
| 응답 파싱 | 빈 content는 빈 목록이며, 문자열 `question`·`answer`가 아닌 항목은 버리고 문자열 highlight만 남긴다. 잘못된 JSON은 예외다. 그래서 데모 사전 생성은 해당 커밋을 건너뛰고, 사용자 사전 생성 및 앱 즉시 생성은 해당 조합 실패로 취급한다. |

공개 `openaiChatCompletions`는 `text`가 있어야 하며, 모델 호출 전에 호출자별 quota를 차감한 뒤 정규화한 응답을 반환한다. 즉 모델 또는 네트워크 실패 후에도 호출 quota가 되돌아간다고 가정하면 안 된다. 이는 랜딩 실시간 생성과 로그인 앱의 즉시 생성 모두에 적용된다.

## 저장 크기와 복제된 계약

앱과 Functions는 별도 패키지이므로 아래 정책을 각각 구현한다. 한쪽만 바꾸면 즉시 생성·사전 생성·언어 전환의 결과가 달라질 수 있다.

| 계약 | 의미 |
|---|---|
| 복습 날짜 | 앱과 사전 생성 모두 Free `[1, 7]`, Pro `[1, 7, 30]`을 사용한다. |
| 사용자 날짜 덱 | 같은 문서에 `data_ko`와 `data_en`이 공존하며, 카드의 `metadata.rawDiff`, `files`, `repositoryFullName`, `branch`는 뒷면 표시와 질문 재생성의 입력이다. |
| 덱 축소 | 양쪽은 900,000-byte 문서 안전 상한과 언어별 450,000-byte 기본 예산을 쓴다. 먼저 카드별 diff를 30,000자부터 절반씩 줄이고, 그래도 넘치면 diff 없이 저장한다. 이 경우 카드는 남지만 질문 재생성은 사용할 수 없다. |
| 데모 캐시 ID | 앱과 서버는 `/`를 쓸 수 없는 문서 ID 대신 `owner__repo__lang`을 함께 사용한다. |

덱 크기 계산과 축소 순서는 [덱 문서 크기 예산](deck-size-budget.md)을 따른다. 특히 사전 생성은 어느 언어 덱이든 존재하면 포기하므로, 비어 있는 다른 언어 필드를 채우는 책임은 이후 앱의 번역 경로에 있다.

## 생성 후 변경: 번역과 질문 재생성

`translateFlashcards`는 최대 200장과 최대 120,000자 본문을 허용한다. 상한을 넘으면 카드의 대응 관계를 보존하기 위해 자르지 않고 413으로 거부한다. 모델 결과 수가 원본 수와 달라도 각 인덱스의 번역이 없으면 원래 question·answer를 유지한다. 호출 자체가 실패하면 앱은 번역된 덱을 저장하지 않는다.

질문 재생성은 `rawDiff`, 기존 question·answer, 그리고 중복을 피하기 위한 최대 10개의 다른 질문을 입력으로 받는다. 답변은 바꾸지 않고 새 `question`과 `highlights`만 반환한다.

- 로그인 카드 화면은 `rawDiff`가 있고 남은 재생성 quota가 있을 때만 요청한다. 성공 결과를 화면에 반영한 뒤 현재 언어의 오늘 날짜 덱에 `merge` 저장한다. 실패 또는 429는 토스트 오류만 표시하며 저장하지 않는다.
- 랜딩 데모도 같은 카드 필드만 교체하지만, 공개 `demoFlashcards` 문서는 수정하지 않는다. 현재 React Query 캐시만 바꾸므로 새 페이지 세션이나 캐시 교체 뒤에는 유지되지 않는다.
- 재생성 quota는 생성·번역 quota와 별도다. 로그인 계정의 tier별 일일 카운터와 데모 기기 식별자 기반의 일일 카운터가 성공한 호출 뒤 갱신되며, 한도를 넘으면 429가 반환된다.

## 변경·운영 점검

- 프롬프트·모델·응답 스키마를 바꾸면 공용 생성뿐 아니라 브라우저 즉시 생성의 JSON 파싱, 데모 fallback, 번역 및 재생성의 별도 스키마를 함께 확인한다.
- 날짜 간격, 카드 타입 또는 덱 축소를 바꾸면 앱과 Functions의 복제 구현, 두 언어가 같은 Firestore 문서를 공유하는 번역 저장을 함께 검토한다.
- Trending 파서·데모 크기 제한을 바꾸면 5개 미만 결과에서 기존 캐시를 보존하는지, 카드 생성 실패가 목록 갱신을 막지 않는지, 오래된 캐시를 정리하는지 점검한다.
- 사전 생성 변경은 앱과의 경쟁 저장, GitHub 401의 `unavailable`, 빈 결과와 부분 실패의 구분, 태스크 재시도를 점검한다.
- 현재 저장소에는 테스트 파일이 없다. 계약 변경 PR에는 공용 생성의 유효·비정상 JSON, 번역 상한·인덱스 불일치, 덱 예산 경계, 사전 생성 트랜잭션 경합, 랜딩 cache hit/miss와 `@branch` 우회를 fixture 기반 단위 또는 Emulator 테스트로 추가하는 것이 안전하다.

```bash
pnpm --prefix functions run lint
pnpm --prefix functions run build
```
