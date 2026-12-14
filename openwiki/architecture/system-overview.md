---
type: system-architecture
title: 시스템 개요와 런타임 경계
description: React PWA, Firebase Auth·Firestore, Cloud Functions와 GitHub·OpenAI·FCM의 책임 및 데이터 흐름을 설명한다. 브라우저 권한 경계와 서버 전용 백그라운드 작업, 미배포 Stripe 코드의 상태를 함께 정리한다.
tags: [architecture, firebase, runtime, deployment]
verified:
  - by: openwiki/0.7.0
    at: 2026-12-14T05:21:44.239Z
sources:
  - id: openwiki-source-12b1b6adc0320b33d94219fd
    resource: repo://app/app.html
  - id: openwiki-source-ee3924761df5e544b67bc153
    resource: repo://app/index.html
  - id: openwiki-source-8d59ff908f10917ad5f58a57
    resource: repo://app/src/App.tsx
  - id: openwiki-source-3e6f4b4f8f3965d2e9e4ed43
    resource: repo://app/src/main.tsx
  - id: openwiki-source-1cc9cef288222413560b8ebf
    resource: repo://app/vite.config.ts
  - id: openwiki-source-e2d36065640e6201821ff884
    resource: repo://firebase.json
  - id: openwiki-source-60b51f83565a4de6497fc329
    resource: repo://firestore.rules
  - id: openwiki-source-354704af6b257d0a5d6ce676
    resource: repo://functions/package.json
  - id: openwiki-source-bcaca72a0469dfd8f568b3ca
    resource: repo://functions/src/flashcard-pregeneration.ts
  - id: openwiki-source-71672c63e7bcfecc58c67e0e
    resource: repo://functions/src/github.ts
  - id: openwiki-source-94f067e411507438068e4aeb
    resource: repo://functions/src/index.ts
  - id: openwiki-source-efe599ca5965128ca94a8620
    resource: repo://functions/src/openai.ts
  - id: openwiki-source-89ba699eeec5f26ffb1f3f63
    resource: repo://functions/src/schedule.ts
  - id: openwiki-source-d21d1984cc0c0d8b5a326634
    resource: repo://functions/src/stripe.ts
  - id: openwiki-source-7b16b1573c8ef4417ee924bc
    resource: repo://functions/src/timezone.ts
  - id: openwiki-source-541ae8313cfd3a449526d707
    resource: repo://functions/src/trending.ts
generated: { by: "openwiki/0.7.0", at: "2026-12-14T05:21:44.239Z" }
---

# 시스템 개요와 런타임 경계

CodeRecall은 정적 React/PWA 번들(`app`)과 별도 Node.js Functions 번들(`functions`)을 Firebase에 배포한다. 브라우저는 Firebase Auth로 로그인 상태를 관찰하고, Firestore 클라이언트 SDK로 본인 데이터와 공개 캐시를 규칙 범위 안에서 읽고 쓴다. 반대로 외부 API 호출, AI 사용량 차감, 사용자별 사전 생성 완료 기록, 정기 작업처럼 클라이언트가 신뢰 경계가 될 수 없는 일은 Cloud Functions와 Admin SDK가 맡는다.

```mermaid
flowchart LR
  Browser["브라우저 React PWA"]
  Hosting["Firebase Hosting"]
  Auth["Firebase Auth"]
  Rules{"Firestore rules"}
  Store[("Firestore")]
  Http["HTTP Functions"]
  Scheduler["Cloud Scheduler"]
  Tasks["Cloud Tasks"]
  TaskFn["태스크 Functions"]
  GitHub["GitHub"]
  OpenAI["OpenAI"]
  FCM["Firebase Cloud Messaging"]

  Browser --> Hosting
  Browser --> Auth
  Browser --> Rules
  Rules --> Store
  Browser -->|"HTTP 요청"| Http
  Http -->|"Admin SDK"| Store
  Http --> GitHub
  Http --> OpenAI
  Scheduler --> TaskFn
  Scheduler --> Tasks
  Tasks --> TaskFn
  TaskFn -->|"Admin SDK"| Store
  TaskFn --> GitHub
  TaskFn --> OpenAI
  TaskFn --> FCM
  FCM --> Browser
```

*브라우저의 규칙 적용 Firestore 경로와 Functions의 Admin SDK 경로, 그리고 Scheduler·Tasks로 시작되는 서버 작업의 런타임 경계를 나타낸다.*

## 브라우저 진입점과 Hosting 라우팅

Vite는 랜딩 `index.html`과 앱 `app.html`을 별도 Rollup 입력으로 빌드한다. 랜딩은 `landing-main.tsx`에서 `LandingPage`와 React Query를 시작하고, 앱은 `main.tsx`에서 `App`을 시작한다. 앱 진입점은 Firebase Messaging 서비스 워커도 등록한다. `App`은 Auth 상태를 구독하고 로그인 전에는 `Login`을, 로그인 후에는 사용자 문서와 오늘의 덱 상태에 따라 온보딩·카드·설정 화면을 선택한다.

PWA manifest의 `start_url`은 `/app`이고 Workbox의 `navigateFallback`도 `/app.html`이다. Firebase Hosting은 `app/dist`를 제공하며 `/app` 및 `/app/**`를 `app.html`로 rewrite한다. `/terms`와 `/privacy`는 별도 정적 HTML로 보낸다. 따라서 `/`은 랜딩 문서이고, 설치형 앱과 인증 앱의 SPA 탐색은 `/app` URL 계약에 속한다. 새 앱 경로나 HTML 진입점을 추가할 때는 Vite Rollup 입력, Hosting rewrite, PWA fallback을 함께 바꿔야 한다.

개발 서버에서 `/api` 요청은 모드에 따라 `VITE_FUNCTIONS_URL_LOCAL` 또는 `VITE_FUNCTIONS_URL_PROD`로 프록시되며, 프록시가 `/api` 접두사를 제거한다. 함수 이름이나 호출 기본 URL을 바꾸면 브라우저 API 클라이언트와 이 개발 프록시를 함께 점검한다.

## 배포 단위와 Firestore 권한 경계

`firebase.json`은 Hosting, Firestore 규칙, Functions를 한 Firebase 프로젝트 설정으로 묶는다. Functions는 `functions` 코드베이스를 배포 전에 TypeScript로 빌드하며, Node.js 22에서 실행된다. `functions/src/index.ts`는 Admin 앱을 초기화하고 HTTP·스케줄·태스크 트리거를 export하며, 전역 `maxInstances: 10`을 설정한다.

Firestore 규칙은 `users/{uid}`와 그 `flashcards` 하위 문서를 해당 사용자에게만 열고, 사용자 문서의 클라이언트 쓰기는 허용 필드와 형태 검사를 통과해야 한다. `meta/trendingRepos`와 `demoFlashcards`는 랜딩을 위해 비로그인 읽기를 허용하지만 클라이언트 쓰기는 열지 않는다. `aiUsage`와 `flashcardPregeneration`은 규칙 match가 없어 기본 거부이며 Admin SDK만 접근한다. Admin SDK는 규칙을 우회하므로 Functions는 인증, 입력, UID와 쓰기 대상을 자체적으로 검증해야 한다. 컬렉션별 계약은 [Firestore 데이터 경계](firestore-data-boundary.md)를 따른다.

## HTTP 요청: 인증·사용량·외부 API의 경계

일부 HTTP 함수는 브라우저 CORS preflight와 비로그인 랜딩 데모를 위해 `invoker: "public"`이다. 이는 URL 도달 권한일 뿐 데이터 권한이 아니다. GitHub 함수는 `Authorization`의 Firebase ID 토큰을 Admin Auth로 검증한 뒤, 검증된 UID의 `users/{uid}` 문서에서 GitHub 연동 설정과 허용 저장소를 읽고 GitHub API를 호출한다. 요청한 저장소가 설정 목록에 없으면 첫 설정 저장소를 사용하므로, 임의 저장소 이름을 외부 API에 전달하는 경로가 아니다. 자세한 접근 계약은 [GitHub 접근](../integrations/github-access.md)을 참고한다.

`openaiChatCompletions`는 공개 CORS 엔드포인트지만 모델 호출 전에 서버 전용 `aiUsage`에서 사용량 guard를 트랜잭션으로 실행한다. 로그인 호출은 검증된 UID와 구독 등급을 기준으로, 비로그인 호출은 요청 식별자와 전체 공유 카운터를 기준으로 제한한다. 이 카운터는 클라이언트가 삭제하거나 수정할 수 없는 컬렉션에 있어야 한다. 한도, 입력 크기, 실패 응답의 상세는 [AI 호출 guard](ai-call-guard.md)를 따른다.

```mermaid
sequenceDiagram
  participant Client as 브라우저
  participant Fn as 공개 HTTP Function
  participant Guard as AI usage guard
  participant Store as Firestore
  participant Model as OpenAI

  Client->>Fn: text와 선택 언어 요청
  Fn->>Guard: 모델 호출 전 quota 검사
  Guard->>Store: 서버 전용 카운터 트랜잭션
  alt 허용됨
    Guard-->>Fn: allowed
    Fn->>Model: 카드 생성 요청
    Model-->>Fn: 생성 결과
    Fn-->>Client: 정규화한 응답
  else 제한 또는 토큰 검증 실패
    Guard-->>Fn: 거부 상태
    Fn-->>Client: 오류 응답
  end
```

*공개 URL이라도 OpenAI 호출은 서버 전용 카운터 판정 이후에만 진행되는 요청 흐름을 나타낸다.*

## 외부 서비스와 정기 작업의 책임

| 구성요소 | 책임 | 주요 실패·경계 |
| --- | --- | --- |
| GitHub | 사용자 요청의 커밋·파일·저장소 조회와 Trending HTML 수집 | Trending은 공식 API 대신 HTML을 파싱한다. 브라우저는 Trending을 직접 읽지 않고 Firestore 캐시를 읽는다. |
| OpenAI | 카드 생성, 번역, 재생성, 데모 및 사용자 덱 사전 생성 | 공개 AI 요청은 사용량 guard 뒤에만 모델을 호출한다. 사전 생성의 일시 실패는 완료로 확정하지 않는다. |
| FCM | 사용자의 현지 선호 시각에 맞는 복습 리마인더 전송 | 서버가 푸시 설정 사용자를 조회하고 토큰을 묶어 보낸다. 앱은 서비스 워커를 등록해 수신 기반을 만든다. |
| `refreshTrendingRepos` | 매일 09:00 KST, `asia-northeast3`에서 Trending 상위 10개와 랜딩 데모 캐시 갱신 | 파싱 결과가 5개 미만이면 이전 목록 캐시를 보존한다. 목록 저장 뒤 데모 카드 생성 또는 오래된 카드 정리가 실패해도 목록 갱신은 되돌리지 않는다. |
| `sendDaily8amPush` | 매시 `asia-northeast3`에서 사용자 현지 시와 선호 시각을 비교해 리마인더 전송 | IANA 시간대 기준으로 비교하고, 일치하는 FCM 토큰을 500개 단위로 전송한다. 알림 클릭 데이터는 `/app`을 가리킨다. |
| `cleanupDeletedUsers` | 매일 12:00 KST, `asia-northeast3`에서 오래된 탈퇴 기록 정리 | 당일 KST 기준 기록만 남기고 이전 기록을 배치 삭제한다. |

푸시와 사전 생성은 Scheduler의 시간대만으로 사용자 현지 시간을 표현하지 않는다. 매시 실행한 뒤 `Intl.DateTimeFormat`으로 사용자 IANA 시간대의 시간과 날짜를 계산한다. 사전 생성은 유효하지 않은 시간대 설정을 대상에서 제외한다. 푸시 전송의 운영 세부 사항은 [푸시 알림](../operations/push-notifications.md)을 참고한다.

## 플래시카드 사전 생성: Scheduler에서 Task까지

사전 생성은 스케줄러가 모델 작업을 직접 수행하지 않는 두 단계 구조다. `scheduleFlashcardPregeneration`은 매시 정각에 사용자 현지 0시 이상 6시 미만인 후보 중 최근 활동 사용자만 골라 Cloud Tasks에 넣는다. 완료 기록이 같은 날짜면 건너뛰며, 태스크 ID는 사용자·날짜·현지 시를 포함해 같은 시각의 재시도 중복을 막는다. 등록 실패가 하나라도 있으면 예외를 던져 Scheduler 재시도를 유도한다.

`pregenerateUserFlashcards`는 `asia-northeast3` 태스크 함수로 실행된다. 최대 동시 디스패치는 5, 최대 시도 횟수는 3이다. 사용자별 설정과 GitHub 연동을 읽어 커밋 diff를 가져오고 OpenAI로 덱을 생성한 뒤 날짜 문서에 저장한다. 기존 덱을 먼저 확인하고 저장 트랜잭션에서 다시 확인하므로, 사용자가 앱에서 먼저 만든 덱을 덮어쓰지 않는다. 카드가 전혀 생성되지 않았지만 일부 조합이 실패한 경우에는 완료 기록을 남기지 않고 예외를 던져 재시도한다. 반대로 커밋 없음, 이미 존재, 저장 완료, 변경되지 않을 설정 문제는 완료 상태로 기록한다.

```mermaid
sequenceDiagram
  participant Scheduler as Cloud Scheduler
  participant Queue as Cloud Tasks
  participant Worker as pregenerateUserFlashcards
  participant Store as Firestore
  participant GitHub as GitHub
  participant Model as OpenAI

  Scheduler->>Store: 후보와 완료 기록 조회
  Scheduler->>Queue: 사용자별 태스크 등록
  Queue->>Worker: 태스크 디스패치
  Worker->>Store: 기존 덱 확인
  Worker->>GitHub: 대상 커밋 조회
  Worker->>Model: 카드 생성
  Worker->>Store: 트랜잭션으로 덱 재확인 및 저장
  Worker->>Store: 확정 결과만 완료 기록
```

*사전 생성은 후보 선정과 큐잉을 모델 작업에서 분리하고, 저장 시점의 재확인으로 앱 생성과 경합하지 않는다.*

생성·재시도·완료 상태의 상세는 [플래시카드 생성 경로](../flashcard/generation-paths.md)와 [사전 생성](../flashcard/pregeneration.md)을 따른다.

## Stripe 코드의 배포 상태

`functions/src/stripe.ts`에는 Checkout 세션 생성과 Stripe webhook 처리 코드가 있으며 `stripe` 패키지도 Functions 의존성에 있다. 그러나 현재 `functions/src/index.ts`는 `export * from "./stripe.js";`를 주석으로 남겨 두었다. Firebase Functions는 엔트리 모듈에서 export된 트리거만 배포하므로, 이 저장소 상태에서 `createCheckoutSession`과 `stripeWebhook`은 배포된 HTTP 엔드포인트가 아니다. 앱에 결제 복귀 화면 처리가 있거나 Firestore 규칙에 구독 필드 설명이 있더라도, 이를 실제 결제 연동 가용성으로 해석해서는 안 된다.

Stripe를 활성화하려면 export를 의도적으로 열고, 함수 구성·환경 설정·webhook 검증·배포 후 엔드포인트 등록을 하나의 변경으로 검토해야 한다. 구독 등급이 생성 경로에 미치는 계약과 활성화 전제는 [구독 entitlement 및 결제 경계](../subscription/entitlements-and-billing-boundary.md)를 참고한다.

## 변경과 검증의 우선순위

- **라우팅 변경:** `app.html`을 제공하는 Hosting rewrite, PWA fallback, manifest 시작 URL과 Vite 입력의 URL 계약을 함께 확인한다.
- **리전 또는 작업 변경:** 사전 생성 큐 경로에는 `locations/${REGION}/functions/pregenerateUserFlashcards`가 들어간다. 트리거만 다른 리전으로 옮기면 큐 연결이 깨질 수 있다.
- **동시성 변경:** 전역 `maxInstances: 10`과 태스크 `maxConcurrentDispatches: 5`는 별도 제한이다. 태스크 하나가 저장소와 복습 날짜 작업을 병렬화하므로, 값을 조정할 때는 외부 API 요청량과 Firestore 부하를 함께 평가한다.
- **규칙 또는 스키마 변경:** 공개 캐시에 개인 데이터나 연동 비밀을 추가하지 않는다. 사용량, 중복 방지, 완료 상태처럼 클라이언트가 수정하면 안 되는 값은 서버 전용 컬렉션에 두고, Admin SDK 함수의 인증·소유권 검증도 함께 검토한다.
- **대표 검증:** 전용 테스트 파일은 확인되지 않는다. `pnpm --filter app build`와 `pnpm --filter functions build`로 두 빌드 단위를 확인하고, Emulator 또는 배포 환경에서 Hosting rewrite, 공개 캐시의 비로그인 읽기, GitHub 인증 실패, AI guard 거부, 사전 생성의 재시도와 덱 경합 방지를 점검한다.
