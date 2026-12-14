---
type: entitlement-boundary
title: 구독 등급과 결제 배포 경계
description: Free/Pro entitlement가 저장소·덱 생성 범위·질문 재생성·AI 호출 한도에 적용되는 위치와 서버 소유 상태를 설명한다. Stripe 후보 구현이 Functions 엔트리포인트에서 export되지 않아 현재 배포 경로가 아니라는 경계도 정리한다.
tags: [subscription, entitlement, billing, stripe, firestore, firebase]
verified:
  - by: openwiki/0.7.0
    at: 2026-12-14T05:21:44.239Z
sources:
  - id: openwiki-source-38581190ff5761f7869b5cfa
    resource: repo://app/src/features/flashcard/model/useTodayFlashcards.ts
  - id: openwiki-source-7a846f530b2f164febf4ea55
    resource: repo://app/src/features/subscription/api/subscriptionApi.ts
  - id: openwiki-source-160da25a44dc70741e18b505
    resource: repo://app/src/features/subscription/model/use-regenerate-quota.ts
  - id: openwiki-source-0cd4096bf637d668d6da764c
    resource: repo://app/src/features/subscription/model/useSubscription.ts
  - id: openwiki-source-160c92eb52fdd31b0ea9d6a9
    resource: repo://app/src/pages/FlashCardViewer.tsx
  - id: openwiki-source-7d5ef70647429e121fc20eae
    resource: repo://app/src/pages/Pricing.tsx
  - id: openwiki-source-0e97256d55897f70f1346d0b
    resource: repo://app/src/pages/Settings.tsx
  - id: openwiki-source-60b51f83565a4de6497fc329
    resource: repo://firestore.rules
  - id: openwiki-source-c4371dcf561815a8869a8951
    resource: repo://functions/src/ai-guard.ts
  - id: openwiki-source-bcaca72a0469dfd8f568b3ca
    resource: repo://functions/src/flashcard-pregeneration.ts
  - id: openwiki-source-94f067e411507438068e4aeb
    resource: repo://functions/src/index.ts
  - id: openwiki-source-efe599ca5965128ca94a8620
    resource: repo://functions/src/openai.ts
  - id: openwiki-source-aa514403247ea10f60f7e50c
    resource: repo://functions/src/regenerateQuestion.ts
  - id: openwiki-source-d21d1984cc0c0d8b5a326634
    resource: repo://functions/src/stripe.ts
generated: { by: "openwiki/0.7.0", at: "2026-12-14T05:21:44.239Z" }
---

# 구독 등급과 결제 배포 경계

`subscriptionTier`는 단순한 화면 표시값이 아니라, 저장소 선택 수와 플래시카드 생성 범위, 질문 재생성, 일반 AI 호출의 서버 측 한도를 고르는 entitlement다. 현재 값의 권위자는 `users/{uid}` 문서이며, 클라이언트는 이를 실시간으로 읽어 UX를 맞추지만 직접 변경할 수 없다. 값이 없거나 예상 밖이면 각 소비자는 보수적으로 `free`로 처리한다.

이 페이지는 **현재 작동하는 entitlement 소비 경계**와 **아직 배포 엔트리포인트에 연결되지 않은 Stripe 후보 코드**를 분리한다. 생성 경로의 상세한 저장·fallback 규칙은 [플래시카드 생성·번역·재생성 경로](../flashcard/generation-paths.md), AI 호출 카운터의 인증·트랜잭션 경계는 [AI 호출 비용·입력 보호 경계](../architecture/ai-call-guard.md)를 참고한다.

## entitlement의 소유권과 읽기 모델

Firestore 규칙은 `subscriptionTier`, `subscriptionPeriodEnd`, `stripeCustomerId`를 서버 전용 필드로 취급한다. 사용자는 자신의 `users/{uid}` 문서를 읽을 수 있지만, 생성·갱신 요청의 변경 키는 클라이언트 허용 목록으로 제한되므로 이 필드를 추가·수정·삭제할 수 없다. `useSubscription`은 해당 문서를 구독해 UI용 상태를 만들며, 문서가 없거나 구독 중 오류가 나면 `free`를 반환한다.

따라서 entitlement를 소비하는 새 기능은 브라우저가 보낸 등급이나 로컬 상태를 신뢰하는 대신 서버에서 `users/{uid}.subscriptionTier`를 다시 읽어야 한다. 설정 화면도 저장소나 알림처럼 자기 소유 필드만 `merge`로 저장해야 서버 필드를 보존한다. 전체 데이터 경계와 허용 필드 계약은 [Firestore 소유권과 보안 경계](../architecture/firestore-data-boundary.md)에 있다.

| 상태 | 소유자 | 클라이언트 역할 | 의미 |
|---|---|---|---|
| `users/{uid}.subscriptionTier` | 서버 | 본인 문서를 구독해 표시·클라이언트 분기 | 정확히 `pro`일 때만 Pro, 나머지는 Free |
| `users/{uid}.subscriptionPeriodEnd` | 서버 | 만료일 표시용으로 읽기 | entitlement 갱신 후보 웹훅이 설정하거나 Free 전환 때 비움 |
| `users/{uid}.stripeCustomerId` | 서버 | 구독 hook이 읽을 수 있으나 현재 결제 경로의 권위는 아님 | 후보 Checkout 구현이 기존 고객을 재사용하려는 식별자 |
| `regenerateCounts/{uid}` | 서버 | 읽기 전용 구독으로 버튼 상태 표시 | 질문 재생성 HTTP 함수가 기록하는 일별 사용량 |
| `aiUsage` | 서버 | 직접 접근 불가 | 일반 AI 생성·번역 요청의 일별 쿼터 |

## 등급이 실제로 적용되는 지점

### 저장소 수와 오늘 덱 범위

`Settings`는 Free에서 한 저장소, Pro에서 최대 다섯 저장소만 저장하도록 선택 UI와 저장 직전 슬라이싱을 적용한다. Firestore 규칙 자체는 모든 사용자에게 목록 최대 다섯 개만 검증한다. 즉 규칙은 문서 크기·형식을 보호하지만, Free의 한 개 제한은 현재 클라이언트 UX에만 있다. 서버 사전 생성과 브라우저 즉시 생성은 저장된 `repositories` 전체를 순회하므로, 서버 측의 강한 Free 저장소 수 제한이 필요하다면 생성 주체에서도 명시적으로 검증해야 한다.

오늘 덱의 복습 날짜는 Free가 `[1, 7]`, Pro가 `[1, 7, 30]`이다. 브라우저의 `useTodayFlashcards`와 서버 사전 생성 태스크가 같은 판별 규칙을 각각 갖는다. 둘 중 하나만 바꾸면 즉시 생성한 덱과 새벽 사전 생성 덱이 서로 다른 입력 범위를 갖게 되므로 함께 변경해야 한다. 이미 저장된 오늘·현재 언어 덱이 있으면 등급과 무관하게 이를 먼저 표시하므로, 등급 변경만으로 기존 덱이 자동 재생성되지는 않는다.

```mermaid
flowchart TD
  UserDoc["users uid subscriptionTier"] --> ClientSub["useSubscription"]
  UserDoc --> ServerGen["사전 생성 태스크"]
  ClientSub --> Tier["pro 또는 free"]
  Tier --> Settings["저장소 선택 UX"]
  Tier --> BrowserDeck["오늘 덱 날짜 범위"]
  ServerGen --> ServerTier["서버 덱 날짜 범위"]
  Tier --> RegenDisplay["재생성 버튼 표시"]
  UserDoc --> AiGuard["일반 AI 쿼터 선택"]
  BrowserDeck --> Deck["사용자 날짜 덱"]
  ServerTier --> Deck
  RegenDisplay --> RegenApi["regenerateCardQuestion"]
```

*현재 entitlement 소비 흐름: 같은 사용자 문서의 등급을 클라이언트와 서버 생성 경계가 각자 읽으며, 덱 저장과 재생성 카운터는 별도 경로에 남는다.*

### 질문 재생성: 표시와 강제의 분리

카드 뷰어는 `useRegenerateQuota`가 읽은 `regenerateCounts/{uid}`와 현재 tier로 버튼을 미리 막는다. 하지만 이는 UX용이다. 실제 `regenerateCardQuestion`은 ID 토큰을 검증하고 사용자 문서에서 tier를 다시 읽은 뒤, Free/Pro별 일일 상한을 검사한다. 상한에 닿으면 `429`를 반환하고 AI 호출을 하지 않으며, 성공한 모델 응답을 파싱한 뒤에만 카운터를 기록한다. 카운터는 규칙상 본인 읽기만 가능해 사용자가 직접 초기화할 수 없다.

이 구현은 읽기·검사·쓰기 전체를 Firestore 트랜잭션으로 묶지 않는다. 동시 재생성 요청이 상한 근처에서 들어오면 둘 다 이전 카운트를 보고 통과할 가능성이 있으므로, 한도를 동시성까지 엄격하게 보장해야 한다면 검사와 증분을 트랜잭션으로 바꾸고 모델 호출의 선차감/실패 처리 정책을 정해야 한다.

### 일반 AI 생성·번역 한도

오늘 덱이 비어 브라우저가 AI 생성 또는 언어 번역을 요청하면 공개 HTTP 함수는 `consumeAiQuota`를 통과한다. 인증된 요청은 검증한 UID의 사용자 문서에서 `subscriptionTier === "pro"`인지 확인해 tier별 일일 한도를 고른다. 이 카운터는 `aiUsage`에 트랜잭션으로 기록되며 클라이언트는 읽거나 쓸 수 없다. guard는 모델 호출 **전**에 쿼터를 차감하므로, 이후 모델 요청이 실패해도 차감은 되돌아가지 않는다.

질문 재생성은 이 guard와 별개의 카운터·한도 체계를 쓴다. 두 기능의 숫자나 차감 시점을 같다고 가정하지 말고, 정책 변경 시 `ai-guard.ts`와 `regenerateQuestion.ts`를 각각 검토한다.

## 결제 코드와 실제 배포 경계

`functions/src/stripe.ts`에는 Checkout 세션 생성과 서명 검증 웹훅의 **후보 구현**이 있다. 인증된 요청으로 Checkout 세션을 만들고, 검증된 완료·구독 갱신·해지 이벤트에 따라 Admin SDK로 `subscriptionTier`와 기간 필드를 병합 갱신하는 구조다. 이 쓰기는 Firestore 클라이언트 규칙을 우회하는 서버 경로여야 하므로 entitlement 소유권 모델과 맞는다.

그러나 현재 `functions/src/index.ts`는 `stripe.ts`의 export를 주석 처리했다. Firebase Functions는 이 엔트리포인트에서 export된 함수만 배포 대상으로 발견하므로, 저장소에 `createCheckoutSession`과 `stripeWebhook` 구현이 있어도 현재 Functions 배포에는 포함되지 않는다. 프런트엔드의 `Pricing`은 `/createCheckoutSession` 호출 코드를 갖지만, 설정 화면의 Free 업그레이드 버튼도 아직 Pricing 이동 대신 준비 중 알림을 보인다. 이를 운영 가능한 결제 기능이나 entitlement 갱신 경로로 문서화하면 안 된다.

```mermaid
sequenceDiagram
  participant Browser as 브라우저
  participant Candidate as stripe.ts 후보 함수
  participant Stripe as Stripe
  participant UserDoc as users uid
  participant Entry as index.ts 엔트리포인트

  Browser->>Candidate: Checkout 세션 요청 후보
  Candidate->>Stripe: 세션 생성 후보
  Stripe->>Candidate: 서명된 웹훅 후보
  Candidate->>UserDoc: Pro 또는 Free entitlement 병합 후보
  Entry-->>Candidate: 현재 export하지 않음
```

*후보 결제 갱신 흐름과 배포 경계: `stripe.ts` 안의 함수 관계는 존재하지만, `index.ts`가 export하지 않으므로 마지막 점선은 현재 배포에 연결되지 않았음을 뜻한다.*

### 활성화 전에 함께 확인할 사항

1. `functions/src/index.ts`에서 Stripe 함수 export를 의도적으로 활성화하고 Functions를 배포한다. 프런트엔드 번들은 배포 시점의 Functions URL을 사용하므로 Hosting 산출물과 Functions를 함께 검증한다. 기본 빌드·배포 순서는 [로컬 개발과 Firebase 배포](../operations/local-development-and-deployment.md)를 따른다.
2. 웹훅 서명 검증과 필요한 서버 설정을 배포 환경에서 제공하고, 성공·구독 상태 변경·해지 이벤트가 사용자 문서의 entitlement를 기대대로 병합하는지 시험한다. 비밀 값 자체를 브라우저 코드나 문서에 넣지 않는다.
3. `Pricing` 진입 UX와 설정의 업그레이드 버튼을 같은 출시 상태로 맞춘다. 호출 주소가 존재해도 엔트리포인트가 export하지 않으면 요청은 배포 함수에 도달하지 않는다.
4. tier 상향·하향 뒤 저장소 수, 새로 만드는 오늘 덱의 날짜 범위, 재생성 `429`, 일반 AI 쿼터를 각각 검증한다. 특히 기존 덱과 저장소 목록은 entitlement 변경만으로 정리되지 않는다는 점을 테스트 케이스에 포함한다.

현재 이 영역의 전용 테스트 파일은 확인되지 않는다. 최소한 Functions 단위 테스트는 웹훅 이벤트별 문서 변경과 재생성 한도 경합을, 통합 테스트는 export된 HTTP 함수와 Firestore 규칙의 클라이언트 쓰기 거부를 다루는 것이 안전하다.
