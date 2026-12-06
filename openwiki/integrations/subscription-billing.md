---
type: 결제 통합
title: 구독 등급과 Stripe 결제 배선 상태
description: Free/Pro 등급이 저장소·복습·AI·질문 재생성 제한에 연결되는 방식과 Stripe Checkout·웹훅의 Firestore 소유권을 설명한다. 구현은 존재하지만 Stripe Functions가 현재 배포 export에서 제외된 상태를 함께 다룬다.
tags: [subscription, stripe, firebase, billing]
verified:
  - by: openwiki/0.7.0
    at: 2026-12-06T22:07:19.319Z
sources:
  - id: openwiki-source-38581190ff5761f7869b5cfa
    resource: repo://app/src/features/flashcard/model/useTodayFlashcards.ts
  - id: openwiki-source-7a846f530b2f164febf4ea55
    resource: repo://app/src/features/subscription/api/subscriptionApi.ts
  - id: openwiki-source-160da25a44dc70741e18b505
    resource: repo://app/src/features/subscription/model/use-regenerate-quota.ts
  - id: openwiki-source-0cd4096bf637d668d6da764c
    resource: repo://app/src/features/subscription/model/useSubscription.ts
  - id: openwiki-source-7d5ef70647429e121fc20eae
    resource: repo://app/src/pages/Pricing.tsx
  - id: openwiki-source-0e97256d55897f70f1346d0b
    resource: repo://app/src/pages/Settings.tsx
  - id: openwiki-source-585e926792f66437f97353b7
    resource: repo://app/src/shared/api/apiClient.ts
  - id: openwiki-source-60b51f83565a4de6497fc329
    resource: repo://firestore.rules
  - id: openwiki-source-c4371dcf561815a8869a8951
    resource: repo://functions/src/ai-guard.ts
  - id: openwiki-source-bcaca72a0469dfd8f568b3ca
    resource: repo://functions/src/flashcard-pregeneration.ts
  - id: openwiki-source-94f067e411507438068e4aeb
    resource: repo://functions/src/index.ts
  - id: openwiki-source-aa514403247ea10f60f7e50c
    resource: repo://functions/src/regenerateQuestion.ts
  - id: openwiki-source-d21d1984cc0c0d8b5a326634
    resource: repo://functions/src/stripe.ts
generated: { by: "openwiki/0.7.0", at: "2026-12-06T22:07:19.319Z" }
---

# 구독 등급과 Stripe 결제 배선 상태

이 시스템의 구독 권한 원천은 클라이언트가 아니라 `users/{uid}`의 서버 전용 `subscriptionTier`다. 브라우저는 이 문서를 구독해 화면을 조정하지만, 결제 완료 URL 자체는 권한을 바꾸지 않는다. 의도된 권한 변경자는 Stripe 서명 검증을 통과한 웹훅이며, Cloud Functions Admin SDK로 Firestore 투영을 병합한다.

> **현재 배포 주의:** `functions/src/stripe.ts`에는 `createCheckoutSession`과 `stripeWebhook` 구현이 있으나, `functions/src/index.ts`의 `export * from "./stripe.js";`가 주석 처리되어 있다. 따라서 현재 Functions 배포물에는 두 HTTP 엔드포인트가 포함되지 않는다. `Pricing` 화면의 Checkout 호출 코드는 존재하지만, 이 상태에서는 `/createCheckoutSession`을 서비스 엔드포인트로 기대하면 안 된다. 또한 Settings의 Free 업그레이드 버튼은 Pricing 이동 대신 준비 중 알림을 표시한다.

## 등급은 여러 런타임의 입력이다

`useSubscription`은 로그인 사용자의 `users/{uid}`를 실시간 구독하고, 문서가 없거나 읽기에 실패하거나 값이 정확히 `pro`가 아니면 Free로 해석한다. 따라서 UI는 낙관적으로 Pro를 부여하지 않는다. 서버의 AI guard, 질문 재생성 함수, 사전 생성 작업도 같은 방식으로 `subscriptionTier === "pro"`만 Pro로 판정한다.

| 적용 지점 | Free | Pro | 권한 판정 위치 |
| --- | --- | --- | --- |
| 선택 저장소 | 1개 | 최대 5개 | Settings가 저장 전 목록을 제한하고 Firestore 규칙은 모든 사용자에게 최대 5개와 항목 형태를 검증 |
| 카드 복습 간격 | 1일·7일 전 | 1일·7일·30일 전 | `useTodayFlashcards`와 서버 사전 생성 작업이 각각 `subscriptionTier`로 날짜 목록 선택 |
| 일반 AI 생성·번역 호출 | 일일 100회 | 일일 300회 | `consumeAiQuota`가 서버에서 `aiUsage` 트랜잭션으로 차감 |
| 질문 재생성 | 일일 3회 | 일일 20회 | `regenerateCardQuestion`이 서버에서 `regenerateCounts/{uid}` 검사 |
| 설정 화면 기능 | 고정 알림 시간, 과거 날짜 복습·내보내기 없음 | 알림 시각 선택, 과거 날짜 복습·내보내기 | `Settings`의 tier 조건부 UI |

저장소 제한은 UI만의 약속이 아니다. 규칙은 저장소 배열을 최대 5개로 제한하고, Settings는 Free에서 하나를 선택·저장하며 Pro에서만 추가한다. 다만 규칙은 Free의 1개 상한까지는 강제하지 않으므로, 클라이언트 우회에 대한 Free 저장소 권한의 서버 측 강제점은 현재 없다. 반면 카드 복습, 일반 AI 호출, 질문 재생성은 Functions가 Firestore에서 등급을 다시 읽어 제한을 정한다.

```mermaid
flowchart TD
  User["로그인 사용자"] --> Pricing["Pricing Checkout 선택"]
  Pricing --> Browser["createCheckoutSession 요청"]
  Browser --> CheckoutFn["createCheckoutSession 함수"]
  CheckoutFn --> Auth["Firebase ID 토큰 검증"]
  Auth --> Stripe["Stripe Checkout Session 생성"]
  Stripe --> Hosted["Stripe Checkout"]
  Hosted --> Webhook["stripeWebhook"]
  Webhook --> Verify["stripe-signature와 raw body 검증"]
  Verify --> Firestore["users uid 구독 필드 병합"]
  Firestore --> Clients["useSubscription 및 서버 제한"]
```

*이는 Stripe export를 활성화했을 때의 의도된 결제·웹훅·Firestore 권한 투영 흐름이다. 현재는 `index.ts`가 Stripe 모듈을 export하지 않아 `CheckoutFn`과 `Webhook`이 배포되지 않는다.*

## Firestore 필드 소유권

`users/{uid}`는 사용자 설정과 서버 권한 투영이 공존하는 문서다. 클라이언트 규칙은 소유자 읽기를 허용하지만, 생성·갱신에서 허용 목록의 클라이언트 소유 필드만 바꿀 수 있게 한다. `subscriptionTier`, `subscriptionPeriodEnd`, `stripeCustomerId`는 이 목록 밖이므로 브라우저가 생성·수정·삭제할 수 없다. Admin SDK는 규칙을 우회하므로 웹훅만 이 필드를 쓸 수 있다.

| 필드 또는 경로 | 소유자 | 목적과 쓰기 방식 |
| --- | --- | --- |
| `users/{uid}.repositories`, 푸시·시간대·언어 등 | 로그인 클라이언트 | 규칙 검증을 통과한 필드만 `merge` 저장 |
| `users/{uid}.subscriptionTier` | Stripe 웹훅 | `free` 또는 `pro` 권한 투영 |
| `users/{uid}.subscriptionPeriodEnd` | Stripe 웹훅 | Pro 기간 종료 시각 또는 Free일 때 `null` |
| `users/{uid}.stripeCustomerId` | Stripe 웹훅 | 후속 Checkout에서 기존 Stripe 고객을 선택하는 서버 전용 연결값 |
| `regenerateCounts/{uid}` | 질문 재생성 함수 | 사용자는 읽기만 가능하며, 일일 잔여량 표시의 데이터 원본 |
| `aiUsage` | AI guard | 규칙에 허용 경로가 없는 서버 전용 일일 호출량 |

Settings는 문서를 통째로 덮어쓰지 않고 `setDoc(..., { merge: true })`로 자기 필드만 저장한다. 이 병합 단위를 유지해야 설정 저장이 웹훅이 쓴 구독 필드를 지우지 않는다. 반대로 구독 상태를 사용자가 수정할 수 있게 하거나, 사용자 문서의 전체 덮어쓰기를 도입하면 결제 권한 경계가 무너진다. 전체 접근 모델은 [Firestore 데이터 소유권과 보안 경계](../architecture/firestore-data-boundary.md)를 참고한다.

## Checkout과 웹훅의 의도된 계약

활성화 시 `Pricing`은 `monthly` 또는 `yearly`만 보내고, 공용 `apiClient` 인터셉터가 Firebase ID 토큰을 `Authorization` 헤더에 추가한다. `createCheckoutSession`은 POST만 받으며 토큰을 검증해 UID를 얻은 뒤 서버 환경의 가격 ID를 선택한다. 브라우저가 가격 식별자나 사용자 UID를 권한 값으로 정하지 않는다. 함수는 Firestore의 기존 `stripeCustomerId`를 우선 사용하고, 없으면 Auth의 이메일을 Checkout 고객 정보에 사용하며, UID는 `client_reference_id`와 subscription metadata에 넣는다.

성공·취소 URL은 `returnUrlBase`에 `/#settings`와 상태 쿼리를 붙여 만든다. 현재 구현은 이 base URL의 허용 origin을 검증하지 않으므로, 활성화 전에 신뢰할 복귀 origin 정책을 추가하거나 호출자 입력을 제거해야 한다. 성공 URL은 Settings의 성공 메시지를 위한 UX 신호일 뿐이고, Firestore 등급 갱신을 대신하지 않는다.

`stripeWebhook`은 POST만 허용하고 `STRIPE_WEBHOOK_SECRET` 및 `stripe-signature`가 있어야 한다. Firebase가 제공한 `rawBody`를 우선 사용해 `constructEvent`로 서명을 검증하며, 검증 실패에는 `400`을 돌려 어떤 Firestore 변경도 하지 않는다. 서명 검증 뒤 처리하는 이벤트와 결과는 다음과 같다.

- `checkout.session.completed`: session의 `client_reference_id`를 우선하고 없으면 subscription metadata의 `firebase_uid`를 사용한다. Stripe에서 subscription을 다시 조회해 기간 종료 시각과 고객 ID를 얻고 `setPro`가 `subscriptionTier: "pro"`를 병합한다.
- `customer.subscription.updated` 및 `customer.subscription.deleted`: subscription metadata의 UID를 찾고, 상태가 `active` 또는 `trialing`이면 Pro 기간 종료 시각을 갱신한다. 그 밖의 상태이면 `setFree`가 tier를 Free로, 기간 종료를 `null`로 병합한다.
- 다른 이벤트는 성공 응답만 하고 무시한다. 처리 중 오류는 `500`을 반환하므로 Stripe 전달 재시도의 대상이 될 수 있다.

이 설계에서 `stripeCustomerId`와 Pro 기간은 클라이언트 복귀 시점이 아니라 Stripe가 서명한 이벤트를 기준으로 갱신된다. 웹훅 endpoint와 Stripe 이벤트 구독을 구성할 때는 raw request body가 바뀌지 않도록 유지해야 한다. 비밀 키·가격 ID·웹훅 secret은 모두 Functions 런타임 환경 변수로만 제공하고 저장소, 번들, 로그, 위키에 넣지 않는다.

## 질문 재생성: UI 표시는 보조이고 서버가 최종 집행자다

`useRegenerateQuota`는 `regenerateCounts/{uid}`를 실시간 구독해 KST 기준 오늘의 `count`만 표시하고, tier별 상한보다 작은지로 버튼을 잠근다. 읽기 오류도 0회로 표시한다. 이 훅은 UX용이며 신뢰 경계가 아니다. 카드 화면은 요청 전에 `canRegenerate`를 확인하지만, `regenerateCardQuestion`은 ID 토큰을 검증하고 사용자 문서의 등급·카운터·오늘 날짜를 다시 검사해 한도 초과 시 `429`를 반환한다.

서버는 OpenAI 응답을 성공적으로 파싱한 뒤에만 `{ date, count: count + 1, updatedAt }`을 `regenerateCounts/{uid}`에 기록한다. 그러므로 모델·파싱 실패는 이 재생성 몫을 소비하지 않는다. 다만 읽기, 한도 검사, 모델 호출, 기록이 하나의 Firestore 트랜잭션이 아니므로 동시 요청이 같은 카운트를 읽어 상한을 넘겨 통과할 수 있다. 엄격한 차감 원자성이 필요하면 단순 UI 변경이 아니라 서버의 예약 또는 트랜잭션 설계를 바꿔야 한다. 카드 생성과 사전 생성의 등급별 복습 경로는 [플래시카드 생성·번역·질문 재생성 경로](../flashcard/generation-paths.md), 서버 전용 카운터 원칙은 [공개 AI 호출의 인증·할당량·입력 경계](../architecture/ai-call-guard.md)를 함께 확인한다.

## 활성화·배포 체크리스트

1. **배선 활성화:** `functions/src/index.ts`의 Stripe export 주석을 해제한 뒤 Functions를 빌드·배포한다. 이 변경 전에는 프런트엔드 호출과 `stripe.ts` 파일만으로 HTTP endpoint가 생성되지 않는다.
2. **서버 설정:** 런타임에 Stripe 비밀 키, 두 가격 ID, 웹훅 서명 secret을 제공한다. 누락된 비밀 키·가격 ID는 Checkout 생성 오류가 되고, webhook secret 또는 서명이 없으면 웹훅은 `400`으로 거부된다.
3. **외부 구성:** Stripe가 배포된 `stripeWebhook` URL로 필요한 Checkout·subscription 이벤트를 전달하도록 구성하고, 서명 검증이 성공하는지 확인한다. 가격이나 고객 ID를 프런트엔드 설정으로 옮기지 않는다.
4. **권한·회귀 확인:** 로그인/비로그인 Checkout 요청, 잘못된 메서드·토큰·웹훅 서명, 완료·활성 갱신·비활성화 이벤트의 Firestore 투영, Settings의 병합 저장 후 서버 필드 보존을 검증한다. Free와 Pro에서 저장소·복습 날짜·AI guard·질문 재생성의 서버 판정도 각각 확인한다.
5. **빌드 확인:** Functions에는 전용 테스트 스위트가 없으므로 최소한 정적 검사와 컴파일을 수행하고, 실제 결제 이벤트 검증은 격리된 테스트 환경에서 한다.

```bash
pnpm --prefix functions run lint
pnpm --prefix functions run build
```

배포 시 Functions predeploy 빌드와 Hosting 번들의 별도 배포 순서, 로컬 Emulator의 범위는 [로컬 실행과 Firebase 배포](../operations/local-development-and-deployment.md)를 따른다. Stripe export를 활성화하는 변경은 Functions 배포 대상 자체를 바꾸므로, 활성 프로젝트와 배포된 HTTP endpoint를 먼저 확인한 뒤 진행한다.
