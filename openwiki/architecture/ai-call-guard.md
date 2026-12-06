---
type: 보안 경계
title: 공개 AI 호출의 인증·할당량·입력 경계
description: 비로그인 데모와 로그인 사용자가 호출하는 공개 AI HTTP 함수의 인증별 일일 할당량, 서버 소유 카운터, 입력 크기 제한 및 오류·차감 순서를 설명한다.
tags: [ai, security, cost-control, firebase]
sources:
  - id: openwiki-source-6a1f26bbf1befe09d5589480
    resource: repo://app/src/features/ai-generation/api/openaiApi.ts
  - id: openwiki-source-a04bcb0574c1bdde93d8da0a
    resource: repo://app/src/features/ai-generation/api/translateApi.ts
  - id: openwiki-source-154558270ce37c4ae3ee5619
    resource: repo://app/src/shared/api/auth-header.ts
  - id: openwiki-source-60b51f83565a4de6497fc329
    resource: repo://firestore.rules
  - id: openwiki-source-c4371dcf561815a8869a8951
    resource: repo://functions/src/ai-guard.ts
  - id: openwiki-source-658fd29abbfa6aaa597050c9
    resource: repo://functions/src/flashcard-generation.ts
  - id: openwiki-source-efe599ca5965128ca94a8620
    resource: repo://functions/src/openai.ts
  - id: openwiki-source-aa514403247ea10f60f7e50c
    resource: repo://functions/src/regenerateQuestion.ts
  - id: openwiki-source-667eb5d8c6e8dd4c13cc4171
    resource: repo://functions/src/translateFlashcards.ts
verified:
  - by: openwiki/0.7.0
    at: 2026-12-06T22:07:19.319Z
generated: { by: "openwiki/0.7.0", at: "2026-12-06T22:07:19.319Z" }
---

# 범위와 목적

`openaiChatCompletions`와 `translateFlashcards`는 랜딩 데모의 비로그인 방문자도 호출해야 하므로 CORS를 허용하고 `invoker: "public"`으로 배포한 HTTP 함수다. 앱은 프로덕션에서 환경 변수의 Functions 기본 URL에 함수 이름을 붙여 요청하고, 로그인 상태이면 Firebase ID 토큰을 `Authorization` 헤더에 실어 보낸다. URL은 빌드 산출물에서 알 수 있고 Functions URL 형식도 예측 가능하므로, 주소를 숨기는 것은 인증이나 남용 방지 수단이 될 수 없다.

보호 경계는 `functions/src/ai-guard.ts`의 `consumeAiQuota`다. 모델 요청 전 서버가 소유한 일일 카운터를 원자적으로 증가시키며, 인증 여부에 따라 서로 다른 버킷을 고른다. 즉 이 설계는 공개 엔드포인트를 비공개로 바꾸는 방식이 아니라, 공개 호출을 전제로 요청량과 입력량을 제한한다.

`regenerateCardQuestion`도 공개 HTTP 함수이지만 공용 guard를 공유하지 않는다. 이 함수는 로그인 `regenerateCounts`와 비로그인 `demoRegenerateCounts`를 사용하는 별도 정책이다. 따라서 아래의 `aiUsage` 한도, 익명 전역 상한, **모델 호출 전** 차감 규칙을 질문 재생성에 적용해서는 안 된다.

```mermaid
flowchart TD
  Client["브라우저"] --> Request["공개 HTTP 함수 요청"]
  Request --> Valid{"요청 구조와 입력 제한 통과"}
  Valid -->|"아니오"| InputError["400 또는 413 응답"]
  Valid -->|"예"| Auth{"Bearer 헤더가 있는가"}
  Auth -->|"예"| Verify{"ID 토큰 검증"}
  Verify -->|"실패"| Unauth["401 UNAUTHENTICATED"]
  Verify -->|"성공"| UserTx["uid 카운터 트랜잭션 증분"]
  Auth -->|"아니오"| IpKey["X-Forwarded-For 첫 IP 또는 req.ip 해시"]
  IpKey --> AnonTx["호출자와 anonGlobal 동시 트랜잭션"]
  AnonTx --> GlobalCheck{"전역 상한 미만"}
  GlobalCheck -->|"아니오"| GlobalLimit["429 DEMO_BUDGET_EXCEEDED"]
  GlobalCheck -->|"예"| CallerCheck{"호출자 상한 미만"}
  CallerCheck -->|"아니오"| CallerLimit["429 LIMIT_EXCEEDED"]
  CallerCheck -->|"예"| Reserved["두 카운터 증분 완료"]
  UserTx --> UserLimit{"사용자 상한 미만"}
  UserLimit -->|"아니오"| UserBlocked["429 LIMIT_EXCEEDED"]
  UserLimit -->|"예"| Reserved
  Reserved --> Model["OpenAI 모델 호출"]
  Model --> Result["정상 결과 또는 500 오류"]
```

*공용 guard의 입력 검사, 인증 분기, 트랜잭션 차감과 모델 호출 순서다. IP 헤더는 호출자 키에만 쓰이며, 위조 가능성은 `anonGlobal`의 공유 상한으로 완화한다.*

## 호출자·날짜·저장소 경계

| 호출 상태 | 식별 키 | 일일 한도 | 추가 제한 |
| --- | --- | ---: | --- |
| 유효한 Firebase ID 토큰이 있는 Free 사용자 | 검증된 `uid` | 100 | 없음 |
| 유효한 Firebase ID 토큰이 있는 Pro 사용자 | 검증된 `uid` | 300 | 없음 |
| `Authorization` 헤더가 없는 데모 호출 | `X-Forwarded-For` 첫 값 또는 `req.ip`의 SHA-256 앞 32자 | 30 | 모든 비로그인 호출이 공유하는 500회 상한 |

`Authorization`이 `Bearer `로 시작하면 guard는 ID 토큰을 검증한다. 검증에 실패한 토큰을 익명 호출로 대체하지 않고 `401` 및 `UNAUTHENTICATED`를 반환하며 카운터도 바꾸지 않는다. 헤더가 없을 때만 익명 정책을 적용한다. 따라서 앱의 `getAuthHeader`는 로그인 사용자가 데모 버킷을 쓰지 않도록 토큰을 보낸다. 토큰 획득에 실패하면 빈 헤더로 요청하므로 서버에서는 익명 정책이 적용될 수 있다.

일 경계는 `getTodayKST()`가 현재 시각에 9시간을 더해 만드는 `YYYY-MM-DD`다. 카운터 문서의 `date`가 오늘과 다르면 저장된 `count`를 0으로 간주하고, 허용된 다음 호출이 새 날짜·카운트·`updatedAt`으로 기록한다. 별도 정리 작업 없이 KST 자정을 기준으로 집계가 바뀐다.

`aiUsage`는 클라이언트 규칙 `match`가 없는 서버 전용 컬렉션이다. 반면 `users/{uid}`는 본인 삭제가 허용되므로 사용량을 거기에 두면 문서 삭제와 재생성으로 한도를 초기화할 수 있다. Admin SDK로 실행되는 guard만 `aiUsage`를 읽고 쓴다. 이 소유권 분리의 일반 원칙은 [Firestore 데이터 경계](firestore-data-boundary.md)를 참고한다.

## 익명 요청의 두 겹 제한과 원자성

익명 호출의 원본 IP는 저장하지 않고 해시를 문서 ID로 사용한다. 다만 `X-Forwarded-For`의 첫 값은 호출자가 제공할 수 있으므로, IP별 30회 제한만으로는 값을 바꿔 우회할 수 있다. 이 값은 신원 증명이 아니라 호출량을 대략 분리하는 키다.

이를 보완하기 위해 guard는 `anon__${ipHash}`와 `anonGlobal`을 **하나의 Firestore 트랜잭션**에서 함께 읽고 쓴다. 트랜잭션은 전역 카운터를 먼저 검사하고 그 다음 호출자별 카운터를 검사한다. 전역 상한이면 `429 DEMO_BUDGET_EXCEEDED`, 호출자별 상한이면 `429 LIMIT_EXCEEDED`를 반환하며 어느 경우도 증가시키지 않는다. 허용될 때만 두 문서를 함께 1 증가시키므로, 동시에 도착한 요청이 같은 잔여 횟수를 보고 각각 통과하는 경쟁을 방지한다. IP 헤더 위조로 호출자별 키를 늘려도 익명 트래픽 전체가 공유하는 상한은 우회하지 못한다.

로그인 호출에는 이 익명 전역 상한을 적용하지 않는다. 익명 트래픽이 상한을 모두 소비해도 인증 사용자의 생성·번역까지 멈추지 않도록 분리한 것이다. IP 값의 진위를 더 강하게 보장해야 한다면 이 guard만으로 해결되지 않으며, 별도의 요청 출처 검증을 설계해야 한다.

## 입력 크기와 차감 순서

호출 횟수 제한만으로는 하나의 요청이 매우 큰 프롬프트가 되는 문제를 막지 못한다. 두 공용 함수는 다음과 같이 서로 다른 입력 경계를 적용한다.

| 경로 | 제한 | 처리와 차감 순서 |
| --- | --- | --- |
| 카드 생성 `openaiChatCompletions` | `MAX_FLASHCARD_PROMPT_CHARS` 30,000자 | `text` 존재를 확인한 뒤 quota를 차감한다. 공용 `requestFlashcardCompletion`이 본문 앞부분을 상한까지 잘라 경고를 남기고 모델을 호출한다. |
| 카드 번역 `translateFlashcards` | `MAX_TRANSLATE_CARDS` 200장 | 카드 배열과 언어를 검증하고, 초과면 quota 차감·모델 호출 전에 `413 PAYLOAD_TOO_LARGE`로 거부한다. |
| 카드 번역 `translateFlashcards` | `MAX_TRANSLATE_PROMPT_CHARS` 120,000자 | 질문·답변 쌍을 JSON으로 직렬화한 길이를 검사하고, 초과면 같은 `413`으로 거부한다. |

번역은 모델 결과를 원본 카드 인덱스에 맞춰 다시 합친다. 입력을 잘라 카드 수가 바뀌면 이 대응이 깨지므로 생성 경로와 달리 거부한다. 모델 결과 항목 수가 입력과 다르면 경고를 남기고, 없는 번역 항목에는 원래 `question`과 `answer`를 유지한다.

공용 guard가 허용을 반환할 때 Firestore 트랜잭션의 증가가 이미 끝났다. 그 뒤 OpenAI 요청, 네트워크, 모델 응답 JSON 파싱이 실패해도 공용 카운터를 되돌리는 로직은 없다. 이는 동시 요청에서 같은 허용량을 중복 소비하지 않게 하지만, 성공 결과 없이 생성·번역 할당량이 소비될 수 있음을 뜻한다. 환불이나 재시도를 도입하려면 오류 처리에서 단순 감소시키지 말고, 요청 식별자와 예약·확정 상태를 포함해 중복 실행을 판별하는 별도 설계를 둬야 한다.

오류 본문도 외부 계약이다. guard 오류는 함수가 해당 상태와 본문을 그대로 반환한다. 번역은 공급자 비정상 응답의 상태만 클라이언트 오류 메시지에 담지만, 카드 생성은 `OpenAIRequestError`의 공급자 상태와 본문을 500 응답에 포함한다. 공급자 오류 노출 정책을 바꾸려면 두 경로를 함께 검토해야 한다.

## 질문 재생성은 별도 경계

`regenerateCardQuestion`은 `Bearer` 헤더가 있으면 토큰으로 `uid`를 검증하고 `regenerateCounts/{uid}`를, 없으면 요청 본문의 `demoDeviceId` 해시로 `demoRegenerateCounts/{hash}`를 선택한다. 두 경로 모두 KST 날짜와 등급별 또는 데모별 한도를 검사한다. 관련 카운터는 사용자 문서 밖에 있어 삭제로 초기화되지 않으며, 로그인 카운터는 본인 읽기만 허용된다.

하지만 재생성 카운터의 동작은 공용 guard와 다르다. 함수는 현재 카운트를 일반 읽기로 검사하고 OpenAI 호출과 응답 파싱이 성공한 **뒤** `set`으로 `count + 1`을 기록한다. 따라서 실패한 모델 호출은 재생성 카운터를 소비하지 않는다. 또한 읽기·한도 판정·쓰기가 단일 트랜잭션이 아니므로, 동시 재생성 요청은 같은 값을 읽고 각각 허용될 수 있다. 이 경로를 공용 guard로 통합하거나 별도로 강화할 때는 정책 값뿐 아니라 이 차감 시점과 원자성 차이도 결정해야 한다.

## 변경·운영 점검

- 공개 함수 이름이나 URL 조합을 바꾸면 `openaiApi.ts`, `translateApi.ts`와 개발 환경의 `/api` 프록시를 함께 점검한다. 프로덕션은 `VITE_FUNCTIONS_URL_PROD`, 개발은 `/api`를 사용한다.
- 공용 guard의 Pro 판정은 서버가 읽은 `users/{uid}.subscriptionTier === "pro"`뿐이며 나머지는 Free다. 한도 또는 등급을 바꿀 때는 이 서버 소유 필드의 쓰기 경계도 함께 검토한다.
- `aiUsage`의 문서 ID 접두사와 `anonGlobal`은 정책 상태다. 이름이나 저장 위치를 바꾸려면 기존 일일 사용량의 연속성과 클라이언트 비쓰기 불변식을 명시적으로 이전한다.
- Functions 패키지에는 현재 전용 자동 테스트 스크립트가 없다. 변경 후 최소한 lint와 빌드를 수행하고 Emulator에서 유효 토큰·헤더 없는 호출·잘못된 Bearer 토큰, 각 `413` 입력, 한도 도달, 모델 실패 후 재호출을 확인한다.

```bash
pnpm --prefix functions run lint
pnpm --prefix functions run build
```

카드 생성의 공용 모델 호출과 사전 생성 경로는 [카드 생성 경로](../flashcard/generation-paths.md)에서, 덱 크기를 줄이는 별도 예산은 [덱 크기 예산](../flashcard/deck-size-budget.md)에서 다룬다.
