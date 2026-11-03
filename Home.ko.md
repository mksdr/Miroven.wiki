# Miroven Wiki

[English](Home) · **한국어**

[mksdr/Miroven](https://github.com/mksdr/Miroven)에 통합하는 기술 문서입니다. Wiki를 특정 제품 릴리스에 고정하지 않고 클라이언트와 Miroven-API 소스의 동작·호환 계약을 설명합니다. 클라이언트·API·홈페이지 릴리스는 독립적으로 관리합니다.

## 문서 범위

현재 패키지·도구 버전은 각 저장소의 manifest·lockfile에서, 빌드 런타임은 Dockerfile·CI 워크플로에서 확인합니다. 배포에는 호환성을 확인한 클라이언트/API 태그 또는 커밋 SHA를 선택하고 정확한 소스와 검증 결과를 기록합니다. 패키지 버전만으로 소스 시점을 식별하지 않습니다.

기능 문서는 구현 동작을 설명하며 보안 인증이나 새 테스트 결과를 의미하지 않습니다. API 경로·IndexedDB·암호화·복구·백업 형식 버전은 호환성 식별자이므로 명시적으로 유지합니다. [암호화 형식](Cryptographic-Format.ko)과 [동기화 계약](API-Sync-Protocol.ko)을 참고하세요.

## 클라이언트 문서

- [클라이언트 개발](Client-Development.ko)
- [자체 호스팅](Self-Hosting.ko)
- [PWA·오프라인·업데이트](PWA-and-Updates.ko)
- [클라이언트 성능 측정](Client-Performance.ko)
- [아키텍처](Architecture.ko)
- [암호화 형식](Cryptographic-Format.ko)
- [사진 처리](Image-Processing.ko)
- [보안 경계](Security-Model.ko)
- [제품 원칙](Product-Principles.ko)
- [의존성 라이선스](Dependency-Licenses.ko)
- [계정과 동기화](Account-and-Sync.ko)
- [백업과 복구](Backup-and-Restore.ko)
- [기록 인용](Entry-Quotes.ko)
- [프로필 문서](Profile-Document.ko)

## API 문서

- [API 개발](API-Development.ko)
- [API 배포](API-Deployment.ko)
- [인증·보안](API-Authentication.ko)
- [동기화 계약](API-Sync-Protocol.ko)
- [운영·복구](API-Operations.ko)
- [검증 범위·공개 전 점검](API-Validation.ko)

## 다른 구성요소

Miroven-API는 선택적 인증·암호문 동기화·파일 저장을 담당하며 위 API 문서에서 안내합니다. Miroven-Web은 제품 소개·도움말·서비스 정책을 담당하며 홈페이지 보완과 문서 이전은 별도 작업으로 진행합니다.

홈페이지의 사용자 도움말은 별도 작업으로 준비합니다. 실행한 앱의 /guide에서 영어·한국어 안내를 계속 제공합니다. 기여와 취약점 신고는 저장소의 [기여 안내](https://github.com/mksdr/Miroven/blob/HEAD/CONTRIBUTING.md#한국어)와 [보안 안내](https://github.com/mksdr/Miroven/blob/HEAD/SECURITY.md#한국어)를 따릅니다.

## 문서 관리

영어 문서와 .ko 문서를 함께 갱신합니다. 관련 소스 계약을 연결하고 호환성 변경을 설명하며 이전 형식 정의와 마이그레이션 안내를 보존합니다. Wiki 페이지마다 제품 릴리스를 고정하는 대신 배포·검증 기록에 실제 확인한 소스 ref를 남깁니다. 제품 버전과 API 경로·암호화·백업·IndexedDB 버전을 구분합니다. 자료 이전 시 출처와 기존 라이선스 범위를 유지합니다.
