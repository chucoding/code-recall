---
type: integration-boundary
title: GitHub 인증·저장소 접근과 프록시
description: GitHub OAuth 권한과 사용자 토큰의 저장·사용 경계, 인증된 Cloud Functions 프록시의 저장소·브랜치 해석을 설명한다. 공개 랜딩 데모와 raw 파일 조회가 로그인 사용자 경로와 어떻게 다른지도 다룬다.
tags: [github, oauth, firebase, security, repository]
verified:
  - by: openwiki/0.7.0
    at: 2026-12-06T22:07:19.319Z
sources:
  - id: openwiki-source-b6c6ae2bb90c52a9539e872d
    resource: repo://app/src/features/flashcard/FlashCardPlayer.tsx
  - id: openwiki-source-f74fb9e99a836f2ffbeec264
    resource: repo://app/src/features/flashcard/lib/demoFlashcards.ts
  - id: openwiki-source-96ca5e6a78f9e2f0d73cd9ad
    resource: repo://app/src/features/flashcard/lib/github-url.ts
  - id: openwiki-source-38581190ff5761f7869b5cfa
    resource: repo://app/src/features/flashcard/model/useTodayFlashcards.ts
  - id: openwiki-source-714d9e0b4dacd4bea7740fea
    resource: repo://app/src/features/github-sync/api/githubApi.ts
  - id: openwiki-source-91ade00a402229b1bfaff498
    resource: repo://app/src/pages/Login.tsx
  - id: openwiki-source-8187b730432912a168f66b44
    resource: repo://app/src/pages/Onboarding.tsx
  - id: openwiki-source-0e97256d55897f70f1346d0b
    resource: repo://app/src/pages/Settings.tsx
  - id: openwiki-source-585e926792f66437f97353b7
    resource: repo://app/src/shared/api/apiClient.ts
  - id: openwiki-source-305c79a54c0c85759c0fa7af
    resource: repo://app/src/shared/config/firebase.ts
  - id: openwiki-source-60b51f83565a4de6497fc329
    resource: repo://firestore.rules
  - id: openwiki-source-658fd29abbfa6aaa597050c9
    resource: repo://functions/src/flashcard-generation.ts
  - id: openwiki-source-bcaca72a0469dfd8f568b3ca
    resource: repo://functions/src/flashcard-pregeneration.ts
  - id: openwiki-source-71672c63e7bcfecc58c67e0e
    resource: repo://functions/src/github.ts
generated: { by: "openwiki/0.7.0", at: "2026-12-06T22:07:19.319Z" }
---

# GitHub 인증·저장소 접근과 프록시

로그인 사용자의 GitHub 접근은 브라우저가 GitHub API에 OAuth 토큰을 직접 싣는 구조가 아니다. 브라우저는 Firebase ID 토큰으로 Functions 프록시를 호출하고, 함수는 검증한 `uid`의 `users/{uid}` 문서에서 GitHub 토큰과 저장소 설정을 읽어 GitHub API를 호출한다. 이 경계는 클라이언트가 전달한 임의 저장소를 사용자 권한으로 조회하지 못하게 하는 기준이기도 하다.

카드 생성의 캐시·AI 생성 경로는 [카드 생성 경로](../flashcard/generation-paths.md), 공개 AI 엔드포인트의 호출량 경계는 [공개 AI 함수 호출 경계](../architecture/ai-call-guard.md), 사용자 문서의 일반적인 읽기·쓰기 경계는 [Firestore 데이터 경계](../architecture/firestore-data-boundary.md)를 참고한다.

```mermaid
sequenceDiagram
  participant Browser
  participant Auth as Firebase Auth
  participant Store as Firestore
  participant Proxy as GitHub Functions
  participant GitHub
  Browser->>Auth: GitHub popup sign in
  Auth-->>Browser: Firebase user and GitHub credential
  Browser->>Store: save credential in own user document
  Browser->>Proxy: request with Firebase ID token
  Proxy->>Auth: verify ID token
  Proxy->>Store: read user document by uid
  Store-->>Proxy: token and selected repositories
  Proxy->>Proxy: resolve repository and branch
  Proxy->>GitHub: API request with user token
  GitHub-->>Proxy: repository data
  Proxy-->>Browser: JSON response
```

*로그인 사용자의 커밋 조회는 Firebase ID 토큰으로 호출자를 식별한 뒤 서버에서 사용자별 GitHub 토큰을 사용한다.*

## OAuth 토큰의 수명과 저장 경계

`githubProvider`는 `user:email`과 `repo` scope를 요청한다. `Login`은 popup 로그인 결과의 GitHub credential에서 access token을 얻어 `users/{uid}.githubToken`에 저장한다. 기존 문서에는 `githubToken`과 `updatedAt`만 갱신하므로 기존 저장소 설정은 보존하며, 문서가 없을 때만 이 필드로 새 문서를 만든다. 토큰 값이나 사용자 식별 값은 문서·로그·분석 이벤트에 기록하지 않는다.

Firestore 규칙상 `users/{uid}`는 그 사용자만 읽고 쓸 수 있다. 클라이언트 쓰기는 허용된 필드로 한정되며, `githubToken`은 문자열 길이, `repositories`는 각 원소의 `fullName`·HTTPS `url`·선택 `branch`와 최대 5개라는 형식을 검사받는다. 이는 다른 Firebase 사용자의 문서 접근을 막는 규칙이지, 본인 브라우저에서 읽을 수 있는 토큰을 비밀 관리 서비스로 격리하는 구조는 아니다. 따라서 토큰을 화면, 오류 메시지, 클라이언트 로그에 노출하지 않아야 한다.

`apiClient`는 요청 직전에 `auth.currentUser.getIdToken()`으로 Firebase ID 토큰을 얻어 `Authorization: Bearer ...` 헤더에 넣는다. GitHub 토큰은 이 HTTP 요청에 포함하지 않는다. 개발 환경의 기본 base URL은 `/api`, 프로덕션에서는 `VITE_FUNCTIONS_URL_PROD`이므로, 프록시 배포·로컬 프록시 설정은 이 URL과 함수 경로를 함께 맞춰야 한다.

## 인증된 Functions 프록시

`getCommits`, `getFilename`, `getMarkdown`의 공통 사용자 조회는 Bearer Firebase ID 토큰을 Admin SDK로 검증하고, 검증한 `uid`로 사용자 문서를 읽는다. GitHub 토큰, 사용자 문서 또는 비어 있지 않은 `repositories`가 없으면 GitHub API 호출 전에 실패한다. 이 함수들은 `cors: true`, `invoker: "public"`로 선언되어 있어도, 이는 HTTP 도달과 CORS preflight를 허용하는 배포 설정일 뿐 익명 GitHub 조회 권한을 뜻하지 않는다.

| 앱 래퍼 | Functions 경로 | 역할 |
| --- | --- | --- |
| `getRepositories` | `/getRepositories` | 사용자 토큰으로 접근 가능한 저장소 목록을 불러와 선택 UI에 제공 |
| `getCommits` | `/getCommits` | 기간, 선택 저장소 및 브랜치의 커밋 목록 조회 |
| `getFilename` | `/getFilename` | 선택 저장소 안의 커밋 SHA 상세와 변경 파일 조회 |
| `getMarkdown` | `/getMarkdown` | 선택 저장소의 파일 경로를 raw 표현으로 조회 |
| `getFileContent` | `/getFileContent` | 카드 파일 메타데이터의 raw URL을 프록시로 조회 |

`getRepositories`는 Firebase 인증과 사용자 문서의 GitHub 토큰만 요구하며, `/user/repos?sort=updated&per_page=100`을 사용자 토큰으로 호출한다. 아직 저장소를 고르지 않은 온보딩 단계에서도 목록을 받을 수 있는 이유다.

카드 생성은 기간의 커밋 목록을 먼저 받고 각 커밋 SHA의 상세를 순서대로 조회한다. 변경 파일을 포함하는 첫 상세 커밋의 diff를 카드 입력으로 사용한다. 사용자 사전 생성도 사용자 문서의 토큰으로 같은 상세 조회·diff 선택을 수행한다.

## 선택 저장소와 브랜치

### 저장소 선택이 만드는 범위

온보딩은 `getRepositories` 결과에서 한 항목을 골라 `repositories: [{ fullName, url, branch? }]`로 저장한다. 설정 화면은 Free에서 1개, Pro에서 최대 5개를 저장하며, 저장 후 기존 플래시카드를 삭제하고 새로고침하여 새 설정으로 생성한다. UI의 등급별 제한과 별개로 Firestore 규칙은 어떤 클라이언트 쓰기든 배열을 최대 5개로 제한한다.

커밋·상세·마크다운 프록시는 쿼리 `repositoryFullName`이 저장된 `repositories[].fullName`과 일치할 때만 그 값을 사용한다. 값이 없거나 일치하지 않으면 첫 번째 저장소를 사용한다. 따라서 `repositoryFullName`은 허용 목록 선택자이지 임의의 `owner/repo`를 전달하는 권한 위임 수단이 아니다.

### 브랜치 선택과 기본값

각 저장소는 선택적으로 `branch`를 저장할 수 있다. 앱은 선택한 저장소를 바꾸거나 제거한 뒤 늦게 도착한 브랜치 목록 응답을 적용하지 않는다. 다만 `getBranches`는 deprecated로 표시되어 있으나 현재 온보딩과 설정 화면이 호출한다. 이 함수는 Firebase ID 토큰과 해당 사용자의 GitHub 토큰을 확인한 뒤 요청된 `owner`와 `repo`의 브랜치를 모두 페이지네이션해 가져오며, 요청 좌표를 저장된 `repositories`와 대조하지 않는다. 브랜치 목록 조회 결과를 저장소 권한 검증으로 사용해서는 안 된다.

`getCommits`는 비어 있지 않은 쿼리 `branch`가 있으면 저장된 브랜치보다 이를 우선하여 GitHub commits API의 `sha`로 보낸다. 쿼리 브랜치를 저장된 브랜치 목록과 대조하지는 않는다. 반대로 쿼리에 브랜치가 없으면 선택 저장소에 저장한 비어 있지 않은 `branch`를 사용한다. 즉 저장소 선택은 강제하지만, 특정 브랜치 고정은 현재 강제하지 않는다.

실시간 카드 생성은 저장 브랜치가 없을 때 `getRepositories`에서 받은 `default_branch`를 찾고, 그 조회가 실패하거나 값을 찾지 못하면 브랜치 인자 없이 조회해 GitHub의 기본 브랜치 동작으로 폴백한다. 사용자 사전 생성도 저장 브랜치가 없으면 저장소 메타데이터에서 기본 브랜치를 조회하며, 그 조회의 일반 실패에서는 브랜치 없이 계속 진행한다. 토큰 인증 오류만은 이 폴백을 숨기지 않는다.

`getFilename`은 SHA로 커밋 상세를 읽는다. 반면 `getMarkdown`은 `/contents/{filename}`에 ref를 넣지 않으므로 GitHub 기본 브랜치의 현재 파일을 읽는다. 카드 뷰는 파일 메타데이터에 `raw_url`이 있으면 `getFileContent`를 우선하고, 없을 때만 `getMarkdown`으로 폴백한다. 커밋 시점 파일을 보여야 하는 데이터는 `raw_url`을 보존해야 한다.

## raw 파일 조회의 보안 경계

`getFileContent`는 `raw_url`을 `URL`로 파싱하고 hostname이 정확히 `github.com`, `raw.githubusercontent.com`, `api.github.com` 중 하나일 때만 원격 요청을 보낸다. 누락·잘못된 URL이나 그 밖의 호스트는 `400`으로 거부한다. 이 허용 목록은 클라이언트가 준 임의 인터넷 주소를 서버가 요청하는 경로를 줄이는 최소 경계다.

이 엔드포인트는 커밋 프록시와 의도적으로 다른 인증 모델을 갖는다. Firebase Bearer 토큰이 유효하고 그 사용자 문서에 GitHub 토큰이 있으면 그 토큰을 GitHub 요청에 붙인다. 헤더가 없거나 검증·문서 조회가 실패하면 토큰 없이 요청한다. 그러므로 로그인하지 않은 데모도 허용 호스트의 공개 raw 파일을 읽을 수 있고, private 파일은 해당 권한이 있는 사용자 토큰이 있을 때만 성공할 수 있다.

그러나 이 선택적 토큰 경로는 `repositories` 설정을 요구하지 않으며, raw URL의 저장소 좌표를 선택한 저장소와 비교하지도 않는다. 현재 검사는 fetch 전 입력 URL의 hostname만 다룬다. 선택 저장소로 파일 원문을 엄격히 한정해야 한다면 URL에서 소유자·저장소·경로를 해석해 `repositories`와 대조하고, 리디렉션 정책도 별도 설계해야 한다.

## 공개 랜딩 데모와 private 저장소

| 경로 | 인증과 호출 위치 | 대상 | private 저장소 |
| --- | --- | --- | --- |
| 로그인 커밋·상세·마크다운 | 브라우저의 Firebase ID 토큰 → Functions의 사용자 GitHub 토큰 | 저장된 저장소 중 하나, 불일치 시 첫 항목 | 사용자 토큰 권한이 있으면 가능 |
| 로그인 raw 파일 | Functions가 유효한 Firebase 인증에서 찾은 사용자 토큰을 선택적으로 첨부 | 허용된 GitHub 호스트 URL | 해당 토큰에 권한이 있으면 가능 |
| 비로그인 raw 파일 | Functions가 토큰 없이 요청 | 허용된 GitHub 호스트의 공개 URL | 불가 |
| 랜딩 데모 | 브라우저가 GitHub Public API를 직접 호출, 토큰 없음 | 입력한 공개 저장소의 기본 또는 지정 브랜치 | 불가 |

`generateDemoFlashcards`는 Firebase와 Firestore에 저장하지 않는다. 입력을 `owner/repo`, `owner/repo@branch`, 또는 GitHub URL로 해석하고, 지정 브랜치가 없으면 Public API로 기본 브랜치를 조회한다. 이어 최근 세 커밋과 각 커밋 상세를 브라우저에서 직접 조회해 카드 데이터를 만든다. 토큰이 없으므로 private 저장소에는 사용할 수 없다. 커밋 상세 조회 하나가 실패하면 목록 응답을 대신 쓰지만, 커밋 목록의 `404`는 저장소 없음으로, 다른 비성공 응답은 GitHub API 실패로 처리한다.

## 실패 처리와 변경 시 확인 사항

- 커밋·상세·마크다운 프록시는 GitHub의 비성공 상태와 오류 본문을 전달한다. 필수 쿼리 누락은 `400`이고, 공통 인증·설정 조회에서 발생한 오류는 각 함수의 catch에서 `500`이 된다. UI는 GitHub 장애만으로 단정하지 말고 로그인, 재로그인, 저장소 설정 복구 경로를 안내해야 한다.
- 사용자 사전 생성은 토큰이나 설정이 없거나 `GitHubAuthError`가 발생하면 그 날짜를 `unavailable`로 완료 처리한다. 다른 오류 때문에 일부 조합이 실패하고 덱이 비면 예외를 던져 태스크 큐가 재시도할 수 있게 한다.
- 이 영역에는 `github.ts` 또는 앱 프록시 래퍼를 직접 대상으로 하는 전용 테스트 파일이 없다. 변경 시 Firebase ID 토큰 없음·무효, 저장소 설정 없음, 허용·비허용 `repositoryFullName`, 쿼리 브랜치 우선순위, 세 raw 허용 호스트와 비허용 호스트, 공개·private raw 응답, 공개 데모의 브랜치 폴백을 테스트로 고정하는 것이 중요하다.
