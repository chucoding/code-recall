---
type: data-budget
title: 플래시카드 덱 문서 크기 예산
description: 한 날짜의 한국어·영어 플래시카드 덱을 하나의 Firestore 문서에 저장할 때의 바이트 예산, 축소 순서, 번역 시 남은 공간 계산을 설명한다. 앱과 Cloud Functions에 복제된 저장 계약 및 별도 데모 캐시 제한을 다룬다.
tags: [flashcard, firestore, data-budget]
sources:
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
  - id: openwiki-source-667eb5d8c6e8dd4c13cc4171
    resource: repo://functions/src/translateFlashcards.ts
generated: { by: "openwiki/0.7.0", at: "2026-12-06T22:07:19.319Z" }
verified:
  - by: openwiki/0.7.0
    at: 2026-12-06T22:07:19.319Z
---

`users/{uid}/flashcards/{YYYY-MM-DD}` 한 문서에는 언어별 배열 `data_ko`, `data_en`가 함께 저장된다. 큰 커밋의 원문 diff가 카드마다 반복될 수 있으므로, 앱의 새 덱 생성·번역 저장과 서버 사전 생성은 Firestore 1 MiB 문서 상한보다 작은 예산에 맞춰 덱 표현을 줄인다. 이 문서는 **사용자 일별 덱**의 계약이다. 공개 랜딩용 `demoFlashcards` 캐시에는 뒤에서 설명하는 별도 정책이 적용된다. 경로 소유권과 쓰기 권한은 [Firestore 데이터 경계](../architecture/firestore-data-boundary.md)를 참고한다.

## 예산과 측정 단위

| 항목 | 값 | 의미 |
|---|---:|---|
| Firestore 문서 상한 | 1,048,576 bytes | 이보다 크면 문서 쓰기가 거부되는 상한 |
| `MAX_FLASHCARD_DOC_BYTES` | 900,000 bytes | 필드 이름 등 여유를 둔 사용자 날짜 문서 안전 상한 |
| `FLASHCARD_DECK_BUDGET_BYTES` | 450,000 bytes | 두 언어 덱이 한 문서를 공유할 때의 언어별 기본 예산 |
| `MAX_RAW_DIFF_CHARS` | 30,000자 | 카드별 `rawDiff`의 최초 상한 |
| `MIN_RAW_DIFF_CHARS` | 1,000자 | 이보다 더 줄여야 하면 `rawDiff`를 생략하는 경계 |
| `MAX_FILES_PER_CARD` | 20개 | 카드에 남길 변경 파일 메타데이터 수 |

앱은 `TextEncoder().encode(JSON.stringify(deck)).length`, Functions는 `Buffer.byteLength(JSON.stringify(deck), "utf8")`로 **덱 배열 JSON의 UTF-8 바이트 수**를 측정한다. 이는 Firestore가 계산하는 실제 문서 크기와 같은 산식은 아니므로, 문서 전체의 정확한 크기 보증이 아니라 두 구현이 공유하는 보수적 판정 기준이다. 카드 수 제한이 아니라 직렬화된 저장 표현의 크기 제한이라는 점도 중요하다.

```mermaid
flowchart TD
  Input["생성 또는 번역된 카드 덱"] --> Compact["patch 제거와 파일 20개 제한"]
  Compact --> Try["rawDiff 30000자로 절단"]
  Try --> Fits{"덱 JSON UTF-8 크기가 예산 이하"}
  Fits -->|"예"| Save["data 언어 필드 병합 저장"]
  Fits -->|"아니오"| Half{"다음 절반 길이가 1000자 이상"}
  Half -->|"예"| Try
  Half -->|"아니오"| NoDiff["rawDiff 없이 반환"]
  NoDiff --> Save
```

*생성·번역 경로가 중복 데이터를 먼저 없애고 원문 diff의 세부도를 단계적으로 낮추는 흐름이다.*

## 축소 정책과 보존 규칙

`fitFlashcardDeckToBudget`은 후보 `rawDiff` 길이마다 모든 카드를 축소해 측정하고, 예산 이하가 되는 첫 표현을 선택한다.

1. 각 카드의 `metadata.files[].patch`를 제거한다. 같은 변경 내용은 `rawDiff`에 중복될 수 있으며, 파일 목록에는 `filename`, `raw_url` 등 나머지 메타데이터를 둔다.
2. `files`가 있으면 앞에서부터 20개만 남긴다.
3. `rawDiff`는 30,000자에서 시작해 `30,000 → 15,000 → 7,500 → …`처럼 절반씩 줄인다. 질문, 답변, highlight, 커밋·저장소·브랜치 메타데이터는 이 단계에서 그대로 둔다.
4. 1,000자 이상인 모든 후보도 예산을 넘으면 `rawDiff` 없이 반환한다.

이 과정은 `map`과 `slice(0, …)`를 사용하므로 **카드 순서를 바꾸거나 카드를 골라 삭제하지 않으며**, 파일도 원래 목록의 앞부분 순서를 유지한다. 대신 diff 없는 카드에서는 `rawDiff`가 있을 때만 표시되는 질문 재생성 버튼과 Diff 보기를 사용할 수 없다. 파일 보기의 원본 조회와 화면 동작은 [카드 생성 경로](generation-paths.md)를 참고한다.

### Markdown 안전 절단

`rawDiff`는 Markdown 코드 펜스를 포함할 수 있다. 절단 지점까지 `^``` ` 펜스가 홀수이면 닫는 ` ``` `를 추가하고, 언제나 `…(truncated)` 표식을 붙인다. 따라서 마지막 hunk나 코드 줄은 불완전할 수 있어도 이후 본문이 코드 블록으로 계속 해석되는 문제를 피하고, 표시 내용이 원문 전체가 아니라 예산 때문에 잘린 것임을 드러낸다.

### 보장 범위와 실패 여지

이 함수는 diff와 `patch`를 줄이는 **best-effort 축소기**다. 질문·답변·highlight·나머지 메타데이터만으로도 예산을 넘으면, 마지막 단계는 카드를 거부하거나 더 줄이지 않고 `rawDiff` 없는 덱을 반환한다. 따라서 이 반환값이 항상 전달받은 예산 이하라는 보장은 없다. 카드 필드를 추가하거나 비-diff 메타데이터가 커지는 변경은 이 실패 경로와 실제 Firestore 쓰기 실패를 함께 검증해야 한다.

또한 이 축소는 새 생성·번역 저장에 적용된다. 현재 언어 덱을 이미 읽은 뒤 브랜치를 보강하는 `useTodayFlashcards`의 best-effort 쓰기는 보강한 덱을 다시 축소하지 않는다. 기존 문서가 상한에 가까울 때 이 경로에서 늘어나는 필드도 예산 검사의 대상이 되도록 바꾸려면, 데이터 손실 없이 재적용할 정책을 별도로 결정해야 한다.

## 번역 덱의 남은 예산과 순서

오늘 문서에 현재 언어 덱이 없고 반대 언어 덱이 있으면 앱은 GitHub·카드 생성을 다시 하지 않고 `translateFlashcards`를 호출한다. 함수는 응답의 `i`번째 번역을 원본의 `i`번째 카드에 다시 합치고, 번역 항목이 부족하면 그 카드의 기존 question·answer를 유지한다. 그러므로 번역 결과는 원본 덱의 카드 순서와 메타데이터를 유지한 채 축소기로 전달된다.

두 언어 덱은 같은 문서 공간을 쓰므로 번역 결과에는 다음 값을 전달한다.

```ts
Math.min(
  FLASHCARD_DECK_BUDGET_BYTES,
  MAX_FLASHCARD_DOC_BYTES - measureFlashcardDeckBytes(otherDeck)
)
```

이는 기본 언어별 예산과 반대 언어 덱을 JSON으로 잰 뒤의 **남은 안전 예산 중 작은 값**을 번역 덱의 목표로 삼는 계산이다. 예산 도입 전에 저장된 반대 언어 덱이 큰 경우에도 새 번역 덱이 차지할 공간을 줄이려는 호환 처리다. 다만 반대 덱만으로 900,000 bytes를 넘으면 이 값은 음수가 될 수 있고, 앞서 본 diff 없는 fallback도 그 음수 목표를 충족시킨다는 보장은 없다. 이 경우 쓰기는 실패할 수 있으므로, 기존 과대 문서를 복구하는 정책으로 오해해서는 안 된다.

두 언어 덱이 모두 없을 때는 기본 450,000-byte 예산으로 축소하고 `setDoc(..., { merge: true })`로 해당 `data_{lang}` 필드만 기록한다. 앱의 전체 언어 선택 우선순위는 [카드 생성 경로](generation-paths.md)에 있다.

## 서버 사전 생성과 저장 경쟁

서버 사전 생성도 생성한 덱을 Functions 쪽 `fitFlashcardDeckToBudget`으로 축소한 뒤 `data_{language}`만 트랜잭션 병합 저장한다. 그러나 서버는 언어별 빈 칸을 나중에 독자적으로 채우지 않는다. 일반 읽기와 트랜잭션 내부에서 `data_ko`, `data_en` 중 **어느 하나라도** 비어 있지 않은 배열이면 저장을 포기한다. 앱이 자정 직후 먼저 생성한 문서를 덮어쓰지 않기 위해서이며, 나머지 언어를 채우는 책임은 위의 앱 번역 경로에 있다. 스케줄·완료 기록·재시도는 [오늘의 플래시카드 사전 생성](pregeneration.md)에 있다.

## 동기화 지점: 두 구현을 한 계약으로 바꾼다

`app/src/features/flashcard/lib/deck-size.ts`와 `functions/src/flashcard-deck-size.ts`는 별도 패키지이므로 코드를 공유하지 않고 같은 정책을 각각 구현한다. 특히 앱 구현만 `budgetBytes` 인자를 받아 번역 시 남은 예산을 적용하고, 서버 구현은 기본 언어별 예산만 쓴다. 다음은 한쪽만 바꾸면 안 되는 동기화 지점이다.

- `MAX_FLASHCARD_DOC_BYTES`, 언어별 기본 예산, diff 최대·최소 길이, 파일 수 상한
- JSON UTF-8 측정 방식과 `<=` 비교 조건
- `patch` 제거, 파일 보존 필드, diff 생략 fallback
- 코드 펜스 닫기와 `…(truncated)` 표식을 포함한 절단 형식
- 카드·파일 메타데이터 타입과, 새 필드가 남기는 비-diff 크기

한쪽만 변경하면 앱 즉시 생성·번역과 서버 사전 생성이 동일한 날짜 문서에 서로 다른 크기와 표현의 덱을 기록한다. 상수 또는 축소 규칙 변경은 두 파일과 세 저장 경로를 같은 PR에서 검토하고, 경계 크기, 열린 펜스, diff 없는 fallback, 큰 반대 언어 덱, 카드·파일 순서 보존을 같은 fixture로 대조하는 테스트를 추가하는 것이 안전하다.

## 별도 정책인 데모 캐시

`demoFlashcards/{cacheId}`는 사용자 날짜 덱과 다른 공개 캐시 모델이며, 언어마다 문서 하나를 만든다. 데모 사전 생성은 커밋당 파일을 10개, 각 `patch`를 4,000자로 제한한다. 이어 `{ repositoryFullName, lang, branch?, cards }` 전체 JSON의 UTF-8 크기를 재어 900,000 bytes보다 크면 **축소를 재시도하지 않고 저장을 건너뛴다**.

따라서 데모의 `MAX_DOCUMENT_BYTES = 900_000`은 같은 Firestore 한도를 고려한 독립적인 캐시 방어다. 이를 사용자 날짜 문서의 `data_ko`·`data_en` 공유 예산, 번역 시 남은 예산 계산, 또는 사용자 덱의 카드 축소 계약으로 사용해서는 안 된다.
