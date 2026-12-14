---
type: integration-boundary
title: GitHub 인증과 저장소 접근
description: GitHub OAuth 토큰을 사용자 문서에 보관하고 Firebase ID 토큰으로 Functions 프록시를 인증하는 접근 흐름을 설명한다. 선택 저장소·브랜치, raw 파일 조회, 공개 데모의 서로 다른 접근 경계도 다룬다.
tags: [github, oauth, firebase, security, repository]
sources:
  - id: openwiki-source-b6c6ae2bb90c52a9539e872d
    resource: repo://app/src/features/flashcard/FlashCardPlayer.tsx
  - id: openwiki-source-f74fb9e99a836f2ffbeec264
    resource: repo://app/src/features/flashcard/lib/demoFlashcards.ts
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
verified:
  - by: openwiki/0.7.0
    at: 2026-12-14T05:21:44.239Z
generated: { by: "openwiki/0.7.0", at: "2026-12-14T05:21:44.239Z" }
---

# GitHub 인증과 저장소 접근

로그인 사용자의 GitHub 조회는 브라우저가 OAuth access token으로 GitHub API를 직접 호출하는 구조가 아니다. 브라우저는 Firebase ID 토큰만 Functions 프록시에 보내고, 프록시는 검증한 `uid`로 사용자 문서에서 GitHub 토큰과 저장소 설정을 찾아 GitHub API를 호출한다. 반면 랜딩 데모와 비로그인 raw 파일 조회는 토큰 없이 공개 GitHub 리소스만 읽는 별도 경로다.

이 문서는 인증 자료와 저장소 범위가 적용되는 HTTP 조회 경계를 다룬다. 카드 생성의 캐시·AI 생성 경로는 [카드 생성 경로](../flashcard/generation-paths.md), 예약 사전 생성은 [플래시카드 사전 생성](../flashcard/pregeneration.md), Firestore 사용자 문서의 권한 규칙은 [Firestore 데이터 경계](../architecture/firestore-data-boundary.md)를 참고한다.

```mermaid
sequenceDiagram
  participant Browser
  participant Firebase
  participant Proxy as GitHub Functions
  participant GitHub
  Browser->>Firebase: GitHub popup sign in
  Firebase-->>Browser: Firebase user and OAuth credential
  Browser->>Firebase: write token to own user document
  Browser->>Proxy: request with Firebase ID token
  Proxy->>Firebase: verify token and read user document
  Firebase-->>Proxy: GitHub token and repositories
  Proxy->>Proxy: resolve repository and branch
  Proxy->>GitHub: API request with GitHub token
  GitHub-->>Proxy: GitHub response
  Proxy-->>Browser: JSON response
```

*로그인 사용자 요청에서는 브라우저가 Firebase ID 토큰만 전송하고, GitHub OAuth 토큰은 Functions가 사용자 문서에서 읽어 GitHub API 요청에만 사용한다.*

## 인증 자료의 소유와 수명

`githubProvider`는 `user:email`과 `repo` scope를 요청한다. `Login`은 `signInWithPopup` 결과의 GitHub credential에서 access token을 얻어 `users/{uid}.githubToken`에 쓴다. 기존 문서가 있으면 `githubToken`과 `updatedAt`만 갱신하므로 `repositories` 같은 기존 설정은 유지된다. 신규 문서는 이 필드들로 생성된다. 토큰 값이나 사용자 식별 정보는 로그, 분석 이벤트, 문서의 예시로 남기지 않는다.

프런트엔드의 `apiClient`는 로그인된 Firebase 사용자에게서 ID 토큰을 가져와 `Authorization: Bearer ...` 헤더에 넣는다. `githubApi.ts`의 `getCommits`, `getFilename`, `getMarkdown`, `getFileContent`, `getRepositories`, `getBranches`는 이 클라이언트를 공유하므로 GitHub 토큰을 함수 요청에 실어 보내지 않는다. 개발 기본 base URL은 `/api`, 프로덕션은 `VITE_FUNCTIONS_URL_PROD`다. 프록시 배포나 로컬 연동에서는 이 base URL, 함수 이름, CORS 구성을 함께 맞춰야 한다.

Firestore에서는 본인만 `users/{uid}`를 읽고 쓸 수 있다. 클라이언트 쓰기는 허용된 필드에 한정되며, `repositories`는 최대 다섯 항목이고 각 항목은 `fullName`, HTTPS `url`, 선택적 `branch`의 타입·길이 제약을 만족해야 한다. 이 규칙은 다른 Firebase 사용자의 문서 접근을 차단하지만, 토큰이 사용자 문서에 존재한다는 사실은 변하지 않으므로 클라이언트 UI와 진단 로그가 토큰을 노출하지 않는 것이 중요하다.

## 프록시의 인증과 저장소 범위

### 인증된 커밋·파일 API

`getCommits`, `getFilename`, `getMarkdown`은 Bearer Firebase ID 토큰을 검증한 뒤 그 `uid`의 사용자 문서를 읽는다. `githubToken` 및 비어 있지 않은 `repositories`가 없으면 GitHub 호출 전에 실패한다. 세 함수는 `invoker: "public"` 및 CORS로 배포되지만, 이는 HTTP 도달성과 preflight 처리를 위한 것이며 익명 GitHub 조회 권한을 부여하지 않는다.

| 앱 래퍼 | Functions 엔드포인트 | GitHub 동작 |
| --- | --- | --- |
| `getRepositories` | `/getRepositories` | 사용자 토큰으로 `/user/repos`를 조회해 선택 UI에 제공 |
| `getCommits` | `/getCommits` | 기간과 브랜치의 커밋 목록 조회 |
| `getFilename` | `/getFilename` | 커밋 SHA의 상세와 변경 파일 조회 |
| `getMarkdown` | `/getMarkdown` | 저장소 경로의 raw 콘텐츠 조회 |
| `getFileContent` | `/getFileContent` | 카드의 raw URL 콘텐츠 조회 |

`repositoryFullName` 쿼리는 저장된 `repositories` 중 `fullName`이 정확히 일치할 때만 채택된다. 생략했거나 일치하지 않으면 배열의 첫 저장소를 사용한다. 따라서 이 세 엔드포인트에서 임의의 저장소 이름을 전달해 대상 저장소를 바꾸지는 못한다.

### 브랜치의 적용 범위

저장소 항목에는 `branch`를 선택적으로 보관한다. 온보딩은 하나의 저장소를 배열로 저장하고, 설정 화면은 Free에서 하나, Pro에서 최대 다섯 개를 저장한다. 설정을 저장한 뒤에는 기존 플래시카드 하위 컬렉션을 삭제하고 페이지를 새로고침해 새 설정으로 재생성한다.

`getCommits`는 저장된 브랜치를 GitHub commits API의 `sha`에 사용한다. 다만 비어 있지 않은 `branch` 쿼리가 있으면 저장된 값보다 우선하며, 저장된 브랜치 목록과 비교하지 않는다. 즉 서버가 강제하는 범위는 저장소이며 브랜치는 고정 경계가 아니다. 브랜치를 보안 또는 재현성 요구사항으로 고정하려면 서버가 요청 브랜치를 저장값과 비교해 거부하거나 무시하도록 바꾸어야 한다.

`getFilename`은 커밋 SHA로 상세를 읽지만, `getMarkdown`은 `ref`를 지정하지 않고 `/contents/{filename}`을 읽으므로 GitHub 기본 브랜치의 현재 콘텐츠를 얻는다. 카드 생성은 먼저 날짜 범위의 커밋 목록을 얻고 상세를 순서대로 조회해 변경 파일이 있는 첫 커밋의 diff를 사용한다. 파일 보기에서는 커밋 상세의 `raw_url`이 있으면 이를 우선하므로 커밋 시점 콘텐츠를 요청할 수 있고, 없을 때 `getMarkdown`으로 폴백한다.

`getBranches`는 `@deprecated`로 표시되어 있지만 온보딩과 설정 UI는 여전히 이를 호출해 브랜치 선택지를 채운다. 이 함수는 ID 토큰과 사용자 문서의 GitHub 토큰은 확인하지만, 요청의 `owner`와 `repo`를 사용자의 `repositories`와 대조하지 않는다. 따라서 이 엔드포인트의 결과를 저장소 접근을 강제하는 권한 검증 수단으로 사용해서는 안 된다.

## raw URL과 공개 데모

`getFileContent`는 `raw_url`을 파싱하고 hostname이 `github.com`, `raw.githubusercontent.com`, `api.github.com` 중 하나일 때만 fetch한다. 유효한 Firebase 인증에서 GitHub 토큰을 찾으면 원격 요청에 Authorization 헤더를 붙이고, 인증이 없거나 토큰을 찾지 못하면 헤더 없이 요청한다. 따라서 공개 raw 리소스는 비로그인 데모에서도 읽을 수 있지만 private 리소스는 해당 토큰 권한이 필요하다.

이 raw 경로는 `repositories` 설정을 요구하지 않으며 URL을 선택된 저장소와 대조하지 않는다. 또한 검사 대상은 최초 URL의 hostname이다. 선택 저장소에 raw 접근을 묶거나 더 강한 SSRF 방어가 필요하면 URL의 저장소·경로를 파싱해 허용 목록과 비교하고 redirect 정책도 명시적으로 제한해야 한다.

| 경로 | 인증과 대상 | private 저장소 |
| --- | --- | --- |
| 로그인 커밋·상세·마크다운 | Firebase ID 토큰 검증 후 사용자 토큰, 선택 저장소 | 토큰 권한이 있으면 가능 |
| 로그인 raw 파일 | 유효한 ID 토큰에서 찾은 사용자 토큰을 선택적으로 첨부 | 토큰 권한이 있으면 가능 |
| 비로그인 raw 파일 | 토큰 없이 허용 GitHub hostname의 URL 요청 | 불가 |
| 랜딩 데모 | 브라우저에서 GitHub Public API 직접 요청 | 불가 |

`generateDemoFlashcards`는 Firebase나 Firestore에 저장하지 않는다. 입력 GitHub URL에서 저장소와 선택적 브랜치를 해석하고, 브랜치가 없으면 공개 저장소의 기본 브랜치를 조회한 뒤 최근 세 커밋과 각 커밋 상세를 브라우저에서 읽는다. 토큰을 사용하지 않으므로 private 저장소에는 사용할 수 없다. 커밋 상세 조회가 실패한 개별 항목은 목록 응답으로 폴백하지만, 커밋 목록 조회의 `404`는 저장소를 찾지 못한 경우로 처리한다.

## 사전 생성과 실패 처리

사용자별 사전 생성은 HTTP 프록시를 경유하지 않고 서버에서 사용자 문서의 GitHub 토큰으로 GitHub API를 호출한다. 각 저장소와 복습 날짜 조합에서 브랜치가 설정되지 않았으면 기본 브랜치를 조회하고, 그 날짜의 커밋 상세를 순서대로 확인해 변경 파일이 있는 첫 커밋의 diff를 카드 생성 입력으로 사용한다.

토큰이나 생성 설정이 없거나 `GitHubAuthError`가 발생하면 해당 날짜를 `unavailable`로 완료 처리한다. 반대로 일반 오류 때문에 일부 조합이 실패하고 결과 덱이 비었으면 완료 기록 없이 예외를 던진다. 태스크의 재시도 설정이 이 경우를 다시 시도할 수 있게 한다. 로그인 토큰을 자동으로 갱신하는 경로는 없으므로 만료·권한 오류를 복구하려면 다시 로그인해야 한다.

### 변경과 테스트 시 확인할 점

- 프록시 인증 오류는 `getCommits`·`getFilename`·`getMarkdown`의 공통 catch에서 현재 `500`으로 포장된다. UI는 GitHub 장애뿐 아니라 로그인, 재로그인, 저장소 미설정 안내도 제공해야 한다.
- GitHub의 비성공 응답은 각 프록시가 대체로 원 상태 코드와 오류 본문을 전달한다. 필수 쿼리 누락과 잘못된 raw URL은 `400`이다.
- 이 영역에는 `github.ts` 또는 브라우저 프록시 래퍼를 직접 대상으로 하는 전용 테스트 파일이 없다. 변경 시 ID 토큰 없음·무효, 토큰 또는 저장소 설정 없음, 허용·비허용 `repositoryFullName`, 저장값과 쿼리 브랜치의 우선순위, 허용·비허용 raw host, 로그인·비로그인에서 공개·private 응답을 테스트로 고정하는 것이 적절하다.
