---
type: notification-operations
title: 타임존별 푸시 알림 운영
description: 브라우저의 FCM 등록 토큰과 알림 선호 설정을 사용자 문서에 저장하고, 매시 실행되는 Cloud Scheduler가 사용자별 현지 시각에 맞춰 FCM을 배치 발송하는 흐름을 설명한다. 시간대·시각 폴백, 실패 관측 한계, 클릭 URL 계약과 변경 시 점검 지점을 다룬다.
tags: [firebase, fcm, notifications, scheduler, operations, timezone]
verified:
  - by: openwiki/0.7.0
    at: 2026-12-06T22:07:19.319Z
sources:
  - id: openwiki-source-3e6f4b4f8f3965d2e9e4ed43
    resource: repo://app/src/main.tsx
  - id: openwiki-source-0e97256d55897f70f1346d0b
    resource: repo://app/src/pages/Settings.tsx
  - id: openwiki-source-e2d36065640e6201821ff884
    resource: repo://firebase.json
  - id: openwiki-source-60b51f83565a4de6497fc329
    resource: repo://firestore.rules
  - id: openwiki-source-94f067e411507438068e4aeb
    resource: repo://functions/src/index.ts
  - id: openwiki-source-89ba699eeec5f26ffb1f3f63
    resource: repo://functions/src/schedule.ts
  - id: openwiki-source-7b16b1573c8ef4417ee924bc
    resource: repo://functions/src/timezone.ts
generated: { by: "openwiki/0.7.0", at: "2026-12-06T22:07:19.319Z" }
---

# 타임존별 푸시 알림 운영

푸시 알림은 설정 화면이 웹 알림 권한과 FCM 등록 토큰을 `users/{uid}`에 저장하고, 서버의 `sendDaily8amPush`가 매시 `pushEnabled` 사용자를 조회해 선호한 **사용자 현지 시각**에만 FCM으로 발송하는 구조다. 브라우저는 전송 대상 전체를 조회하거나 FCM을 직접 발송하지 않으며, 이 책임은 Cloud Functions의 Admin SDK에 있다.

FCM 등록 토큰, 사용자 식별 정보, 운영 계정 정보, VAPID 값은 문서·이슈·로그에 복사하지 않는다. 웹 푸시의 VAPID 공개 키는 로컬 `app/.env`의 `VITE_VAPID_KEY`로 제공한다. 환경 파일과 배포 순서는 [로컬 개발·에뮬레이터·배포 절차](local-development-and-deployment.md)를 따른다.

## 등록부터 수신·클릭 URL까지

```mermaid
sequenceDiagram
  participant User as 사용자
  participant Settings as 설정 화면
  participant Browser as 브라우저와 FCM SDK
  participant Store as Firestore users uid
  participant Scheduler as Cloud Scheduler
  participant Job as sendDaily8amPush
  participant FCM as Firebase Cloud Messaging
  participant Worker as firebase messaging service worker
  participant Hosting as Firebase Hosting

  User->>Settings: 푸시 토글을 켬
  Settings->>Browser: 권한 확인 또는 요청
  Browser-->>Settings: granted
  Settings->>Browser: getToken with VAPID key
  Browser-->>Settings: FCM 등록 토큰
  Settings->>Store: 푸시 설정과 시간대 병합 저장
  Scheduler->>Job: 매시 정각 실행
  Job->>Store: pushEnabled 사용자 조회
  Job->>Job: 사용자 현지 시와 선호 시 비교
  Job->>FCM: 일치 토큰을 500개씩 전송
  FCM->>Worker: notification과 url data 전달
  User->>Worker: 알림 클릭
  Worker->>Hosting: url data의 /app 열기
  Hosting-->>User: app.html 제공
```

*등록, 매시 대상 선별, FCM 배치 전송 및 메시지가 지정한 `/app` 진입 URL의 계약을 나타낸다. 클릭을 실제로 여는 서비스 워커 처리 코드는 현재 열람 가능한 소스 범위에 포함되어 있지 않으므로, 마지막 두 단계는 메시지 데이터와 Hosting rewrite가 구성하는 목적지 계약이다.*

앱은 로드 시 `/firebase-messaging-sw.js` 등록을 시도하며, 실패는 무시한다. 스케줄 작업은 `type: "daily-reminder"` 및 `url: "/app"` 데이터를 보낸다. Firebase Hosting은 `/app`과 `/app/**`를 `app.html`로 rewrite하고, PWA의 시작 URL도 `/app`이다. 따라서 클릭 처리기가 이 데이터를 사용한다면 랜딩(`/`)이 아닌 인증 앱의 진입점으로 향해야 한다. 다만 현재 열람 가능한 코드에는 `notificationclick` 처리기를 검증할 서비스 워커 본문이 없으므로, 배포 산출물에서 실제 클릭·포커스·새 창 동작을 확인해야 한다.

## 설정과 `users/{uid}` 저장 계약

### 푸시 켜기와 끄기

로그인하지 않은 사용자는 토글을 변경할 수 없다. 켤 때 `handlePushToggle`은 다음 순서로 실행한다.

1. `Notification` API가 없는 환경이면 오류를 표시하고 중단한다.
2. 현재 권한이 `default`일 때만 `Notification.requestPermission()`을 호출한다. 결과가 `granted`가 아니면 Firestore 설정을 저장하지 않는다.
3. 동적으로 불러온 `firebase/messaging`의 `getMessaging(app)` 및 `getToken()`으로 등록 토큰을 얻는다. `VITE_VAPID_KEY`가 있으면 옵션으로 전달하고, 없으면 SDK 기본 호출을 한다. 빈 토큰은 실패다.
4. 사용자 문서에 `preferredPushTimezone` 필드가 `null`이나 `undefined`가 아닌 값으로 있으면 그 값을 그대로 사용하고, 없을 때만 `Intl.DateTimeFormat().resolvedOptions().timeZone`으로 브라우저 IANA 시간대를 얻는다.
5. `setDoc(..., { merge: true })`로 `pushEnabled: true`, `fcmToken`, `preferredPushTimezone`, `updatedAt`을 병합한다.

끌 때는 `updateDoc`으로 `pushEnabled: false`와 `updatedAt`만 바꾼다. 기존 `fcmToken`은 삭제하지 않으며, 다시 켤 때 새 `getToken()` 결과가 이를 덮어쓴다. 따라서 이 경로는 토큰 회전, 권한 철회, 기기 교체 또는 만료 토큰을 정리하는 기능이 아니다.

### 선호 시각·시간대와 폴백

설정 로드 시 `preferredPushHour`가 `number`가 아니면 UI는 `8`로 시작한다. 서버도 같은 조건에서 `8`을 사용한다. `preferredPushTimezone`이 빈 문자열이거나 문자열이 아니면 서버는 `Asia/Seoul`을 사용한다. 즉 두 값이 없는 기존 사용자 문서는 **서울 시간 08시** 후보가 된다.

Pro UI의 시각 선택기는 0부터 23까지를 보여 주며, 값을 바꿀 때 `preferredPushHour`와 그 시점 브라우저의 `preferredPushTimezone`을 함께 저장한다. 반면 토큰 등록은 기존 시간대가 `null`/`undefined`가 아니면 유지한다. 시간대가 바뀐 사용자는 토글을 다시 켜는 것만으로 기존 유효 시간대가 갱신되리라 가정하면 안 된다.

규칙은 `fcmToken`을 최대 1,024자 문자열, `preferredPushTimezone`을 최대 64자 문자열, `preferredPushHour`를 0–23의 `number`로 제한하고 `pushEnabled`에는 boolean을 요구한다. 시간대가 실제 IANA 이름인지 또는 시각이 정수인지는 규칙에서 검증하지 않는다. 예를 들어 소수 시각은 저장될 수 있지만 서버가 정수 시간과 엄격히 비교하므로 일치하지 않는다. 잘못된 시간대는 아래의 스케줄 작업 전체에 영향을 줄 수 있다.

`users/{uid}`는 소유자만 읽고 생성·갱신·삭제할 수 있고, 클라이언트 쓰기는 허용 필드와 변경 필드의 형식 검사도 통과해야 한다. 함수의 Admin SDK는 이 규칙을 우회한다. 사용자 문서의 소유권과 서버 전용 상태의 분리는 [Firestore 데이터 소유권과 보안 경계](../architecture/firestore-data-boundary.md)를 참고한다.

## 매시 스케줄과 수신자 선택

`sendDaily8amPush`는 `asia-northeast3`에서 cron `0 * * * *`로 실행된다. 트리거 설정의 `timeZone: "Asia/Seoul"`은 **Scheduler가 cron을 해석하는 기준 시간대**다. 수신자를 고를 때 사용하는 시간대는 각 사용자 문서의 `preferredPushTimezone`이며, 이 둘은 별개의 계약이다. Scheduler 기준 시간대가 서울이라는 이유만으로 모든 사용자가 서울 시간에 수신하는 것은 아니다.

함수는 이벤트의 `scheduleTime`이 문자열이면 이를 기준 시각으로 쓰고, 없으면 실행 시점의 `new Date()`를 쓴다. 이후 각 사용자 시간대에 이 동일한 시각을 환산한다. `getHourInTimezone()`은 `Intl.DateTimeFormat`으로 현지 시를 구하고, 런타임이 자정을 `24`로 표시하는 경우 `% 24`로 `0`으로 정규화한다. 현지 시가 선호 시각과 같을 때만 토큰을 후보에 넣으므로, 매시 실행이 UTC 오프셋과 서머타임 규칙을 각 시간대 계산에 맡겨 포괄한다.

실행 순서는 다음과 같다.

1. Firestore에서 `pushEnabled == true`인 모든 사용자 문서를 읽는다.
2. 문자열 `fcmToken`이 있고, 사용자 시간대의 현재 시가 `preferredPushHour`와 같은 문서의 토큰만 배열에 넣는다. 시간대가 없거나 비어 있으면 `Asia/Seoul`, 시각이 숫자가 아니면 `8`을 적용한다.
3. 후보가 없으면 로그를 남기고 정상 종료한다.
4. 후보를 최대 500개씩 나누어, 같은 notification과 data payload를 담은 메시지를 `messaging.sendEach()`로 **순차** 전송한다.
5. 각 응답의 성공·실패를 합산하고 마지막에 집계 로그를 남긴다.

사용자 문서에는 단일 `fcmToken` 필드만 있으므로 사용자별 여러 브라우저나 기기를 별도 등록으로 유지하지 않는다. 또한 토큰 배열을 중복 제거하지 않으므로 서로 다른 문서가 같은 토큰을 가진 경우 같은 실행에서 중복 전송할 수 있다.

## 실패 의미와 운영 한계

발송의 영속 상태나 재시도 큐는 없다. `sendEach()`가 응답하면 실패한 메시지에 대해 배치 내 인덱스와 오류 메시지를 `console.warn`으로 기록하고, 성공·실패 합계를 `console.log`에 기록한다. 실패·무효·만료 토큰을 Firestore에서 삭제하거나 비활성화하지 않으며, 실패 원인이나 재시도 상태도 저장하지 않는다. 따라서 해당 토큰은 다음 매시 실행에서도 다시 후보가 될 수 있다.

전체 함수는 하나의 `try/catch`로 감싸져 있다. `preferredPushTimezone`이 유효하지 않으면 `Intl.DateTimeFormat`이 예외를 던질 수 있고, 이 경우 그 뒤 사용자 판정 및 발송은 진행하지 않고 오류만 기록한다. 한 배치의 `sendEach()`가 reject하면 이후 배치도 실행되지 않는다. 오류를 다시 던지지 않으므로, 이 함수 코드만으로 Scheduler 재시도나 실패 배치 재처리를 보장할 수 없다.

현재 보장은 “조건에 맞는 토큰에 전송을 시도하고 Functions 로그에서 결과를 관찰한다”는 수준이다. 다음은 구현돼 있지 않다.

- FCM 오류 코드에 따른 만료·무효 토큰 삭제 또는 비활성화
- 사용자·토큰·시각 단위의 영속 발송 이력, 실패 큐, 재시도 정책
- 잘못된 시간대를 해당 사용자만 제외하는 격리
- 토큰 갱신과 다중 기기 토큰 집합 관리
- 사용자별 정확히 한 번 전송 보장

개선 시에는 원문 토큰을 로그에 남기지 말고 오류 코드를 분류한 집계 또는 안전한 식별자만 기록한다. 재시도·정리 상태는 사용자가 삭제할 수 있는 `users/{uid}` 설정 문서와 분리된 서버 전용 컬렉션에 둔다.

## 변경과 배포 시 점검

- **필드 계약:** 클라이언트 저장 코드, `firestore.rules`의 허용 목록·형식 검사, 스케줄러의 필드 읽기와 폴백을 함께 바꾼다. 기본 시각이나 기본 시간대를 바꾸면 설정이 비어 있는 기존 사용자 전체의 수신 시각이 바뀐다.
- **시간대 처리:** 규칙은 길이만 검사한다. 서버에서 시간대를 검증하거나 사용자별 예외를 격리하려면 캐시된 이전 PWA가 쓸 수 있는 값과의 호환성을 검토한다. 다른 스케줄 작업의 시간대 검증·격리 방식은 [사용자 일별 덱 사전 생성](../flashcard/pregeneration.md)과 비교할 수 있다.
- **스케줄과 용량:** `0 * * * *`를 하루 한 번의 서울 시간 cron으로 바꾸면 사용자 현지 시각 전달이 깨진다. 배치 크기 500, 순차 발송, 전체 `users` 조회 비용, Functions 전역 `maxInstances: 10`을 함께 평가한다. `functions/src/index.ts`가 스케줄 모듈을 export하며, `firebase.json`은 Functions 배포 전에 이 코드베이스를 빌드한다.
- **클릭 URL:** `data.url`, 서비스 워커의 실제 클릭 처리, Hosting rewrite, PWA 시작 URL을 하나의 URL 계약으로 테스트한다. `/app`을 `/`로 바꾸면 랜딩으로 향한다.
- **비밀과 관측:** VAPID 키와 등록 토큰을 테스트 산출물·경고 로그에 넣지 않는다. 실패율이나 전달 보장을 로그 집계만으로 약속하지 않는다.

## 검증 우선순위

현재 `app/`과 `functions/`에는 전용 테스트 파일이 없다. 변경 전에는 다음을 우선 확인한다.

1. `pnpm --prefix app run build`, `pnpm --prefix functions run build`, `pnpm --prefix functions run lint`를 실행한다.
2. 규칙에서 본인만 설정을 읽고 쓰며, 허용되지 않은 필드, 범위를 벗어난 시각, 과도한 길이의 토큰·시간대가 거부되는지 확인한다.
3. 지원하지 않는 브라우저, 권한 거부, 빈 토큰, 토글 해제 후 토큰 보존, 기존 시간대 유지와 Pro 시각 변경 경로를 검증한다. 실제 토큰이나 계정 정보는 남기지 않는다.
4. `scheduleTime` 부재 시 현재 시각 폴백, 자정, `Asia/Seoul` 및 8시 폴백, 여러 UTC 오프셋, 서머타임 전환일, 잘못된 시간대 하나가 전체 작업에 미치는 영향을 mock 또는 테스트 프로젝트에서 확인한다.
5. 500개 경계, 일부 응답 실패, `sendEach()` reject 뒤 후속 배치 미실행, 그리고 만료 토큰이 자동 삭제되지 않는 현재 동작을 확인한다.
6. 배포 환경에서 수신과 알림 클릭을 실제 브라우저에서 확인한다. 특히 서비스 워커가 `data.url`을 읽어 `/app`을 열거나 기존 앱 창을 포커스하는지, `/app` 새로고침도 `app.html`로 진입하는지를 확인한다.
