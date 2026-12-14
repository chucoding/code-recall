---
type: data-budget
title: 덱 크기 예산과 Firestore 문서 한계
description: 사용자 날짜 플래시카드 문서에서 한국어·영어 덱이 공유하는 Firestore 크기 예산, 직렬화 측정 방식과 축소 우선순위를 설명한다. 앱과 Cloud Functions의 복제 구현, 번역·사전 생성·데모 캐시의 서로 다른 실패 경계를 다룬다.
tags: [flashcard, firestore, data-budget]
sources:
  - id: openwiki-source-b6c6ae2bb90c52a9539e872d
    resource: repo://app/src/features/flashcard/FlashCardPlayer.tsx
  - id: openwiki-source-43482a23192c1b4cd832a0a3
    resource: repo://app/src/features/flashcard/lib/deck-size.ts
  - id: openwiki-source-38581190ff5761f7869b5cfa
    resource: repo://app/src/features/flashcard/model/useTodayFlashcards.ts
  - id: openwiki-source-60b51f83565a4de6497fc329
    resource: repo://firestore.rules
  - id: openwiki-source-f156ae50cd10545e0fcc37c4
    resource: repo://functions/src/demo-flashcards.ts
  - id: openwiki-source-5a4dfd84d0c43f8e8e449364
    resource: repo://functions/src/flashcard-deck-size.ts
  - id: openwiki-source-bcaca72a0469dfd8f568b3ca
    resource: repo://functions/src/flashcard-pregeneration.ts
generated: { by: "openwiki/0.7.0", at: "2026-12-14T05:21:44.239Z" }
verified:
  - by: openwiki/0.7.0
    at: 2026-12-14T05:21:44.239Z
---

`users/{uid}/flashcards/{YYYY-MM-DD}` 한 문서에는 언어별 배열 `data_ko`, `data_en`가 함께 저장된다. Firestore 문서의 1 MiB 한계를 넘으면 쓰기가 거부될 수 있으며, 큰 커밋의 원문 diff가 여러 카드에 반복되면 덱이 빠르게 커진다. 따라서 생성 결과는 **저장 직전** 보수적인 바이트 예산으로 축소한다.

이 예산은 Firestore 규칙이 강제하는 제약이 아니다. `flashcards/{date}`는 소유자에게 읽기·쓰기를 허용할 뿐 카드 형태나 크기를 검사하지 않는다. 즉 앱과 서버 생성 경로가 이 직렬화 계약을 지켜야 하며, 직접 쓰기나 축소 뒤의 다른 갱신도 문서 한계를 초과하지 않도록 별도로 검토해야 한다. 소유권과 접근 경계는 [Firestore 데이터 경계](../architecture/firestore-data-boundary.md)를 참고한다.

## 공유 예산과 측정 단위

| 항목 | 값 | 의미 |
|---|---:|---|
| Firestore 문서 한계 | 1,048,576 bytes | 날짜 덱 문서가 넘어서는 안 되는 플랫폼 한계 |
| `MAX_FLASHCARD_DOC_BYTES` | 900,000 bytes | 필드명 등을 위한 여유를 둔 안전 상한 |
| `FLASHCARD_DECK_BUDGET_BYTES` | 450,000 bytes | 두 언어 덱이 한 문서를 공유한다는 전제의 언어별 기본 예산 |
| `MAX_RAW_DIFF_CHARS` | 30,000자 | 카드에 남길 `rawDiff`의 최초 상한; 생성 프롬프트의 diff 상한과도 같다 |
| `MIN_RAW_DIFF_CHARS` | 1,000자 | 이보다 짧게 해야 하면 `rawDiff`를 생략하는 경계 |
| `MAX_FILES_PER_CARD` | 20개 | 사용자 덱 카드에 보존할 파일 메타데이터 수 상한 |

앱은 `TextEncoder().encode(JSON.stringify(deck)).length`, Functions는 `Buffer.byteLength(JSON.stringify(deck), "utf8")`로 **덱 배열**의 JSON UTF-8 바이트 수를 잰다. 따옴표와 이스케이프도 포함하지만 Firestore의 실제 저장 크기를 정확히 재는 계산식은 아니다. 문서의 다른 필드와 직렬화 차이를 감안해 900,000-byte 안전 상한을 별도로 둔 근사 정책이다.

```mermaid
flowchart TD
  Input["생성된 카드 덱"] --> Compact["patch 제거와 파일 20개 제한"]
  Compact --> Try["rawDiff 30000자로 축소"]
  Try --> Fits{"덱 JSON이 예산 이하"}
  Fits -->|"예"| Save["data 언어 필드 병합 저장"]
  Fits -->|"아니오"| Half{"다음 길이가 1000자 이상"}
  Half -->|"예"| Try
  Half -->|"아니오"| NoDiff["rawDiff 없는 표현 반환"]
  NoDiff --> Save
```

*사용자 날짜 덱의 저장 표현을 줄이는 순서와, diff 없는 최종 fallback을 보여 준다.*

## 축소 순서와 보존 우선순위

`fitFlashcardDeckToBudget`은 후보 diff 길이마다 모든 카드를 새 저장 표현으로 만들고 크기를 잰다. 예산 안에 처음 들어오는 후보를 반환하므로, 가능한 한 긴 `rawDiff`를 보존한다.

1. 각 카드 `metadata.files[].patch`를 제거한다. `rawDiff`와 중복되는 내용이며, 파일 보기에는 `filename`, `raw_url` 등 남은 파일 메타데이터를 쓴다.
2. `files`는 앞의 20개만 남긴다.
3. `rawDiff`는 30,000자부터 `30,000 → 15,000 → 7,500 ...`처럼 절반으로 줄인다. 이 단계에서는 question, answer, highlights, 커밋·저장소·브랜치 메타데이터를 보존한다.
4. 1,000자 이상 후보도 예산을 넘으면 `rawDiff` 없는 표현을 반환한다. UI는 `rawDiff`가 있을 때만 질문 재생성 버튼을 보이고, diff 보기에는 값이 없을 때 빈 상태를 보인다.

이는 **카드를 임의로 삭제하기보다 중복 patch와 원문 세부도를 먼저 포기**하는 정책이다. 하지만 마지막 fallback은 카드의 question, answer 또는 다른 메타데이터만으로도 예산을 넘는 경우까지 해결하지 않는다. 함수는 그때도 diff 없는 덱을 반환하고 호출자는 그대로 저장하므로, 문서 쓰기가 실패할 수 있다. 카드 수나 비-diff 필드의 상한을 새로 늘릴 때에는 이 실패 경계를 함께 설계해야 한다.

### Markdown 안전 절단

`rawDiff`가 후보 길이보다 길면 앞부분을 자르고 `…(truncated)`를 붙인다. 잘린 앞부분에서 줄 시작 `````의 수가 홀수이면 닫는 `````도 먼저 넣는다. 따라서 Markdown 코드 펜스가 뒤 본문까지 열린 채 렌더링되는 것을 피하지만, 마지막 hunk나 코드 줄 자체는 불완전할 수 있다.

## 앱 경로: 두 언어가 공유하는 남은 예산

`useTodayFlashcards`는 오늘 문서에서 현재 언어 덱을 먼저 읽는다. 현재 언어가 없고 반대 언어 덱이 있으면 GitHub 재조회 대신 번역 결과를 저장한다. 이때 반대 언어 덱의 배열 직렬화 크기를 빼고, 기본 언어별 예산과 비교해 작은 값을 새 덱 예산으로 넘긴다.

```ts
Math.min(
  FLASHCARD_DECK_BUDGET_BYTES,
  MAX_FLASHCARD_DOC_BYTES - measureFlashcardDeckBytes(otherDeck)
)
```

두 배열 합을 900,000 bytes 안에 두려는 호환 처리다. 특히 예산 도입 전에 저장된 큰 반대 언어 덱이 있더라도 새 번역 덱에 기본 450,000 bytes를 무조건 주지 않는다. 단, 기존 덱만으로 이미 안전 상한을 넘으면 계산 결과는 0 또는 음수가 될 수 있다. 축소기는 그런 예산을 만족한다고 실패를 신호하지 않으므로, diff 없는 번역 덱도 저장 시 거부될 수 있다. 이 경로는 저장 실패를 `try`/`catch`의 덱 없음 상태로 처리하며 기존 큰 덱을 자동 복구하거나 카드를 추가로 제거하지 않는다.

두 언어 덱이 모두 없을 때의 즉시 생성은 기본 예산으로 축소한 뒤 `setDoc(..., { merge: true })`로 현재 `data_{lang}`만 쓴다. 반대로 기존 덱을 읽은 뒤 브랜치가 누락된 카드에 `branch`를 보강하는 best-effort 쓰기는 다시 축소하지 않는다. 메타데이터 필드 추가가 문서 크기를 늘릴 수 있으므로, 경계에 가까운 덱에서 이 경로도 실패할 수 있다. 생성과 언어 전환의 전체 흐름은 [카드 생성 경로](generation-paths.md)를 참고한다.

## 서버 사전 생성: 경쟁 시 덮어쓰지 않음

Functions의 사전 생성도 덱을 축소한 뒤 같은 날짜 문서의 `data_{language}` 필드를 병합 저장한다. 그러나 서버는 언어별 빈 칸을 독립적으로 채우지 않는다. 저장 전 일반 읽기와 저장 트랜잭션 안에서 `data_ko`, `data_en` 중 **어느 하나라도** 비어 있지 않은 배열이 있는지 검사해, 있으면 저장하지 않는다. 앱이 먼저 만든 문서를 사전 생성이 덮어쓰지 않게 하는 경쟁 제어다.

따라서 서버가 한 언어 덱을 저장한 뒤 다른 언어를 채우는 책임은 앱의 번역 경로에 있고, 그 경로에서 위의 남은 예산 계산이 필요하다. 스케줄링, 재시도 및 완료 기록은 [오늘의 플래시카드 사전 생성](pregeneration.md)에 있다.

## 변경 계약: 복제 구현을 한 변경으로 다룬다

앱의 `app/src/features/flashcard/lib/deck-size.ts`와 서버의 `functions/src/flashcard-deck-size.ts`는 별도 패키지여서 동등한 정책을 각각 구현한다. 다음은 반드시 함께 검토·갱신할 계약이다.

- `MAX_FLASHCARD_DOC_BYTES`, `FLASHCARD_DECK_BUDGET_BYTES`, diff 최대·최소 길이, 파일 수 상한
- JSON UTF-8 측정 방식과 `<= budget` 비교 조건
- `patch` 제거, 남길 파일 필드, `rawDiff` 생략 조건과 카드 보존 우선순위
- 코드 펜스 닫기 및 `…(truncated)` 표식을 포함한 절단 형식
- 카드·파일 메타데이터 타입이 바뀔 때의 축소 대상 및, 축소 뒤에 필드를 추가하는 갱신 경로

한쪽만 바꾸면 앱 즉시 생성과 서버 사전 생성이 같은 날짜 문서에 서로 다른 크기·표현의 덱을 기록한다. 예산을 늘리거나 카드의 비-diff 필드를 키울 때는 특히 번역의 남은 예산이 0 이하인 경우와 diff 없는 fallback도 확인해야 한다.

현재 이 두 축소 모듈의 전용 테스트 파일은 없다. 계약 변경에는 양 구현에 동일 fixture를 적용해 UTF-8 다국어 문자열, 정확히 예산인 경우, patch 제거·파일 20개 제한, 열린 펜스 절단, diff 없는 fallback을 비교하는 단위 테스트가 적합하다. 통합 또는 Emulator 테스트에서는 큰 기존 반대 언어 덱의 번역 저장, 앱과 사전 생성의 저장 경쟁, 브랜치 보강으로 인한 경계 초과를 확인한다.

## 별도 정책인 공개 데모 캐시

`demoFlashcards/{cacheId}`는 사용자 날짜 덱과 다른 공개 캐시 문서다. 서버는 `ko`와 `en` 각각에 문서를 만들고, 커밋당 파일을 10개·각 patch를 4,000자로 제한한다. 저장 직전에는 `{ repositoryFullName, lang, branch?, cards }` 후보 객체의 JSON UTF-8 크기를 재며, 900,000 bytes를 **초과하면 축소 재시도 없이 저장을 건너뛴다**. 통과한 뒤에만 `updatedAt: Timestamp.now()`를 추가해 저장한다.

따라서 이 측정은 최종 저장 객체 전체(추가되는 `updatedAt` 포함)를 재는 검증도, 사용자 날짜 문서의 두 언어 공유 예산도 아니다. 이는 같은 Firestore 문서 한계를 위한 독립적인 캐시 정책이다. 데모가 너무 커 캐시 저장을 건너뛰면 해당 저장소·언어의 랜딩 요청은 캐시 미스 대체 경로를 사용할 수 있다.
