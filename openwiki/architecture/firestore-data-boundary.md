---
type: firestore-boundary
title: Firestore 데이터 소유권과 보안 경계
description: 사용자 설정과 일별 플래시카드, 공개 데모 캐시, 서버 전용 사용량·완료 상태를 Firestore에서 분리하는 접근 규칙과 쓰기 책임을 설명한다.
tags: [firestore, security, data-model, firebase]
sources:
  - id: openwiki-source-e4f0bc11a3299c1766d09546
    resource: repo://app/src/features/flashcard/api/demo-cache.ts
  - id: openwiki-source-38581190ff5761f7869b5cfa
    resource: repo://app/src/features/flashcard/model/useTodayFlashcards.ts
  - id: openwiki-source-160da25a44dc70741e18b505
    resource: repo://app/src/features/subscription/model/use-regenerate-quota.ts
  - id: openwiki-source-bfb9ae1b0bf4894421ba55ae
    resource: repo://app/src/features/trending-repos/api/repos.ts
  - id: openwiki-source-0e97256d55897f70f1346d0b
    resource: repo://app/src/pages/Settings.tsx
  - id: openwiki-source-305c79a54c0c85759c0fa7af
    resource: repo://app/src/shared/config/firebase.ts
  - id: openwiki-source-60b51f83565a4de6497fc329
    resource: repo://firestore.rules
  - id: openwiki-source-c4371dcf561815a8869a8951
    resource: repo://functions/src/ai-guard.ts
  - id: openwiki-source-bcaca72a0469dfd8f568b3ca
    resource: repo://functions/src/flashcard-pregeneration.ts
  - id: openwiki-source-aa514403247ea10f60f7e50c
    resource: repo://functions/src/regenerateQuestion.ts
  - id: openwiki-source-89ba699eeec5f26ffb1f3f63
    resource: repo://functions/src/schedule.ts
  - id: openwiki-source-d21d1984cc0c0d8b5a326634
    resource: repo://functions/src/stripe.ts
  - id: openwiki-source-541ae8313cfd3a449526d707
    resource: repo://functions/src/trending.ts
verified:
  - by: openwiki/0.7.0
    at: 2026-12-06T22:07:19.319Z
generated: { by: "openwiki/0.7.0", at: "2026-12-06T22:07:19.319Z" }
---

`firestore.rules`는 브라우저 Firebase SDK가 소유하는 문서와 Cloud Functions의 Admin SDK만 관리하는 상태를 분리한다. Admin SDK는 규칙을 통과하지 않으므로, 서버 전용 데이터는 별도의 클라이언트 허용 규칙을 만들지 않는 방식으로 보호한다. 특히 본인이 `users/{uid}`를 삭제할 수 있으므로, 삭제로 초기화되면 안 되는 사용량·중복 방지·작업 완료 상태를 사용자 문서에 두지 않는다.

```mermaid
flowchart TD
  Client["클라이언트 SDK"] --> Rules{"firestore.rules"}
  Rules -->|"본인 읽기와 제한된 쓰기"| User["users uid"]
  Rules -->|"본인 읽기와 쓰기"| Deck["users uid flashcards date"]
  Rules -->|"본인 읽기"| Regen["regenerateCounts uid"]
  Rules -->|"공개 읽기"| Cache["meta trendingRepos와 demoFlashcards"]
  Rules -->|"허용 규칙 없음"| Private["aiUsage와 flashcardPregeneration"]
  Admin["Cloud Functions Admin SDK"] --> User
  Admin --> Deck
  Admin --> Regen
  Admin --> Cache
  Admin --> Private
```

클라이언트는 규칙이 허용한 경로만 직접 변경하며, 함수는 같은 사용자·덱 문서와 서버 전용 컬렉션을 함께 관리한다.

## 컬렉션별 소유권과 접근

| 영역 | 경로 | 클라이언트 규칙 | 실제 쓰기 주체와 목적 |
|---|---|---|---|
| 사용자 설정·구독 투영 | `users/{uid}` | 인증 UID가 문서 ID와 같은 본인만 읽기·생성·갱신·삭제 | 설정·로그인 흐름은 허용된 사용자 필드만 병합한다. Stripe 웹훅은 구독 필드를 병합한다. |
| 일별 카드 덱 | `users/{uid}/flashcards/{YYYY-MM-DD}` | 본인 읽기·쓰기 | 앱이 생성·번역·카드 편집 결과를 언어별 필드로 병합하고, 사전 생성 함수도 같은 문서에 쓴다. |
| 재생성 표시 카운터 | `regenerateCounts/{uid}` | 본인 읽기만 | `regenerateCardQuestion`이 사용량을 기록한다. UI는 읽기 전용 구독으로 남은 횟수를 표시한다. |
| 공개 랜딩 캐시 | `meta/trendingRepos`, `demoFlashcards/{cacheId}` | 누구나 읽기, 클라이언트 쓰기 불가 | `refreshTrendingRepos`와 그 하위 데모 카드 작업이 갱신·정리한다. |
| 서버 전용 상태 | `aiUsage`, `demoRegenerateCounts`, `flashcardPregeneration` | 일치하는 `match`가 없어 읽기·쓰기 기본 거부 | AI 비용 한도, 데모 재생성 한도, 사전 생성 완료 결과를 함수만 관리한다. |
| 탈퇴 당일 기록 | `deletedUsers/{uid}` | 본인 읽기·생성만 | 탈퇴 흐름이 먼저 생성하고, 스케줄 함수가 KST 기준 전날 이전 기록을 정리한다. |

`notices/{noticeId}`는 인증 사용자 읽기만 허용한다. 그러나 설정 화면은 별도 경로인 `config/notice`를 구독한다. 이 경로에는 규칙 `match`가 없으므로 현재 규칙에서는 기본 거부 대상이다. 공지 문서 경로를 바꾸거나 `config/notice`에 맞는 최소 읽기 규칙을 별도로 설계해야 한다.

## `users/{uid}`의 필드 경계

생성은 모든 키가 `userWritableFields()`에 있어야 하고, 갱신은 `diff(...).affectedKeys()`만 그 목록에 있어야 한다. 검증도 변경된 키에 한정한다. 그 결과 이전 버전이나 서버가 남긴 값 때문에 무관한 설정 저장이 막히지 않으며, 기존 서버 전용 필드는 보존한 채 클라이언트 소유 설정만 갱신할 수 있다. 반대로 클라이언트는 `subscriptionTier`, `subscriptionPeriodEnd`, `stripeCustomerId` 같은 필드를 생성·변경·삭제할 수 없다.

허용 목록은 저장소 선택, 온보딩, GitHub 접근 값, 푸시 설정, `timezone`, `language`, `updatedAt`이다. 규칙은 다음 계약도 적용한다.

- `repositories`는 최대 5개이고, 각 항목은 `fullName` 및 HTTPS `url`을 가져야 하며 선택 `branch` 외의 키를 가질 수 없다. 각 문자열 길이도 제한한다.
- 불리언 설정, 문자열 길이, `language`의 `ko` 또는 `en`, 푸시 시각 범위를 검사한다. `preferredPushHour`는 과거 클라이언트와의 호환을 위해 정수보다 넓은 `number`를 허용한다.
- `updatedAt`은 길이 제한이 있는 문자열 또는 Firestore `timestamp`를 허용한다. 서비스 워커 캐시에 남아 있는 과거 PWA 번들이 `Date`를 기록할 수 있으므로, 새 규칙이 이를 즉시 거부하면 배포 후에도 실행되는 구버전의 설정 저장이 실패한다.

설정 화면은 `setDoc(..., { merge: true })`로 자신이 소유한 필드만 쓴다. 서버가 같은 문서에 병합하는 구독 상태를 보존하려면 문서 전체 덮어쓰기 대신 이 단위를 유지해야 한다. `useTodayFlashcards`도 앱을 열 때 현재 시간대와 언어가 달라졌을 때만 `updateDoc`로 동기화하며, 스케줄러는 이 설정으로 사용자의 로컬 날짜와 카드 언어를 정한다. 결제 상태의 책임과 웹훅 흐름은 [구독 결제](../integrations/subscription-billing.md)를 참고한다.

## 삭제 가능 문서와 서버 전용 카운터의 분리

회원 탈퇴는 먼저 `deletedUsers/{uid}` 기록을 만들고, 카드 하위 컬렉션과 `users/{uid}`를 삭제한 뒤 Auth 계정을 삭제한다. 설정 저장도 기존 카드 문서를 비운 뒤 새 덱을 만들 수 있다. 따라서 사용자 문서나 카드 덱의 부재는 사용량을 초기화하거나 서버 작업을 미처리로 되돌리는 신호가 되어서는 안 된다.

- `aiUsage`는 인증 호출에 UID별 문서, 비로그인 호출에 호출자 해시별 문서와 전역 문서를 사용한다. `consumeAiQuota`는 한도 검사와 차감을 트랜잭션으로 묶고, 비로그인 경로는 호출자별 한도와 공용 일일 상한을 같은 트랜잭션에서 처리한다. 이 경계는 사용자 문서를 다시 만들어도 사라지지 않는다. 자세한 흐름은 [AI 호출 경계](ai-call-guard.md)를 따른다.
- `regenerateCounts/{uid}`는 읽기 전용 투영이다. UI 구독은 버튼 표시용일 뿐이며 서버 함수가 일일 상한을 검사하고 성공한 모델 응답 뒤 사용량을 기록한다. 현재 이 함수의 읽기·검사·AI 호출·쓰기에는 하나의 Firestore 트랜잭션이 없으므로, 동시 요청에 대한 엄격한 차감 원자성이 필요하면 이 경계를 트랜잭션 또는 원자적 서버 측 예약으로 강화해야 한다.
- `flashcardPregeneration/{uid}`는 날짜와 `saved`, `exists`, `empty`, `unavailable` 완료 결과를 남긴다. 덱이 없다는 사실만으로는 아직 시도하지 않았는지, 해당 날짜에 만들 카드가 없었는지 알 수 없기 때문에 필요하다. 사용자 덱 삭제와 독립되어 있어 삭제가 완료 여부를 바꾸지 않는다.

```mermaid
sequenceDiagram
  participant App as 클라이언트 앱
  participant Rule as Firestore 규칙
  participant Fn as Cloud Functions
  participant DB as Firestore Admin SDK
  App->>Rule: 사용자 설정 또는 덱 쓰기
  Rule-->>App: 소유자와 경로 규칙 검사
  Fn->>DB: 사용량 검사와 서버 상태 기록
  Fn->>DB: 사전 생성 덱 저장
  DB-->>Fn: 서버 전용 상태 또는 트랜잭션 결과
  App->>Rule: regenerateCounts 구독
  Rule-->>App: 본인 읽기만 허용
```

카드·설정의 클라이언트 쓰기와 한도·완료 기록의 서버 쓰기는 같은 Firestore를 사용하지만, 규칙상 교환할 수 없는 책임이다.

## 일별 카드의 생성과 사전 생성 충돌 방지

`useTodayFlashcards`는 로그인 사용자의 `users/{uid}`에서 저장소 선택을 읽은 다음, 오늘의 `flashcards/{YYYY-MM-DD}`에서 현재 언어 덱을 찾는다. 현재 언어 덱이 없고 다른 언어 덱이 있으면 번역한 결과를 남은 문서 예산 안에서 병합한다. 둘 다 없을 때만 생성 결과를 저장한다. 덱 크기 제한은 [덱 크기 예산](../flashcard/deck-size-budget.md)을 참고한다.

스케줄러는 `timezone`, `language`, `repositories`가 유효한 사용자를 읽고, 사용자 현지 시각의 새벽 구간과 최근 활동 여부를 확인한 뒤 완료 기록이 없는 사용자만 태스크 큐에 넣는다. 작업 함수는 먼저 이미 있는 어느 언어의 덱도 존중한다. 생성 중 앱이 먼저 쓸 수 있으므로 저장 직전 트랜잭션에서도 다시 덱 존재를 검사한다. 트랜잭션이 이긴 경우에만 해당 언어 필드를 병합하고, 그렇지 않으면 `exists`로 완료 기록을 남긴다. 재시도와 결과 상태의 의미는 [플래시카드 사전 생성](../flashcard/pregeneration.md)을 참고한다.

## 공개 캐시의 별도 경계

비로그인 랜딩은 `meta/trendingRepos`와 `demoFlashcards`만 직접 읽는다. 캐시 조회는 문서가 없거나 읽기에 실패하면 `null`을 반환해 대체 흐름이 진행될 수 있게 한다. `refreshTrendingRepos`는 수집 결과가 최소 개수에 미달하면 기존 Trending 캐시를 덮어쓰지 않으며, 유효한 목록을 쓴 후 데모 카드를 만들고 목록 밖의 오래된 데모 문서를 삭제한다.

공개 읽기는 데이터 공개 범위다. 이 캐시에 사용자별 덱, 접근 토큰, 사용량 또는 개인 설정을 추가해서는 안 된다. 데모 캐시 식별자는 저장소 좌표와 언어로 구성되며 `/` 대신 `__`를 사용한다.

## 변경·운영 점검 목록

1. **새 필드의 삭제 의미를 먼저 정한다.** 사용자 설정이면 `users` 허용 목록, 생성 키 검사, 갱신 키 검사, 타입 검증을 함께 바꾼다. 사용량·결제 권한·완료 기록이면 서버 전용 컬렉션으로 분리한다.
2. **클라이언트와 서버의 병합 단위를 맞춘다.** 서버 필드가 있는 `users`는 필드 병합을 유지한다. 경쟁 가능한 덱 저장은 존재 검사와 쓰기를 트랜잭션으로 묶는다.
3. **PWA 롤링 배포를 보존한다.** Firestore 초기화는 `getFirestore(app)`만 호출하며 IndexedDB 영속성을 명시적으로 활성화하지 않는다. 여기서의 호환성 문제는 Firestore 오프라인 영속화가 아니라 서비스 워커 캐시의 구버전 JavaScript와 새 규칙의 공존이다. 기존에 허용된 값 형식을 즉시 금지하지 말고 제한된 구·신 형식을 함께 지원한 뒤 전환 기간 후 정리한다.
4. **규칙과 함수 경계를 함께 시험한다.** 타인 UID 접근, 허용되지 않은 키의 생성·갱신·삭제, 서버 필드를 지닌 문서의 정상 설정 갱신, 사용자 삭제 뒤 서버 카운터 보존, 공개 캐시의 익명 읽기와 쓰기 거부를 규칙 에뮬레이터에서 검증한다. 함수는 사전 생성 경쟁과 한도 동시 요청도 별도로 검증한다.

GitHub 접근 값의 수명과 사용 위치는 [GitHub 접근](../integrations/github-access.md), 푸시 설정을 서버가 소비하는 방식은 [푸시 알림 운영](../operations/push-notifications.md)을 함께 확인한다.
