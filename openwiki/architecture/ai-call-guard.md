---
type: 보안 경계
title: AI 호출 비용·입력 보호 경계
description: 공개 AI HTTP 엔드포인트가 인증 상태별 쿼터와 서버 전용 카운터로 호출량을 제어하고, 입력 크기와 실패 응답을 처리하는 방식을 설명한다.
tags: [ai, security, cost-control, firebase]
sources:
  - id: openwiki-source-6a1f26bbf1befe09d5589480
    resource: repo://app/src/features/ai-generation/api/openaiApi.ts
  - id: openwiki-source-a04bcb0574c1bdde93d8da0a
    resource: repo://app/src/features/ai-generation/api/translateApi.ts
  - id: openwiki-source-154558270ce37c4ae3ee5619
    resource: repo://app/src/shared/api/auth-header.ts
  - id: openwiki-source-60b51f83565a4de6497fc329
    resource: repo://firestore.rules
  - id: openwiki-source-c4371dcf561815a8869a8951
    resource: repo://functions/src/ai-guard.ts
  - id: openwiki-source-658fd29abbfa6aaa597050c9
    resource: repo://functions/src/flashcard-generation.ts
  - id: openwiki-source-efe599ca5965128ca94a8620
    resource: repo://functions/src/openai.ts
  - id: openwiki-source-aa514403247ea10f60f7e50c
    resource: repo://functions/src/regenerateQuestion.ts
  - id: openwiki-source-667eb5d8c6e8dd4c13cc4171
    resource: repo://functions/src/translateFlashcards.ts
verified:
  - by: openwiki/0.7.0
    at: 2026-12-14T05:21:44.239Z
generated: { by: "openwiki/0.7.0", at: "2026-12-14T05:21:44.239Z" }
---

# 범위와 책임

`openaiChatCompletions`와 `translateFlashcards`는 랜딩 데모의 비로그인 호출을 수용하기 위해 CORS를 허용하고 `invoker: "public"`으로 배포되는 HTTP 함수다. 공개 URL은 접근 제어 수단이 아니다. 브라우저 클라이언트는 프로덕션에서는 `VITE_FUNCTIONS_URL_PROD`, 개발에서는 `/api`를 기본 주소로 삼아 함수 이름을 붙여 POST한다. 로그인 사용자는 Firebase ID 토큰을 `Authorization` 헤더에 넣고, 토큰이 없거나 가져오지 못하면 헤더 없이 호출한다.

따라서 이 경계의 목적은 엔드포인트를 숨기는 것이 아니라, 모델 요청 **전에** `consumeAiQuota`가 서버 소유 상태를 원자적으로 소비하게 하고 요청 크기를 제한하는 것이다. `openaiChatCompletions`는 공용 `requestFlashcardCompletion`을, `translateFlashcards`는 번역 전용 모델 호출을 사용하지만 둘 다 이 guard를 통과해야 한다.

`regenerateCardQuestion`은 별도 공개 AI 경로다. 이 함수는 `consumeAiQuota`를 사용하지 않고 `regenerateCounts` 또는 `demoRegenerateCounts`를 직접 관리한다. 그러므로 아래 `aiUsage` 쿼터, 트랜잭션, 선차감 의미를 질문 재생성에 적용해서는 안 된다.

```mermaid
flowchart TD
  Browser["Browser"] --> Request["POST 공개 AI 함수"]
  Request --> Validate["요청 형식과 입력 크기 검사"]
  Validate -->|거부| InputError["400 또는 413 응답"]
  Validate --> Guard["consumeAiQuota"]
  Guard --> HasBearer{"Bearer 헤더가 있는가"}
  HasBearer -->|예| Verify["Firebase ID 토큰 검증"]
  Verify -->|실패| AuthError["401 UNAUTHENTICATED"]
  Verify -->|성공| UserTx["uid 카운터 트랜잭션"]
  HasBearer -->|아니오| AnonTx["호출자와 익명 전역 카운터 트랜잭션"]
  UserTx -->|한도 도달| LimitError["429 응답"]
  AnonTx -->|한도 도달| LimitError
  UserTx -->|증분 완료| Model["OpenAI 호출"]
  AnonTx -->|두 카운터 증분 완료| Model
  Model --> Result["정규화 결과 또는 500 응답"]
```

*인증·익명 분기와 쿼터 차감 순서: 유효성 검사 뒤, 모델 호출 전에 해당 버킷의 트랜잭션이 성공해야 하며, 차감 완료 뒤의 모델 실패는 되돌리지 않는다.*

## 인증별 쿼터와 일 경계

`consumeAiQuota`는 `Authorization`이 정확히 `Bearer `로 시작할 때만 인증 경로로 간다. 이 경우 Admin SDK가 ID 토큰을 검증하고, 실패하면 익명 호출로 폴백하지 않고 `401` 및 `UNAUTHENTICATED`를 반환한다. 헤더가 없거나 Bearer 형식이 아니어야만 익명 경로가 선택된다. 이는 손상되었거나 만료된 토큰으로 익명 예산을 우회하는 것을 막는다.

유효한 토큰의 `uid`는 사용자별 카운터 키가 된다. 서버는 `users/{uid}.subscriptionTier === "pro"`인 사용자와 그 외 사용자를 구분해 서로 다른 인증 쿼터를 고른다. 익명 호출은 IP 해시별 버킷과 모든 익명 호출이 공유하는 전역 버킷을 함께 쓴다. 구체적인 상한은 `ai-guard.ts`의 `AUTHENTICATED_DAILY_LIMIT_FREE`, `AUTHENTICATED_DAILY_LIMIT_PRO`, `ANONYMOUS_DAILY_LIMIT`, `ANONYMOUS_GLOBAL_DAILY_LIMIT` 상수이며, 비용·서비스 정책을 바꿀 때 코드와 함께 변경·검증해야 하는 안전 경계다.

일일 집계 키는 `getTodayKST()`가 현재 시간에 KST 오프셋을 적용해 만든 `YYYY-MM-DD`다. 카운터 문서의 `date`가 오늘과 다르면 기존 `count`는 0으로 읽고, 다음 허용 요청이 새 날짜·카운트·`updatedAt`으로 기록한다. 별도 초기화 작업은 필요 없다.

## 서버 소유 카운터와 동시성 불변식

사용량은 `users/{uid}`가 아니라 `aiUsage`에 저장된다. Firestore 규칙에는 `aiUsage`에 대한 클라이언트 `match`가 없으므로 기본 거부이고, Functions의 Admin SDK가 읽고 쓴다. 반면 사용자 문서는 소유자가 삭제할 수 있으므로 그 문서에 사용량을 넣으면 문서 삭제·재생성으로 한도를 초기화할 수 있다. 데이터 접근 경계의 전체 규칙은 [Firestore 데이터 경계](firestore-data-boundary.md)를 참고한다.

- 인증 호출은 `user__${uid}` 문서를 Firestore 트랜잭션에서 읽어 오늘의 카운트가 등급별 상한보다 작을 때만 증가시킨다.
- 익명 호출의 키는 `X-Forwarded-For` 첫 IP 또는 `req.ip`을 SHA-256 해시한 값이다. 원본 IP를 문서 ID에 저장하지 않는다.
- 익명 경로는 `anon__${ipHash}`와 `anonGlobal`을 **하나의 트랜잭션**에서 읽고 쓴다. 전역 상한을 먼저 검사한 뒤 호출자별 상한을 검사하므로, 헤더를 바꿔 호출자별 식별을 분산해도 공유 버킷이 최종 비용 상한이 된다.
- 막힌 트랜잭션은 카운터를 바꾸지 않고 `429`를 반환한다. 호출자별 한도는 `LIMIT_EXCEEDED`, 익명 전역 한도는 `DEMO_BUDGET_EXCEEDED` 코드로 구별된다.

`X-Forwarded-For` 자체는 신뢰할 수 있는 출처 증명이 아니다. 현재 구현은 그 위조 가능성을 익명 전역 버킷으로 완화할 뿐, 개별 익명 호출자를 강하게 인증하지는 않는다. 더 강한 출처 증명이 필요하면 이 경계와 별도로 App Check 같은 검증 체계를 도입하고 운영 설정까지 함께 설계해야 한다.

## 입력 크기: 절단과 거부의 선택

호출 횟수만 제한하면 하나의 요청이 과도한 입력 토큰을 소비할 수 있다. 상한의 실제 값은 코드의 안전 경계이므로 여기에는 반복하지 않는다.

| 경로 | 코드상 경계 | 초과 처리 | 이유 |
| --- | --- | --- | --- |
| 카드 생성 `openaiChatCompletions` | `MAX_FLASHCARD_PROMPT_CHARS` | `requestFlashcardCompletion`이 입력 앞부분으로 절단하고 경고를 남긴 뒤 모델을 호출한다. | 큰 diff 때문에 생성 흐름 전체가 실패하지 않게 한다. |
| 카드 번역 `translateFlashcards` | `MAX_TRANSLATE_CARDS` | 카드 수가 초과하면 쿼터 차감과 모델 호출 전에 `413 PAYLOAD_TOO_LARGE`를 반환한다. | 배치 대응 관계를 보존한다. |
| 카드 번역 `translateFlashcards` | `MAX_TRANSLATE_PROMPT_CHARS` | 질문·답변 쌍을 JSON으로 직렬화한 길이가 초과하면 같은 `413`을 반환한다. | 입력 토큰을 제한하면서 카드 배열을 임의로 자르지 않는다. |

번역은 모델 결과의 각 항목을 원본 카드의 같은 인덱스에 붙인다. 반환 항목 수가 다르면 경고를 남기고 없는 번역은 원본 질문·답변을 유지한다. 따라서 생성 경로처럼 본문을 잘라 계속하는 방식은 번역의 데이터 대응 계약에 맞지 않는다.

## 선차감의 실패 의미와 응답 노출

두 보호 대상 함수에서 허용 결과가 나오면 Firestore 증분은 이미 커밋되어 있다. 이후 OpenAI 호출의 네트워크·비정상 상태 오류나 응답 JSON 파싱 오류에는 환불 또는 감소 처리가 없다. 이 선차감은 동시 요청이 같은 잔여 쿼터를 함께 통과하는 문제를 피하지만, 호출자는 성공 결과를 받지 못해도 쿼터를 소비할 수 있다.

입력 검증과의 순서는 경로별로 다르다. 번역은 메서드·요청 구조·카드 수·직렬화 길이를 모두 검사한 뒤 guard를 호출하므로 그 검증 오류는 쿼터를 소비하지 않는다. 카드 생성은 `text` 존재를 확인한 뒤 guard를 호출하고, 긴 본문 절단은 그 후 공용 모델 호출 안에서 수행한다. 따라서 “거부할 입력은 차감 전에 거부하고, 허용된 모델 시도는 결과와 무관하게 차감한다”는 원칙을 변경 시 유지해야 한다.

오류 본문도 보안 계약이다. guard 오류는 상태와 구조화 본문을 그대로 반환한다. 번역은 공급자 비정상 응답의 상태만 클라이언트 메시지에 포함하지만, 카드 생성의 `OpenAIRequestError` 처리기는 공급자 응답 본문도 포함한다. 외부 오류 세부 정보를 노출하지 않는 정책으로 바꾸려면 두 경로를 함께 조정해야 한다.

질문 재생성의 별도 카운터는 이와 다른 실패 의미를 가진다. 인증·데모 경로 모두 모델 호출과 응답 파싱이 성공한 뒤에 카운터를 기록하며, 읽기·한도 검사·쓰기가 단일 Firestore 트랜잭션으로 묶여 있지 않다. 재생성 정책을 공용 guard로 통합하거나 강화할 때는 이 차이를 명시적으로 해결해야 한다.

## 변경·운영 점검

- 함수 이름 또는 경로를 바꾸면 `openaiApi.ts`, `translateApi.ts`의 URL 조합과 개발 서버의 `/api` 프록시 재작성 규칙을 함께 바꾼다. 로컬 프록시 대상은 `VITE_FUNCTIONS_URL_LOCAL`에서 정한다.
- 쿼터 상한이나 등급 구분을 바꿀 때는 `ai-guard.ts`의 상수와 `subscriptionTier` 판정을 함께 검토한다. `subscriptionTier`는 클라이언트 쓰기가 막힌 서버 소유 필드여야 한다.
- `aiUsage` 문서 ID 접두사와 `anonGlobal`은 정책 상태다. 이름 변경이나 다른 컬렉션으로의 이전에는 기존 사용량의 연속성과 클라이언트 비쓰기 불변식을 계획해야 한다.
- 현재 `functions` 패키지에는 전용 테스트 파일이 없다. 변경 뒤에는 최소한 lint와 TypeScript 빌드를 실행하고, Emulator에서 무토큰·유효 토큰·잘못된 Bearer 토큰, 입력 초과, 한도 도달, 모델 실패 뒤 재호출을 확인한다.

```bash
pnpm --prefix functions run lint
pnpm --prefix functions run build
```

공용 카드 생성 호출과 사전 생성 경로의 관계는 [카드 생성 경로](../flashcard/generation-paths.md), 사전 생성의 입력 절단 적용은 [사전 생성](../flashcard/pregeneration.md), 배포 및 Emulator 절차는 [로컬 개발과 배포](../operations/local-development-and-deployment.md)에서 확인할 수 있다.
