---
type: 변경 안내
title: CodeRecall 변경 길잡이
description: CodeRecall의 브라우저·Firebase 런타임 경계와 로컬 실행 진입점을 짧게 안내한다. 변경 유형에 따라 함께 읽어야 할 데이터, 생성, 권한·구독, 운영 문서를 연결한다.
tags: [quickstart, development, deployment, architecture]
verified:
  - by: openwiki/0.7.0
    at: 2026-12-14T05:21:44.239Z
sources:
  - id: openwiki-source-57b81e54d1113287ebfdf6f8
    resource: repo://.github/CONTRIBUTING.md
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-bb10b670204c16db33dbab0b
    resource: repo://app/package.json
  - id: openwiki-source-35048cc66e85e8100d134d6b
    resource: repo://docs/adr/0001-wiki-location.md
  - id: openwiki-source-e2d36065640e6201821ff884
    resource: repo://firebase.json
  - id: openwiki-source-60b51f83565a4de6497fc329
    resource: repo://firestore.rules
  - id: openwiki-source-354704af6b257d0a5d6ce676
    resource: repo://functions/package.json
  - id: openwiki-source-94f067e411507438068e4aeb
    resource: repo://functions/src/index.ts
  - id: openwiki-source-d21d1984cc0c0d8b5a326634
    resource: repo://functions/src/stripe.ts
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-82f574a2d5a654bb69161540
    resource: repo://scripts/setup-proxy.js
generated: { by: "openwiki/0.7.0", at: "2026-12-14T05:21:44.239Z" }
---

# CodeRecall 변경 길잡이

CodeRecall은 Vite로 빌드하는 브라우저 패키지 `app`과 Firebase Cloud Functions 패키지 `functions`를 별도로 둔다. 브라우저는 Firebase Auth와 Firestore 규칙 범위에서 동작하고, 외부 API, AI 호출 한도, 정기 작업, 서버 소유 상태는 Functions가 처리한다. 변경을 시작할 때는 먼저 이 페이지에서 **바뀌는 경계**를 고른 뒤, 연결한 상세 문서와 실제 코드를 함께 확인한다.

## 가장 짧은 로컬 시작 경로

Node.js 22 이상, pnpm, Firebase CLI가 필요하다. `app/.env`를 준비하고 작업 사본에 쓸 Firebase 프로젝트를 선택한 다음 의존성과 Functions 호출 주소를 준비한다. `app/.env`, `functions/.env`, `.firebaserc`는 커밋하지 않는다. 새 clone 또는 worktree에서는 `firebase use --add`를 다시 실행하며, 이미 있는 배포 설정과 규칙을 보존하기 위해 `firebase init`은 실행하지 않는다.

```bash
cp app/.env.example app/.env
firebase login
firebase use --add
pnpm install
pnpm proxy
pnpm serve
```

다른 터미널에서 프런트엔드를 시작한다.

```bash
pnpm dev
```

`pnpm proxy`는 `app/.env`의 `VITE_PROJECT_ID`를 바탕으로 `VITE_FIREBASE_PROJECT_ID`, `VITE_FIREBASE_REGION`, `VITE_FUNCTIONS_URL_LOCAL`, `VITE_FUNCTIONS_URL_PROD`를 보완한다. 값이 이미 비어 있지 않으면 덮어쓰지 않으므로 프로젝트나 리전을 바꿀 때는 기존 주소가 맞는지 직접 확인한다. 이 값은 Vite 프로덕션 번들에 포함된다. 주소 계약을 바꿨다면 개발 서버를 재시작하고 배포 전에는 `pnpm build`로 새 번들을 만든다.

루트 `pnpm serve`는 Functions를 빌드한 뒤 Functions Emulator만 시작한다. `pnpm dev`는 Vite 개발 서버를 별도로 시작하며, 개발 모드의 `/api` 요청은 Emulator로 프록시된다. Firestore와 Authentication Emulator는 시작하지 않으므로 로컬 앱의 Firestore 읽기·쓰기는 선택한 Firebase 프로젝트에 영향을 줄 수 있다. 변수의 용도, 프록시의 URL 변환과 Emulator 범위는 [로컬 개발과 Firebase 배포](operations/local-development-and-deployment.md)를 따른다. 값·키·운영 식별자를 문서, 로그, 스크린샷에 남기지 않는다.

## 작업 유형별 읽기 경로

| 변경하려는 작업 | 먼저 읽을 페이지 | 함께 확인할 경계 |
| --- | --- | --- |
| 화면, 앱 경로, 랜딩, `/api` 호출 주소 | [시스템 개요와 런타임 경계](architecture/system-overview.md) | Vite 다중 진입점, `/app` Hosting rewrite, PWA fallback, 개발 프록시와 배포 URL |
| 로컬 실행, 환경 변수, Emulator, Firebase 배포 | [로컬 개발과 Firebase 배포](operations/local-development-and-deployment.md) | `pnpm proxy` → build, Functions·규칙, `app/dist` Hosting 산출물 |
| Firestore 문서·필드·규칙 또는 Admin SDK 쓰기 | [Firestore 소유권과 보안 경계](architecture/firestore-data-boundary.md) | 사용자 소유 데이터, 공개 캐시, 서버 전용 상태, 규칙과 서버 검증 |
| AI HTTP 함수, 인증, 입력·호출 한도 | [AI 호출 비용·입력 보호 경계](architecture/ai-call-guard.md) | 공개 URL과 권한 부여의 차이, 서버 트랜잭션 카운터, 실패 응답 |
| 오늘의 카드, 프롬프트·응답, 번역·질문 재생성, 랜딩 데모 | [플래시카드 생성·번역·재생성 경로](flashcard/generation-paths.md) | 캐시, 언어별 덱, 즉시 생성, 사전 생성, fallback |
| 카드 수, diff, 저장 필드 또는 Firestore 문서 크기 | [덱 크기 예산과 Firestore 문서 한계](flashcard/deck-size-budget.md) | `app`과 `functions`에 복제된 크기 계산·축소 규칙, 두 언어 덱의 합산 |
| 자정 이후 카드 준비, Scheduler, Cloud Tasks, 중복·재시도 | [시간대별 플래시카드 사전 생성](flashcard/pregeneration.md) | 사용자 시간대, 완료 기록, 태스크 재시도와 앱 생성의 경합 |
| GitHub 로그인, 선택 저장소·브랜치, 커밋·파일 조회 | [GitHub 인증과 저장소 접근](integrations/github-access.md) | Firebase ID 토큰, 서버의 사용자 토큰 조회, 저장소 허용 목록과 공개 데모 |
| 브라우저 알림 권한, FCM 토큰, 알림 시각·시간대, 정기 발송 | [시간대별 푸시 알림 운영](operations/push-notifications.md) | 사용자 설정, 매시 시간대 판정, 전송 실패 기록, `/app` 클릭 진입 |
| Free/Pro 등급, 저장소·덱 범위, 재생성·AI 한도, 결제 출시 | [구독 등급과 결제 배포 경계](subscription/entitlements-and-billing-boundary.md) | `users/{uid}`의 서버 소유 entitlement, 클라이언트 표시와 서버 강제, 현재 미배포 Stripe 후보 코드 |

여러 행에 걸치는 변경은 해당 문서를 모두 읽는다. 예를 들어 카드 필드를 추가하면 생성 경로, 덱 예산, Firestore 규칙을 함께 검토한다. 구독 기능을 추가하면 UI 분기만으로 끝내지 말고 서버가 entitlement를 다시 읽어 강제하는지, 클라이언트가 서버 소유 필드를 쓰지 못하는지를 확인한다.

## 읽기와 변경의 기본 원칙

1. [시스템 개요와 런타임 경계](architecture/system-overview.md)에서 브라우저, Hosting, Firestore, HTTP Functions, Scheduler/Cloud Tasks, 외부 서비스의 책임을 먼저 나눈다.
2. 데이터 또는 외부 호출을 건드리면 해당 경계 문서에서 소유자, 인증, 저장 위치, 실패 의미를 확인한다. HTTP 함수의 공개 URL은 접근 가능한 주소일 뿐 권한 부여가 아니다.
3. 같은 계약을 `app`과 `functions`가 각각 구현하는 경우, 특히 카드 생성·덱 예산·등급별 날짜 범위는 한 패키지만 바꾸지 않는다.
4. `subscriptionTier` 같은 entitlement는 사용자가 읽을 수 있어도 클라이언트가 변경할 수 없는 서버 소유 상태다. 현재 `stripe.ts`의 후보 함수는 `functions/src/index.ts`에서 export되지 않아 배포된 결제 엔드포인트가 아니다.

## 빌드·검증·배포

루트 `pnpm build`는 워크스페이스의 `app`과 `functions` build를 실행한다. PR 전에는 최소한 전체 빌드와 Functions lint를 실행한다. 전용 자동화 테스트 스위트가 없으므로 화면 변경은 `pnpm dev`에서 직접 확인하고, 바꾼 인증·규칙·캐시·스케줄 경계의 정상 및 실패 경로를 수동 확인 결과와 함께 PR에 남긴다.

```bash
pnpm build
pnpm --filter functions lint
```

Functions 배포는 predeploy로 Functions build를 실행하지만, Hosting은 `app/dist`를 그대로 배포하며 Vite build를 자동 실행하지 않는다. 따라서 Hosting 전에 현재 확인한 `app/.env`로 `pnpm build`가 새 산출물을 만들었는지 확인한다. Functions와 Firestore 규칙을 함께 바꿨다면 서버 계약을 먼저 배포하고, 검증한 번들을 Hosting에 배포한다.

```bash
firebase use
pnpm proxy
pnpm build
pnpm --filter functions lint
firebase deploy --only functions,firestore:rules
firebase deploy --only hosting
```

`pnpm push`는 `firebase deploy`의 별칭일 뿐 Hosting 빌드를 대신하지 않는다. 배포 뒤에는 `/`, `/app`, `/app/` 하위 새로고침, `/terms`, `/privacy`, 그리고 바꾼 API 또는 설정 흐름을 확인한다.

## 제출 전 문서·협업 규칙

- 관련 이슈를 먼저 검색하고, 큰 변경은 구현 전에 방향을 맞춘다. 한 PR에는 한 가지 목적만 담고 리팩터링과 기능 추가는 나눈다. 브랜치·커밋·PR 형식은 [기여 가이드](../.github/CONTRIBUTING.md)를 따른다.
- 코드나 규칙의 사실이 바뀌면 관련 위키를 같은 PR에서 갱신한다. OpenWiki의 범위와 우선순위는 [위키 작성 지침](INSTRUCTIONS.md)이 정한다.
- 설계 결정을 새로 내리거나 바꿀 때는 위키에 결정 이유를 복제하지 말고 `docs/adr/`에 ADR을 기록한다. 위키 생성과 ADR 원본을 분리한 이유는 [ADR 0002](../docs/adr/0002-adopt-openwiki.md)에, 공개 저장소에 위키를 두기로 한 배경은 [ADR 0001](../docs/adr/0001-wiki-location.md)에 있다.
- 비밀 값, API 키, 사용자 개인정보, 운영 계정 정보, 비용·매출 수치는 공개 문서나 PR 산출물에 기록하지 않는다.
