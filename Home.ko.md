# Miroven Wiki

[English](Home) · **한국어**

[Miroven](https://github.com/mksdr/Miroven)과 [Miroven-API](https://github.com/mksdr/Miroven-API)를 개발하고 운영하는 분을 위한 기술 문서입니다. 앱 사용 방법은 [사용 안내](https://miroven-app.mksdr.bid/guide)에서 한국어와 영어로 볼 수 있습니다. 클라이언트를 자체 호스팅하는 경우 운영 중인 앱 주소의 `/guide`를 여세요.

## 개발과 검증

- [클라이언트 개발](Client-Development.ko) — 의존성을 설치하고 앱을 실행한 뒤 클라이언트와 API 연동을 검증합니다.
- [API 개발](API-Development.ko) — PostgreSQL과 API를 설정하고 테스트를 실행하며 계약을 생성합니다.
- [클라이언트 성능 측정](Client-Performance.ko) — 앱 시작 성능을 측정하고 결과를 해석합니다.
- [의존성 라이선스 검증](Dependency-Licenses.ko) — 의존성, 저작권 고지, 대응 소스를 확인합니다.

## 배포와 운영

- [클라이언트 자체 호스팅](Self-Hosting.ko) — 로컬 전용 또는 API 연동 구성을 선택해 정적 클라이언트를 배포합니다.
- [API 배포](API-Deployment.ko) — API, 워커, 관련 서비스를 설정하고 시작합니다.
- [API 운영과 복구](API-Operations.ko) — 구독, 계정 삭제, DB와 파일의 백업 및 복원을 관리합니다.
- [API 검증 범위와 공개 전 점검](API-Validation.ko) — 기존 검증이 어디까지 다뤘는지 확인하고 외부 트래픽을 열기 전에 점검합니다.
- [클라이언트 백업과 복구](Backup-and-Restore.ko) — 암호화 백업의 내보내기, 복원, 호환 범위를 확인합니다.
- [클라이언트 진단](Client-Diagnostics.ko) — 진단 보고서를 해석하고 합성 데이터로 문제를 재현합니다.

## 구현과 호환성

- [아키텍처](Architecture.ko) — 코드 위치를 찾고 클라이언트와 API 사이에서 인증, 저장, 동기화가 어떻게 이루어지는지 확인합니다.
- [보안 경계](Security-Model.ko)와 [API 인증](API-Authentication.ko) — 신뢰 경계, 세션, PIN, 삭제의 동작을 확인합니다.
- [계정과 동기화](Account-and-Sync.ko) 및 [동기화 계약](API-Sync-Protocol.ko) — 클라이언트 동작과 API 계약을 확인합니다.
- [암호화 형식](Cryptographic-Format.ko) — 저장 형식, 버전 식별자, 마이그레이션을 확인합니다.
- [PWA·오프라인·업데이트](PWA-and-Updates.ko)와 [사진 처리](Image-Processing.ko) — 캐시 범위와 기기에서 사진을 변환하는 과정을 확인합니다.
- [기록 인용](Entry-Quotes.ko)과 [프로필 문서](Profile-Document.ko) — 각 기능이 사용하는 데이터 계약을 확인합니다.
- [제품과 호환성 원칙](Product-Principles.ko) — 설계 제약과 호환성 정책을 확인합니다.

## 문서 범위

Miroven-API는 선택적 인증, 암호화 동기화, 파일 저장을 담당합니다. Miroven-Web은 제품 소개, 도움말, 서비스 정책을 제공합니다. 클라이언트, API, 홈페이지는 각각 릴리스합니다. 이 Wiki는 클라이언트와 API 소스를 기준으로 관리합니다.

현재 패키지와 도구 버전은 매니페스트와 잠금 파일에서, 빌드 런타임은 Dockerfile과 CI 워크플로에서 확인합니다. 배포할 때는 호환되는 클라이언트와 API를 선택하고 정확한 커밋 또는 태그와 검증 결과를 기록하세요. API 경로, IndexedDB, 암호화, 복구, 백업의 버전 식별자는 각각 따로 관리합니다.

## 문서 관리

영어 문서와 대응하는 `.ko` 문서를 함께 갱신하세요. 동작을 바꿔 설명할 때는 소스 근거를 연결하고, 이전 형식 정의와 마이그레이션 안내를 보존하세요. 내용을 옮길 때는 출처와 라이선스 조건을 유지하세요. 검증에서 확인한 범위와 남은 한계를 함께 설명하세요.

저장소의 [기여 안내](https://github.com/mksdr/Miroven/blob/HEAD/CONTRIBUTING.md#한국어)와 [비공개 취약점 신고 안내](https://github.com/mksdr/Miroven/blob/HEAD/SECURITY.md#한국어)를 참고하세요.
