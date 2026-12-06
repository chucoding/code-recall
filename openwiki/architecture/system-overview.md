---
type: system-architecture
title: 시스템 경계와 런타임 개요
description: React/PWA 클라이언트, Firebase Auth·Firestore, HTTP·스케줄·태스크 Functions 및 외부 서비스가 카드 경험을 구성하는 책임과 배포 경계를 설명한다.
tags: [architecture, firebase, runtime, deployment]
verified:
  - by: openwiki/0.7.0
    at: 2026-12-06T22:07:19.319Z
sources:
  - id: openwiki-source-8d59ff908f10917ad5f58a57
    resource: repo://app/src/App.tsx
  - id: openwiki-source-e4f0bc11a3299c1766d09546
    resource: repo://app/src/features/flashcard/api/demo-cache.ts
  - id: openwiki-source-bfb9ae1b0bf4894421ba55ae
    resource: repo://app/src/features/trending-repos/api/repos.ts
  - id: openwiki-source-3e6f4b4f8f3965d2e9e4ed43
    resource: repo://app/src/main.tsx
  - id: openwiki-source-585e926792f66437f97353b7
    resource: repo://app/src/shared/api/apiClient.ts
  - id: openwiki-source-1cc9cef288222413560b8ebf
    resource: repo://app/vite.config.ts
  - id: openwiki-source-e2d36065640e6201821ff884
    resource: repo://firebase.json
  - id: openwiki-source-60b51f83565a4de6497fc329
    resource: repo://firestore.rules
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
  - id: openwiki-source-667eb5d8c6e8dd4c13cc4171
    resource: repo://functions/src/translateFlashcards.ts
  - id: openwiki-source-541ae8313cfd3a449526d707
    resource: repo://functions/src/trending.ts
generated: { by: "openwiki/0.7.0", at: "2026-12-06T22:07:19.319Z" }
---

# 시스템 경계와 런타임 개요

CodeRecall은 정적 브라우저 번들(`app`)과 별도 Node.js Functions 번들(`functions`)을 Firebase에 배포한다. 브라우저는 Firebase Auth로 세션을 얻고, 본인 데이터와 공개 캐시에는 Firestore 클라이언트 SDK로 접근한다. 반대로 GitHub 토큰, OpenAI API 키, 사용량 계수, 사전 생성 완료 기록처럼 신뢰할 수 없는 클라이언트에 둘 수 없는 책임은 HTTP Functions 또는 백그라운드 Functions가 Admin SDK로 처리한다. Functions는 단순 프록시가 아니라 인증·비용 제어·외부 연동·서버 전용 상태 변경의 경계다.

```mermaid
flowchart LR
  Browser["React PWA 브라우저"]
  Hosting["Firebase Hosting"]
  Auth["Firebase Auth"]
  Rules{"Firestore 규칙"}
  Store[("Firestore")]
  Http["공개 HTTP Functions"]
  Admin["Admin SDK 서버 경로"]
  Scheduler["Cloud Scheduler"]
  Queue["Cloud Tasks"]
  GitHub["GitHub API 및 Trending"]
  OpenAI["OpenAI API"]
  FCM["Firebase Cloud Messaging"]

  Browser --> Hosting
  Browser --> Auth
  Browser --> Rules
  Rules --> Store
  Browser -->|"CORS HTTP 요청"| Http
  Http --> Admin
  Admin --> Store
  Http --> GitHub
  Http --> OpenAI
  Scheduler --> Admin
  Admin --> Queue
  Queue --> Admin
  Admin --> GitHub
  Admin --> OpenAI
  Admin --> FCM
  FCM --> Browser
```

*브라우저의 규칙 적용 Firestore 경로, HTTP 진입점, 그리고 Admin SDK를 사용하는 정기·태스크 경로의 분리를 나타낸다.*

## 브라우저와 Hosting 경계

Vite는 랜딩 `index.html`, 인증 앱 `app.html`, 약관·개인정보 HTML을 별도 Rollup 입력으로 빌드한다. `main.tsx`는 React 앱을 마운트하고 `/firebase-messaging-sw.js` 서비스 워커를 등록한다. 앱 컴포넌트는 Auth 상태를 구독하고, 로그인한 사용자의 `users/{uid}` 문서를 직접 읽어 온보딩 필요 여부를 판단한다. PWA manifest의 시작 경로는 `/app`이다.

Firebase Hosting의 배포 대상은 `app/dist`다. `/app`과 `/app/**`만 `app.html`로 rewrite하며 `/terms`, `/privacy`는 각각 정적 HTML로 보낸다. 서비스 워커의 `navigateFallback`도 `/app.html`이다. 따라서 `/`은 앱 SPA fallback이 아닌 랜딩 문서를 제공한다. 새 진입점이나 라우트를 추가할 때는 Vite 입력, Hosting rewrite, PWA fallback이 동일한 URL 계약을 유지하는지 함께 확인해야 한다.

개발 서버에서는 `/api` 요청을 모드별 `VITE_FUNCTIONS_URL_LOCAL` 또는 `VITE_FUNCTIONS_URL_PROD`로 프록시하고 접두사를 제거한다. 프로덕션의 브라우저 API 클라이언트는 `VITE_FUNCTIONS_URL_PROD`를 base URL로 사용하고 Firebase ID 토큰을 `Authorization: Bearer` 헤더에 붙인다. Functions 이름이나 URL을 바꾸면 이 클라이언트 계약도 함께 변경해야 한다.

## Firestore: 클라이언트 규칙 경로와 서버 경로

클라이언트 SDK 접근은 `firestore.rules`의 허가를 통과한다. `users/{uid}`와 그 `flashcards` 서브컬렉션은 소유자만 접근할 수 있으며, 사용자 문서의 클라이언트 쓰기는 허용 필드와 형식으로 제한된다. 랜딩이 읽는 `meta/trendingRepos`와 `demoFlashcards`는 비로그인 사용자도 읽을 수 있는 공개 읽기 캐시다.

반면 `aiUsage`, `demoRegenerateCounts`, `flashcardPregeneration`에는 규칙 match가 없으므로 기본 거부이며 Admin SDK만 다룬다. `regenerateCounts`도 사용자는 읽기만 가능하다. Functions의 Admin SDK는 규칙을 우회하므로, 서버가 UID·입력·쓰기 대상을 자체 검증해야 한다. 컬렉션별 세부 계약은 [Firestore 데이터 경계](firestore-data-boundary.md)를 따른다.

이 분리는 랜딩의 가용성에도 적용된다. 랜딩은 GitHub Trending을 브라우저에서 직접 조회하지 않고 공개 Firestore 캐시를 읽는다. 캐시 또는 데모 카드 읽기가 실패할 때의 클라이언트 동작은 호출 측에서 처리하며, 캐시 쓰기와 정리는 서버 스케줄러의 책임이다.

## HTTP Functions와 외부 서비스

`functions/src/index.ts`는 Admin 앱을 초기화하고 HTTP, 스케줄, 태스크 트리거를 export한다. 전역 `maxInstances: 10`은 컨테이너 수 상한이다. HTTP Functions는 `asia-northeast3`에서 CORS 및 `invoker: "public"` 설정으로 배포될 수 있다. 이는 URL 도달과 preflight를 허용한다는 뜻일 뿐 개인 데이터나 비용 발생 작업을 무인증으로 허용한다는 뜻은 아니다.

- **GitHub 경로:** 브라우저는 ID 토큰을 보낸다. 서버는 Admin Auth로 이를 검증하고, 해당 `users/{uid}` 문서에서 GitHub 토큰과 허용된 `repositories`를 읽은 뒤 GitHub API를 호출한다. 요청의 저장소 값은 사용자의 허용 목록에 있을 때만 채택한다.
- **AI 경로:** `openaiChatCompletions`와 `translateFlashcards`는 `OPENAI_API_KEY`를 서버에서만 읽는다. 모델 호출 전 `consumeAiQuota`를 실행하며, 번역은 카드 수와 프롬프트 길이도 거부 기준으로 둔다. 질문 재생성은 로그인 사용자에는 ID 토큰과 `regenerateCounts`를, 데모에는 기기 식별자 기반 카운터를 사용해 별도 일일 한도를 적용한다. 구체적인 guard와 한도는 [공개 AI 함수 호출 경계](ai-call-guard.md)를 참고한다.
- **FCM:** 브라우저는 서비스 워커를 등록해 수신 기반을 마련하고, 전체 사용자 토큰 조회와 발송은 Admin Messaging을 사용하는 스케줄 작업이 맡는다.

`functions/src/stripe.ts`에는 Checkout 세션과 웹훅 구현이 존재하지만, 현재 `functions/src/index.ts`에서 `export * from "./stripe.js";`가 주석 처리되어 있다. 따라서 현 배포 진입점에는 Stripe HTTP Functions가 포함되지 않는다. 클라이언트에 `createCheckoutSession` 호출 코드가 있어도, 이 상태에서는 해당 함수가 배포된 endpoint라는 전제로 운영할 수 없다. 관련 구현 의도는 [구독 결제](../integrations/subscription-billing.md)를 참고한다.

## 스케줄러와 태스크: 서로 다른 실행 계약

스케줄러는 정해진 시각에 관리 작업을 시작하고, Cloud Tasks는 사용자별 생성 작업을 재시도·동시성 제한 아래 전달한다. 둘 다 Admin SDK를 사용하지만 실행 단위와 실패 의미가 다르다.

| 작업 | 시간·리전 | 책임과 실패 의미 |
| --- | --- | --- |
| `sendDaily8amPush` | 매시 정각, `asia-northeast3` | `pushEnabled` 사용자를 읽고 IANA 시간대의 현지 시가 선호 시각과 일치할 때 FCM을 보낸다. 기본 시간대는 `Asia/Seoul`이며 토큰은 500개씩 전송한다. 전체 작업 오류는 로그로 남긴다. |
| `scheduleFlashcardPregeneration` | 매시 정각, `asia-northeast3` | 사용자 현지 0시부터 6시 사이의 최근 활동 사용자만 골라 Cloud Tasks에 사용자별 덱 생성 작업을 넣는다. 일부 등록 실패는 예외로 만들어 Scheduler 재시도를 요청한다. |
| `pregenerateUserFlashcards` | 태스크 큐, `asia-northeast3` | GitHub 커밋과 OpenAI 결과로 날짜별 사용자 덱을 저장한다. 최대 동시 디스패치는 5, 최대 시도는 3회다. |
| `refreshTrendingRepos` | 매일 09:00 KST, `asia-northeast3` | GitHub Trending 캐시와 랜딩 데모 카드를 갱신한다. 실행 제한은 540초, 메모리는 512MiB다. |
| `cleanupDeletedUsers` | 매일 12:00 KST, `asia-northeast3` | `deletedUsers`에서 KST 기준 당일 기록만 남기고 이전 기록을 배치 삭제한다. |

`refreshTrendingRepos`는 GitHub Trending HTML에서 최대 10개를 파싱한다. 결과가 5개 미만이면 HTML 구조 변경 가능성으로 보고 기존 `meta/trendingRepos` 캐시를 보존한다. 목록을 먼저 저장한 뒤 데모 카드 사전 생성 또는 오래된 카드 정리가 실패해도 그 목록 캐시는 되돌리지 않는다.

시간대별 작업은 Scheduler 시간대만으로 사용자 현지 시간을 표현하지 않는다. 푸시와 사전 생성은 매시 실행한 후 `Intl.DateTimeFormat`으로 사용자 IANA 시간대의 시각과 날짜를 계산한다. 사전 생성은 유효하지 않은 시간대, 언어 또는 저장소 설정이 없는 사용자를 후보에서 제외한다. 이 방식은 모든 시간대를 하루 24회 훑는 대신, 잘못된 클라이언트 시간대 값으로 작업 전체가 실패하지 않게 한다.

## 사전 생성 수명과 충돌 방지

사전 생성은 스케줄러가 모델 작업을 직접 수행하지 않는 두 단계 구조다. 스케줄러는 설정 검증, 최근 활동 확인, 완료 기록 확인, 큐 등록만 담당한다. 같은 시각의 재시도에는 `uid-날짜-시` 태스크 ID를 사용해 중복 등록을 피하고, 다음 시간에는 새 ID로 아직 끝나지 않은 사용자를 다시 시도할 수 있다.

태스크는 서버 전용 `flashcardPregeneration`의 날짜 기록을 먼저 확인한 뒤 사용자 문서와 기존 덱을 조회한다. 덱 생성 뒤에도 Firestore 트랜잭션에서 다시 덱 존재를 확인하므로 자정 직후 앱이 먼저 저장한 덱을 덮어쓰지 않는다. 저장됨, 이미 존재함, 해당 날짜 커밋 없음, GitHub 토큰 무효 같은 확정 결과는 완료로 기록한다. 반면 일부 조합 실패 때문에 빈 덱이 된 경우에는 완료 기록 없이 예외를 던져 태스크 재시도와 새벽 다음 시각의 재등록 기회를 남긴다. 전체 카드 생성 흐름은 [플래시카드 생성 경로](../flashcard/generation-paths.md)와 [사전 생성](../flashcard/pregeneration.md)을 참고한다.

## 변경·운영 시 확인 사항

- **배포:** Functions는 `firebase.json`의 `functions` 코드베이스로 배포되며 predeploy에서 TypeScript `build`를 실행한다. Hosting과 Functions는 같은 Firebase 설정에 선언되지만 별도 산출물이다. `pnpm --filter app build`와 `pnpm --filter functions build`로 두 경계를 각각 확인한다.
- **리전과 큐:** 사전 생성 큐 이름은 `locations/${REGION}/functions/pregenerateUserFlashcards`이고 `REGION`은 `asia-northeast3`다. 태스크 함수만 다른 리전으로 옮기면 큐 연결이 끊어진다.
- **용량:** 전역 `maxInstances: 10`과 태스크 `maxConcurrentDispatches: 5`는 별개다. 후자는 사용자 태스크 내부의 병렬 GitHub·OpenAI 호출과 함께 평가해야 하며, 값을 높일 때 OpenAI 속도 제한과 Firestore 부하도 검토해야 한다.
- **검증:** 이 저장소에는 앱 또는 Functions의 전용 테스트 파일이 없다. Emulator 또는 배포 환경에서 Hosting rewrite, 비로그인 공개 캐시 읽기, ID 토큰이 필요한 GitHub 호출, 공개 AI 한도, 사전 생성 재시도와 덱 충돌 방지 경로를 점검한다.
