# 파일

- [로컬 개발·에뮬레이터·배포 절차](local-development-and-deployment.md) - Vite 앱과 Firebase Cloud Functions의 환경 설정, Functions Emulator 프록시, 빌드·수동 검증 및 Firebase 배포 순서를 설명한다. Hosting이 기존 app/dist를 그대로 올리는 특성을 고려해 번들 시점 Functions URL과 배포 순서를 관리한다.
- [타임존별 푸시 알림 운영](push-notifications.md) - 브라우저의 FCM 등록 토큰과 알림 선호 설정을 사용자 문서에 저장하고, 매시 실행되는 Cloud Scheduler가 사용자별 현지 시각에 맞춰 FCM을 배치 발송하는 흐름을 설명한다. 시간대·시각 폴백, 실패 관측 한계, 클릭 URL 계약과 변경 시 점검 지점을 다룬다.
