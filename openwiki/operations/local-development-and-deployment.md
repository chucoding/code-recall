---
type: operations-workflow
title: 로컬 개발·에뮬레이터·배포 절차
description: Vite 앱과 Firebase Cloud Functions의 환경 설정, Functions Emulator 프록시, 빌드·수동 검증 및 Firebase 배포 순서를 설명한다. Hosting이 기존 app/dist를 그대로 올리는 특성을 고려해 번들 시점 Functions URL과 배포 순서를 관리한다.
tags: [firebase, deployment, local-development, vite, operations]
verified:
  - by: openwiki/0.7.0
    at: 2026-12-06T22:07:19.319Z
sources:
  - id: openwiki-source-57b81e54d1113287ebfdf6f8
    resource: repo://.github/CONTRIBUTING.md
  - id: openwiki-source-ea70eb6c045047448e446296
    resource: repo://.gitignore
  - id: openwiki-source-728b7409249f85eb89f094f6
    resource: repo://.worktreeinclude
  - id: openwiki-source-2e864397dd35ae1d8930724e
    resource: repo://app/.env.example
  - id: openwiki-source-bb10b670204c16db33dbab0b
    resource: repo://app/package.json
  - id: openwiki-source-6a1f26bbf1befe09d5589480
    resource: repo://app/src/features/ai-generation/api/openaiApi.ts
  - id: openwiki-source-585e926792f66437f97353b7
    resource: repo://app/src/shared/api/apiClient.ts
  - id: openwiki-source-305c79a54c0c85759c0fa7af
    resource: repo://app/src/shared/config/firebase.ts
  - id: openwiki-source-1cc9cef288222413560b8ebf
    resource: repo://app/vite.config.ts
  - id: openwiki-source-e2d36065640e6201821ff884
    resource: repo://firebase.json
  - id: openwiki-source-354704af6b257d0a5d6ce676
    resource: repo://functions/package.json
  - id: openwiki-source-bcaca72a0469dfd8f568b3ca
    resource: repo://functions/src/flashcard-pregeneration.ts
  - id: openwiki-source-94f067e411507438068e4aeb
    resource: repo://functions/src/index.ts
  - id: openwiki-source-89ba699eeec5f26ffb1f3f63
    resource: repo://functions/src/schedule.ts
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

# 로컬 개발·에뮬레이터·배포 절차

이 저장소는 Vite 브라우저 앱 `app`과 Firebase Cloud Functions `functions`를 별도 패키지로 둔 pnpm 워크스페이스다. 로컬 브라우저의 Functions 요청은 Vite의 `/api` 프록시를 거쳐 Functions Emulator로 가지만, 배포한 브라우저 번들은 Functions 공개 URL을 직접 호출한다. 따라서 로컬 개발과 배포에서 가장 중요한 계약은 **어느 Firebase 프로젝트를 선택했는지**와 **그 프로젝트의 Functions URL을 포함해 새 `app/dist`를 빌드했는지**다.

```mermaid
sequenceDiagram
  participant Dev as 개발자
  participant Env as app/.env
  participant Setup as pnpm proxy
  participant Emulator as Functions Emulator
  participant Vite as Vite dev server
  participant Browser as 브라우저
  participant Server as Functions와 Firestore rules
  participant Hosting as Firebase Hosting

  Dev->>Env: Firebase 웹 설정 준비
  Dev->>Setup: 프로젝트 ID에서 URL 키 생성
  Setup->>Env: Functions URL 키 보완
  Dev->>Emulator: pnpm serve
  Dev->>Vite: pnpm dev
  Browser->>Vite: /api 요청
  Vite->>Emulator: 접두사 없이 전달
  Dev->>Dev: pnpm build 및 lint
  Dev->>Server: functions와 rules 배포
  Dev->>Hosting: 새 app/dist 배포
```

*환경 변수 생성부터 Functions Emulator 프록시, 서버 측 단위, Hosting 산출물 배포까지의 운영 순서다.*

## 시작 전: 설치, 워크트리별 프로젝트 연결, 환경 파일

Node.js 22 이상, pnpm, Firebase CLI가 필요하다. 의존성은 루트에서 설치한다.

```bash
pnpm install
```

`app/.env`, `functions/.env`, `.firebaserc`는 Git에서 제외된다. 특히 `.firebaserc`는 현재 작업 사본의 Firebase 프로젝트 선택을 저장하므로, 새 clone과 각 worktree에서 다음을 실행해 별도로 연결하고 배포 직전에 활성 프로젝트를 다시 확인한다.

```bash
firebase login
firebase use --add
firebase use
```

`firebase init`은 실행하지 않는다. 저장소에는 이미 `firebase.json`, `firestore.rules`, `functions` 코드베이스가 있으므로 초기화 마법사가 기존 설정을 변경하거나 덮어쓸 위험이 있다. 프로젝트 연결에는 `firebase use --add`를 사용한다. Orca worktree에서는 `.worktreeinclude`에 따라 `app/.env`와 `functions/.env`가 기본 체크아웃에서 복사될 수 있지만, `.firebaserc`는 복사되지 않으므로 위 연결 절차는 worktree마다 필요하다.

`app/.env.example`을 `app/.env`로 복사한 뒤, 다음처럼 **이름과 용도만** 기준으로 값을 준비한다. 값을 문서, 로그, 스크린샷 또는 커밋에 넣지 않는다.

```bash
cp app/.env.example app/.env
```

| 파일 | 환경 변수 | 용도 |
| --- | --- | --- |
| `app/.env` | `VITE_API_KEY`, `VITE_AUTH_DOMAIN`, `VITE_PROJECT_ID`, `VITE_STORAGE_BUCKET`, `VITE_MESSAGING_SENDER_ID`, `VITE_APP_ID`, `VITE_MEASUREMENT_ID` | Firebase 웹 SDK의 앱·Auth·Firestore 초기화 설정 |
| `app/.env` | `VITE_VAPID_KEY` | 웹 푸시를 사용할 때의 VAPID 공개 키 |
| `app/.env` | `VITE_CLARITY_PROJECT_ID` | 선택적 Microsoft Clarity 설정 |
| `app/.env` | `VITE_FIREBASE_PROJECT_ID`, `VITE_FIREBASE_REGION`, `VITE_FUNCTIONS_URL_LOCAL`, `VITE_FUNCTIONS_URL_PROD` | `pnpm proxy`가 채우는 Functions 프로젝트·리전·로컬 및 프로덕션 호출 주소 |
| `functions/.env` | `OPENAI_API_KEY` | AI Functions의 외부 API 호출 키 |

Firebase 클라이언트는 위 웹 설정으로 Auth와 Firestore 인스턴스를 생성한다. 클라이언트 코드에는 Auth 또는 Firestore Emulator에 연결하는 코드가 없으며, 루트 로컬 실행 명령도 Functions Emulator만 대상으로 한다. 그러므로 로컬 앱의 Auth·Firestore 동작은 `app/.env`가 가리키는 Firebase 프로젝트를 사용한다. 테스트 프로젝트를 선택하고, 공유·운영 프로젝트에서 쓰기 동작을 임의로 검증하지 않는다. 데이터와 규칙 경계는 [Firestore 데이터 경계](../architecture/firestore-data-boundary.md)를 참고한다.

## `pnpm proxy`: Functions URL을 만드는 단계

`pnpm proxy`는 `scripts/setup-proxy.js`를 실행해 `app/.env`의 `VITE_PROJECT_ID`를 읽고 Functions 관련 키를 만든다. `app/.env` 또는 이 프로젝트 ID가 없으면 실패한다. 존재하지만 빈 키는 채우고, 비어 있지 않은 기존 키는 덮어쓰지 않는다. 프로젝트나 리전을 변경했다면 자동 생성 키에 오래된 값이 남아 있지 않은지 반드시 검토한다.

```bash
pnpm proxy
```

Vite는 production 모드에서 `VITE_FUNCTIONS_URL_PROD`, 그 밖의 모드에서 `VITE_FUNCTIONS_URL_LOCAL`을 읽어 `/api` 프록시의 target을 정한다. 프록시는 `/api` 접두사를 제거해 Functions로 전달한다. 예를 들어 프런트엔드의 `/api/openaiChatCompletions`는 Emulator의 `/openaiChatCompletions`에 도달한다.

브라우저 API 모듈은 development에서 `/api`를 기본 URL로 쓰고, production에서는 `VITE_FUNCTIONS_URL_PROD`에 함수 경로를 붙인다. 즉 이 URL은 서버에서 런타임에 발견되는 값이 아니라 Vite 빌드 중 브라우저 번들에 인라인되는 계약이다. 프로젝트·리전·Functions URL을 바꾼 경우에는 다음 순서를 따른다.

1. `app/.env`의 `VITE_PROJECT_ID`와 Functions 관련 키가 의도한 프로젝트를 가리키는지 확인한다.
2. `pnpm proxy`로 누락되거나 빈 키를 보완한다.
3. 개발 중이면 Vite를 재시작하고, 배포할 변경이면 `pnpm build`로 새 번들을 만든다.
4. Functions만 배포해서 이미 Hosting에 올라간 번들의 호출 URL을 바꿀 수 없음을 전제로 Hosting도 갱신할지 결정한다.

AI·GitHub 프록시·구독 API도 이 기본 URL 계약을 공유한다. API별 인증과 통합 경계는 [GitHub 접근](../integrations/github-access.md), [구독·결제](../integrations/subscription-billing.md), 시스템 구성은 [시스템 개요](../architecture/system-overview.md)를 참고한다.

## 로컬 실행: Functions Emulator와 Vite를 분리한다

먼저 Functions를 빌드하고 Functions Emulator를 시작한다.

```bash
pnpm serve
```

다른 터미널에서 Vite를 실행한다.

```bash
pnpm dev
```

루트 `pnpm serve`는 `functions`를 빌드한 뒤 `firebase emulators:start --only functions`를 실행하며, `pnpm dev`는 `app`의 Vite 개발 서버를 실행한다. `--only functions`는 Firestore, Auth, Hosting Emulator를 시작하지 않는다. `/api` 요청까지 확인하려면 Functions Emulator가 준비된 뒤 Vite를 실행하는 편이 안전하다.

Functions 진입점은 Firebase Admin 앱을 초기화하고 HTTP, 스케줄, 태스크 트리거 모듈을 export하며, 전역 최대 인스턴스는 10으로 제한한다. 따라서 Functions를 배포하면 HTTP 엔드포인트만이 아니라 이 export 집합도 함께 갱신된다. 푸시 스케줄의 검증 범위는 [푸시 알림 운영](push-notifications.md)을 참고한다.

AI HTTP 호출을 확인할 때는 `functions/.env`의 `OPENAI_API_KEY`가 필요할 수 있다. 키가 없으면 AI 함수는 오류를 반환한다. 비용과 사용량 제한이 적용될 수 있으므로 대표 요청과 실패 경로를 필요한 횟수만 실행하고, 비밀 값은 출력하지 않는다.

## 빌드·lint·수동 검증

이 저장소에는 자동화된 테스트 스위트가 없다. 따라서 다음 명령은 자동 테스트가 아니라 타입 검사와 산출물 생성, Functions ESLint 검사다.

```bash
pnpm build
pnpm --filter functions lint
```

루트 `pnpm build`는 두 워크스페이스의 build 스크립트를 실행한다. `app`은 `tsc && vite build`로 `app/dist`를 만들고, `functions`는 TypeScript를 컴파일해 `functions/lib`을 만든다. 빌드·lint 통과 후에는 변경 범위에 맞는 수동 화면 확인을 수행한다.

- Functions 변경: Emulator에서 대표 HTTP 요청과 인증 실패 또는 입력 오류 경로를 확인한다.
- Firestore 규칙 변경: 테스트 프로젝트에서 소유자 허용과 비소유자 거부 등 바뀐 규칙 경계를 확인한다. Admin SDK에는 Firestore 보안 규칙이 적용되지 않으므로 Functions의 인증·입력 검증은 별도로 확인한다.
- 화면 또는 라우트 변경: Vite에서 변경 화면을 확인하고, 배포 후에는 `/`, `/app`, `/app/` 하위 경로 새로고침, `/terms`, `/privacy`를 확인한다.
- Functions URL 변경: 브라우저 네트워크 도구로 실제 호출 대상이 기대한 Functions URL인지 확인한다.

기여 전 검증과 수동 화면 확인 기준은 [CONTRIBUTING.md](../../.github/CONTRIBUTING.md)에도 있다.

## Hosting 산출물과 배포 순서

`firebase.json`은 Functions 배포 전에 Functions TypeScript 빌드를 실행하고 `firestore.rules`를 배포 대상으로 지정한다. 반면 Hosting의 public 디렉터리는 `app/dist`이며 Hosting predeploy 명령은 없다. 즉 `firebase deploy --only hosting`과 루트 `pnpm push`는 Vite를 실행하지 않고 현재 존재하는 `app/dist`를 올린다.

> **Hosting 배포 전에 현재 환경 변수로 `pnpm build`를 성공시켜 새 `app/dist`를 만들어야 한다.**

이를 생략하면 이전 산출물이 남아 있을 때 이전 코드나 이전 Functions URL이 포함된 정적 파일을 배포할 수 있다. `app/dist`와 `functions/lib`은 Git에서 제외되는 생성물이므로 새 clone에서는 특히 빌드가 필수다.

Hosting은 `/app` 및 `/app/**`를 `app.html`로 rewrite하고, `/terms`와 `/privacy`를 각각의 정적 문서로 보낸다. Vite는 랜딩, 앱, 약관, 개인정보 HTML을 다중 입력으로 빌드한다. 라우트나 HTML 엔트리를 바꾼 배포에서는 위 수동 확인 경로가 새 산출물에서 의도대로 동작하는지 검증한다.

서버 코드와 규칙을 함께 바꿨다면 먼저 Functions와 규칙을 배포해 서버 측 계약을 맞추고, 검증한 브라우저 번들을 Hosting에 배포한다.

```bash
# 1. 현재 worktree의 대상 프로젝트 확인
firebase use

# 2. Functions URL 키 확인 후 새 산출물과 Functions 정적 검사 생성
pnpm proxy
pnpm build
pnpm --filter functions lint

# 3. 서버 코드와 Firestore 규칙 배포
firebase deploy --only functions,firestore:rules

# 4. 방금 빌드한 app/dist를 Hosting에 배포
firebase deploy --only hosting
```

전체 배포는 다음 명령으로도 실행할 수 있지만, 이 명령은 Firebase CLI의 별칭일 뿐 Hosting 빌드를 대신하지 않는다.

```bash
pnpm push
```

UI만 바뀐 경우에도 `pnpm build`가 선행되어야 한다. Functions만 바뀌었더라도 응답 계약 또는 Functions URL을 소비하는 클라이언트가 바뀌었다면, 새 번들을 빌드하고 Hosting을 포함해 배포한다. 처음 실행하는 경우의 전체 설정은 [빠른 시작](../quickstart.md)을 참고한다.
