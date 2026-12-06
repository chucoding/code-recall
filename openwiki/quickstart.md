---
type: quickstart-guide
title: CodeRecall 빠른 탐색과 안전한 변경 시작점
description: 프런트엔드, Cloud Functions, Firestore의 책임 경계와 변경 목적별 문서 진입점을 안내한다. 로컬 실행부터 빌드·lint·수동 확인·배포까지의 최소 안전 순서를 제공한다.
tags: [quickstart, development, firebase, architecture]
verified:
  - by: openwiki/0.7.0
    at: 2026-12-06T22:07:19.319Z
sources:
  - id: openwiki-source-57b81e54d1113287ebfdf6f8
    resource: repo://.github/CONTRIBUTING.md
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-bb10b670204c16db33dbab0b
    resource: repo://app/package.json
  - id: openwiki-source-e2d36065640e6201821ff884
    resource: repo://firebase.json
  - id: openwiki-source-354704af6b257d0a5d6ce676
    resource: repo://functions/package.json
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-40275cb92c3610938f16ade3
    resource: repo://pnpm-workspace.yaml
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-82f574a2d5a654bb69161540
    resource: repo://scripts/setup-proxy.js
generated: { by: "openwiki/0.7.0", at: "2026-12-06T22:07:19.319Z" }
---

# CodeRecall 빠른 탐색과 안전한 변경 시작점

CodeRecall은 Vite 기반 브라우저 앱 `app`과 Firebase Cloud Functions `functions`를 별도 패키지로 둔다. 브라우저가 직접 다루는 Firestore 경로는 `firestore.rules`가 경계이고, GitHub 접근·AI 호출·스케줄 작업처럼 신뢰할 수 없는 클라이언트에 둘 수 없는 책임은 Functions가 맡는다. 변경 전에 먼저 어느 경계를 건드리는지 정하고, 아래 상세 문서와 현재 코드를 함께 읽는다. 위키와 코드가 다르면 현재 동작의 정본은 코드다.

## 가장 짧은 로컬 시작 경로

Node.js 22 이상, pnpm, Firebase CLI가 필요하다. 새 clone 또는 worktree에서는 프로젝트를 별도로 선택한다. `firebase init`은 이미 있는 `firebase.json`, `firestore.rules`, `functions/` 설정을 바꾸거나 덮어쓸 수 있으므로 실행하지 않는다.

```bash
cp app/.env.example app/.env
firebase login
firebase use --add
pnpm install
pnpm proxy
pnpm serve
```

다른 터미널에서 Vite를 시작한다.

```bash
pnpm dev
```

`pnpm proxy`는 `app/.env`의 `VITE_PROJECT_ID`로 Functions 프로젝트·리전·로컬 및 프로덕션 URL 키를 보완한다. 존재하지만 빈 값은 채우고, 비어 있지 않은 기존 값은 덮어쓰지 않는다. 이 스크립트는 결과 `app/.env` 내용을 터미널에 출력하므로, 출력 전체를 PR·이슈·채팅·스크린샷에 공유하지 않는다.

`pnpm serve`는 Functions를 빌드한 뒤 **Functions Emulator만** 시작한다. `pnpm dev`는 별도 Vite 개발 서버다. 따라서 Firestore와 Authentication Emulator는 실행되지 않으며, 로컬 앱의 Auth·Firestore 동작은 `app/.env`가 가리키는 Firebase 프로젝트에 닿는다. 쓰기 확인은 공유·운영 프로젝트가 아닌 테스트 프로젝트에서 한다. 환경 변수 이름과 프록시 URL 계약, Emulator 범위는 [로컬 개발·에뮬레이터·배포 절차](operations/local-development-and-deployment.md)를 따른다.

## 작업 유형별 라우팅 맵

| 변경 목적 | 먼저 읽을 페이지 | 함께 확인할 경계 |
| --- | --- | --- |
| 화면, 앱 진입점, 라우트, `/api` 호출 주소 | [시스템 경계와 런타임 개요](architecture/system-overview.md) | Vite 다중 진입점, Hosting `/app` rewrite, PWA fallback, 개발 프록시와 배포 URL |
| 로컬 환경, Emulator, 빌드 또는 Firebase 배포 | [로컬 개발·에뮬레이터·배포 절차](operations/local-development-and-deployment.md) | `pnpm proxy` → build → Functions·규칙 → Hosting 순서와 `app/dist` 산출물 |
| Firestore 문서·필드·보안 규칙 또는 Admin SDK 쓰기 | [Firestore 데이터 소유권과 보안 경계](architecture/firestore-data-boundary.md) | 클라이언트 소유 경로, 공개 캐시, 서버 전용 상태, 규칙과 서버 입력 검증 |
| AI HTTP 함수, 인증, 입력·호출량 제한 | [공개 AI 호출의 인증·할당량·입력 경계](architecture/ai-call-guard.md) | 공개 URL과 권한 부여의 차이, 서버 측 사용량·입력 검사 |
| 오늘 덱, 생성·번역·질문 재생성 또는 랜딩 데모 | [플래시카드 생성·번역·질문 재생성 경로](flashcard/generation-paths.md) | 즉석 생성·사전 생성·데모 캐시의 분기와 날짜·언어별 덱 |
| 카드 수, 카드 필드 또는 Firestore 문서 크기 | [플래시카드 덱 문서 크기 예산](flashcard/deck-size-budget.md) | `app`과 `functions`에 함께 있는 크기 계산·축소 규칙 |
| 자정 이후 덱 준비, Scheduler, Cloud Tasks, 재시도 | [사용자 일별 덱 사전 생성](flashcard/pregeneration.md) | 사용자 시간대, 완료 기록, 태스크 재시도와 앱 즉시 생성의 경합 |
| GitHub 로그인, 저장소·브랜치 선택, 커밋·파일 조회 | [GitHub 인증·저장소 접근과 프록시](integrations/github-access.md) | Firebase ID 토큰, 서버의 사용자 토큰 조회, 저장소 허용 목록과 공개 데모 |
| 구독 등급, Checkout, 웹훅 또는 권한 제한 | [구독 등급과 Stripe 결제 배선 상태](integrations/subscription-billing.md) | 서버 전용 구독 필드와 현재 배포 export에 포함되지 않은 Stripe Functions |
| 브라우저 알림 권한, FCM 토큰, 발송 시간대 | [타임존별 푸시 알림 운영](operations/push-notifications.md) | 사용자 설정, 매시 시간대 판정, 배치 발송과 실패 처리 |

여러 행에 걸치는 변경은 관련 문서를 모두 읽는다. 예를 들어 카드 결과에 필드를 추가하면 생성 경로, 덱 크기 예산, Firestore 규칙을 같이 검토한다. 새 앱 경로를 만들면 Vite 입력, Hosting rewrite, PWA fallback도 함께 확인한다.

## 시스템을 읽고 바꾸는 순서

1. [시스템 경계와 런타임 개요](architecture/system-overview.md)에서 브라우저, Hosting, Auth·Firestore, HTTP Functions, Scheduler·Cloud Tasks, 외부 서비스의 책임을 구분한다.
2. 데이터나 외부 호출을 바꾸면 해당 경계 문서에서 소유자, 인증, 저장 위치, 실패 의미를 확인한다.
3. 같은 계약을 `app`과 `functions`가 각각 구현하면 한 패키지만 바꾸지 않는다. 카드 생성과 덱 크기 정책이 대표적이다.
4. HTTP Function의 공개 URL은 도달 가능한 주소일 뿐 권한 부여가 아니다. 개인 데이터, 외부 자격 증명, AI 호출량은 Functions에서 검증·제한해야 한다.

## 검증과 배포의 최소 순서

이 저장소에는 아직 자동화된 테스트 스위트가 없다. 다음 명령은 자동 테스트가 아니라 전체 타입 검사·산출물 생성과 Functions ESLint 검사다.

```bash
pnpm build
pnpm --filter functions lint
```

빌드와 lint는 필요하지만 충분하지 않다. 변경 범위에 따라 다음을 수동 확인하고 결과를 PR에 남긴다.

- **화면·라우트:** `pnpm dev`에서 변경 화면을 확인한다. 배포 후에는 `/`, `/app`, `/app/` 하위 경로 새로고침, `/terms`, `/privacy`를 확인한다.
- **Functions:** Emulator에서 대표 요청과 인증 실패 또는 입력 오류 경로를 확인한다.
- **Firestore 규칙:** 테스트 프로젝트에서 소유자 허용과 비소유자 거부를 확인한다. Admin SDK에는 규칙이 적용되지 않으므로 Functions의 인증·입력 검증은 별도 확인 대상이다.
- **Functions URL:** 브라우저 네트워크 도구에서 실제 호출 대상이 의도한 URL인지 확인한다.

Hosting은 `app/dist`를 배포하며 Hosting predeploy는 Vite 빌드를 실행하지 않는다. Functions predeploy는 Functions build를 실행한다. 그러므로 서버 코드와 규칙을 함께 바꿀 때는 서버 계약을 먼저 배포하고, 현재 환경 변수로 새 `app/dist`를 만든 뒤 Hosting을 배포한다.

```bash
firebase use
pnpm proxy
pnpm build
pnpm --filter functions lint
firebase deploy --only functions,firestore:rules
firebase deploy --only hosting
```

`pnpm push`는 `firebase deploy`의 별칭일 뿐 Hosting 빌드를 대신하지 않는다. Functions URL·프로젝트·리전을 바꿨다면 `pnpm proxy` 결과를 검토하고 Vite를 재시작하며, 배포할 경우 새 `pnpm build` 산출물을 Hosting에 올린다.

## 변경을 제출하기 전

- 관련 이슈를 먼저 검색하고, 큰 변경은 구현 전에 방향을 맞춘다. 브랜치·커밋·PR 형식은 [기여 가이드](../.github/CONTRIBUTING.md)를 따른다.
- 한 PR에는 한 가지 목적만 담고, 리팩터링과 기능 추가는 나눈다.
- 코드나 규칙의 사실이 바뀌면 관련 위키도 최신 근거로 갱신한다. 설계 결정을 새로 내리거나 바꾸는 경우에는 위키 대신 [ADR](../docs/adr/README.md)을 추가한다.
- `app/.env`, `functions/.env`, `.firebaserc`와 그 출력에는 민감한 값이 포함될 수 있다. 이를 커밋하거나 공개 문서·PR 산출물에 기록하지 않는다.
