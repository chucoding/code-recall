---
type: notification-operations
title: 시간대별 푸시 알림 운영
description: 브라우저 FCM 등록과 사용자별 푸시 설정을 바탕으로, 매시 스케줄러가 현지 시각에 맞춰 리마인더를 발송하는 운영 흐름을 설명한다. 시간대 폴백, 배치 전송, 실패 관측의 한계와 클릭 진입 계약을 다룬다.
tags: [firebase, fcm, notifications, scheduler, operations, timezone]
verified:
  - by: openwiki/0.7.0
    at: 2026-12-14T05:21:44.239Z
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
generated: { by: "openwiki/0.7.0", at: "2026-12-14T05:21:44.239Z" }
---

# 시간대별 푸시 알림 운영

이 기능은 설정 화면에서 브라우저 알림 권한과 FCM 등록 토큰을 받은 뒤 `users/{uid}`에 푸시 선호를 저장하고, 서버의 `sendDaily8amPush`가 매시 사용자별 현지 시각을 판정해 리마인더를 보내는 구조다. 발송 권한과 전체 대상 조회는 브라우저가 아니라 Cloud Functions의 Admin SDK가 가진다.

FCM 등록 토큰이나 운영 계정 정보는 문서·이슈·로그에 복사하지 않는다. 웹 푸시의 VAPID 공개 키는 로컬 `app/.env`의 `VITE_VAPID_KEY`로 제공한다.

## 등록부터 클릭까지

```mermaid
sequenceDiagram
  participant User as 사용자
  participant Settings as 설정 화면
  participant Browser as 브라우저와 FCM SDK
  participant Store as Firestore users uid
  participant Scheduler as Cloud Scheduler
  participant Job as sendDaily8amPush
  participant FCM as Firebase Cloud Messaging
  participant Worker as 메시징 서비스 워커
  participant Hosting as Firebase Hosting

  User->>Settings: 푸시 토글을 켬
  Settings->>Browser: 권한 확인 또는 요청
  Browser-->>Settings: granted
  Settings->>Browser: getToken with VAPID key
  Browser-->>Settings: FCM 등록 토큰
  Settings->>Store: 푸시 설정과 시간대 병합 저장
  Scheduler->>Job: 매시 정각 실행
  Job->>Store: pushEnabled 사용자 조회
  Job->>Job: 현지 시와 선호 시 비교
  Job->>FCM: 일치 토큰을 500개씩 전송
  FCM->>Worker: notification 과 data 전달
  User->>Worker: 알림 클릭
  Worker->>Hosting: /app 열기
  Hosting-->>User: app.html 제공
```

*브라우저 등록, 시간대별 대상 선별과 일괄 전송, 알림의 `/app` 클릭 경로까지의 운영 흐름이다.*

앱은 로드 후 `/firebase-messaging-sw.js` 등록을 시도하며 실패는 무시한다. 예약 메시지의 `data`는 `type: "daily-reminder"`와 `url: "/app"`이다. Hosting은 `/app` 및 `/app/**`를 `app.html`로 rewrite하므로 이 URL은 랜딩(`/`)이 아닌 앱 진입점이다. 따라서 알림 URL, 서비스 워커의 클릭 처리, Hosting rewrite는 함께 검증해야 하는 하나의 계약이다.

## 설정과 저장 경계

### 푸시 켜기와 끄기

로그인한 사용자만 토글을 변경할 수 있다. 켜는 경로는 다음 순서다.

1. `Notification` API가 없으면 오류를 표시하고 중단한다.
2. 권한이 `default`일 때만 `Notification.requestPermission()`을 호출한다. 결과가 `granted`가 아니면 푸시 설정을 저장하지 않는다.
3. 동적으로 불러온 `firebase/messaging`의 `getMessaging(app)` 및 `getToken()`으로 등록 토큰을 얻는다. `VITE_VAPID_KEY`가 있으면 옵션으로 전달하며, 빈 토큰은 실패다.
4. 기존 `preferredPushTimezone`이 `null` 또는 `undefined`가 아니면 그 값을 사용하고, 없으면 `Intl.DateTimeFormat().resolvedOptions().timeZone`의 브라우저 시간대를 사용한다.
5. `setDoc(..., { merge: true })`로 `pushEnabled`, `fcmToken`, `preferredPushTimezone`, `updatedAt`을 병합 저장한다.

끄는 경로는 `updateDoc()`로 `pushEnabled: false`와 `updatedAt`만 갱신한다. 토큰은 삭제하지 않으며, 다시 켤 때 얻은 토큰이 기존 값을 덮어쓴다. 따라서 이 구현에는 권한 철회·토큰 회전·기기 교체에 따른 토큰 정리나 다중 기기 토큰 관리가 없다.

### 선호 시각과 시간대

설정 화면은 `preferredPushHour`가 number가 아니면 `8`로 시작한다. 서버도 number가 아니면 `8`로 해석하며, `preferredPushTimezone`이 문자열이 아니거나 빈 문자열이면 `Asia/Seoul`을 사용한다. 불완전한 문서는 결과적으로 서울 시간 08시에 후보가 된다.

시각 선택 UI는 Pro 사용자에게만 표시되며 0–23 중 하나를 쓴다. 선택을 저장할 때는 현재 브라우저 시간대를 `preferredPushTimezone`에 함께 갱신한다. 반면 토큰 등록은 이미 저장된 시간대를 우선하므로, 시간대 변경을 반영하려면 이 저장 경로를 고려해야 한다.

Firestore 규칙은 `users/{uid}`를 본인만 읽고 쓰게 하고, 클라이언트 변경 키를 허용 목록으로 제한한다. 푸시 필드는 `pushEnabled`의 boolean, `fcmToken`의 string 및 최대 1,024자, `preferredPushHour`의 number 및 0–23, `preferredPushTimezone`의 string 및 최대 64자로 검증한다. 시간대 문자열의 IANA 유효성은 규칙에서 검증하지 않는다. 사용자 설정과 서버 전용 상태의 소유권 원칙은 [Firestore 소유권과 보안 경계](../architecture/firestore-data-boundary.md)를 따른다.

## 매시 선별과 일괄 발송

`sendDaily8amPush`는 `asia-northeast3`에서 cron `0 * * * *`로 실행된다. Scheduler 트리거의 `timeZone: "Asia/Seoul"`은 cron의 기준일 뿐, 사용자의 알림을 서울 시간으로 고정하지 않는다. 함수는 `event.scheduleTime`이 문자열이면 이를 기준 시각으로 쓰고, 아니면 실행 시각을 쓴다.

각 실행은 `pushEnabled == true`인 사용자 문서를 조회한다. 문자열 `fcmToken`이 있고, 기준 시각을 해당 문서의 시간대로 환산한 `hour`가 선호 시각과 같을 때만 전송 후보에 넣는다. `getHourInTimezone()`은 `Intl.DateTimeFormat` 결과를 24로 나눈 나머지로 처리하여 자정을 `0`으로 정규화한다. 시간대 규칙 계산은 런타임 `Intl`에 맡기므로 서머타임도 해당 시점의 규칙을 따른다.

```mermaid
flowchart TD
  Trigger["매시 Scheduler 실행"] --> Query["pushEnabled true 사용자 조회"]
  Query --> Each["사용자 문서별 판정"]
  Each --> Local["기준 시각을 사용자 시간대로 환산"]
  Local --> Match{"현지 시와 선호 시 일치"}
  Match -->|"아니오"| Skip["전송 제외"]
  Match -->|"예"| Token{"문자열 FCM 토큰 존재"}
  Token -->|"아니오"| Skip
  Token -->|"예"| Collect["토큰 배열에 추가"]
  Collect --> Batch["최대 500개로 분할"]
  Batch --> Send["sendEach 순차 호출"]
  Send --> Log["성공 실패 집계 로그"]
```

*스케줄러는 전체 활성 사용자를 읽은 뒤 시간대와 토큰 조건을 모두 만족한 대상만 500개 이하 배치로 순차 발송한다.*

대상이 없으면 로그만 남기고 종료한다. 대상이 있으면 모든 메시지에 동일한 notification 및 `data` payload를 넣고, 최대 500개 토큰 단위로 `messaging.sendEach()`를 **순차** 호출한다. 사용자 문서에는 단일 `fcmToken`만 있으므로 사용자별 복수 브라우저를 별도 유지하지 않는다. 또한 토큰 값으로 중복 제거하지 않아 여러 문서가 같은 토큰을 가질 경우 한 실행에서 중복 전송될 수 있다.

## 실패 의미와 운영 한계

정상 응답한 배치에서 개별 실패는 배치 내 인덱스와 오류 메시지를 `console.warn`에 남기며, 마지막에 성공·실패 합계를 로그로 남긴다. 실패·무효 토큰을 Firestore에서 제거하거나 `pushEnabled`를 끄지 않고, 영속적인 발송 이력·실패 큐·재시도 상태도 만들지 않는다. 같은 토큰은 다음 실행의 후보가 될 수 있다.

함수 본문은 하나의 `try/catch`로 감싸져 있다. 잘못된 시간대가 `Intl.DateTimeFormat`에서 예외를 내거나 `sendEach()`가 reject하면 이후 판정 또는 배치 전송은 진행하지 않고 오류를 로그로 남긴 뒤 반환한다. 이 코드에는 사용자·토큰·시각 단위의 멱등 기록이 없으므로 사용자별 정확히 한 번 전송을 보장하지 않는다.

개선 시에는 오류 코드를 분류해 무효 토큰을 안전하게 정리하고, 발송 이력·재시도 상태는 사용자가 삭제할 수 있는 `users/{uid}`가 아닌 서버 전용 컬렉션에 설계한다. 원문 토큰을 로그나 운영 기록에 넣지 않는다.

## 변경과 배포 시 확인할 계약

- **필드 계약:** 설정 UI, `firestore.rules`의 허용 키·검증, 스케줄러의 필드 읽기와 폴백을 함께 바꾼다. 기본 시간대나 기본 시각 변경은 설정이 없는 모든 사용자에게 영향을 준다.
- **시간대 격리:** 현재 규칙은 길이만 확인한다. 잘못된 시간대 하나가 작업 전체를 중단시키지 않게 하려면 서버에서 사용자별 검증·격리를 추가하고, 이미 배포된 클라이언트가 쓴 값과의 호환성도 검토한다.
- **용량:** 매시 전체 활성 사용자를 조회한다. 배치 크기, 병렬화, 리전 변경은 FCM 제한과 Firestore 읽기 비용, Functions 전역 `maxInstances: 10`을 함께 평가한다.
- **배포:** `functions/src/index.ts`가 스케줄 모듈을 export하고 Firebase는 Functions 코드베이스 배포 전에 `pnpm --prefix "$RESOURCE_DIR" run build`를 수행한다. 환경 변수·빌드·배포의 일반 절차는 [로컬 개발과 Firebase 배포](local-development-and-deployment.md)를 참고한다.
- **클릭 경로:** `/app` 메시지 데이터, 서비스 워커, Hosting rewrite를 함께 배포·검증한다. `/`로 바꾸면 랜딩으로 향한다.

## 검증 우선순위

현재 `app/`과 `functions/`에는 전용 테스트 파일이 없다. 변경 전후에는 다음을 확인한다.

1. `pnpm --prefix app run build`, `pnpm --prefix functions run build`, `pnpm --prefix functions run lint`를 실행한다.
2. 규칙에서 본인만 푸시 설정을 읽고 쓸 수 있는지, 범위를 벗어난 시각과 과도한 토큰·시간대 문자열이 거부되는지 확인한다.
3. 권한 거부, 지원하지 않는 브라우저, 빈 토큰, 토글 해제, 저장된 시간대와 브라우저 시간대의 선택을 확인한다. 테스트 산출물에 실제 토큰이나 개인정보를 남기지 않는다.
4. 자정, `Asia/Seoul`·8시 폴백, 서머타임 전환일, 잘못된 시간대, 500개 경계, 일부 `sendEach` 실패와 reject를 mock 또는 테스트 프로젝트에서 검증한다.
5. 배포 환경에서 권한 허용 후 수신하고, 알림 클릭 뒤 `/app` 진입과 새로고침을 확인한다.
