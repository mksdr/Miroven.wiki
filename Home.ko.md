# Miroven Wiki

[English](Home) · **한국어**

[mksdr/Miroven](https://github.com/mksdr/Miroven)에 통합하는 기술 문서입니다. 문서는 클라이언트 **v1.2.0**과 API **0.1.0**을 다룹니다. 홈페이지의 버전은 별도입니다.

## v1.2.0 기준

클라이언트 릴리스 기준은 [v1.2.0 태그](https://github.com/mksdr/Miroven/tree/v1.2.0)의 커밋 `585d428e051eb71fbfac581731381fad1c59d31e`입니다. `package.json`의 버전만으로 릴리스 시점을 식별할 수는 없으며, `main`에는 같은 패키지 버전의 후속 변경이 포함될 수 있습니다.

- 조작 가능한 화면을 그리기 전에 초기 사용 안내와 iOS 저장소 안내를 결정합니다. 로컬 작성은 계정 인증을 기다리지 않으며, 인용·수정 동작은 저장 후속 작업이 끝날 때까지 비활성화합니다.
- 계정 화면에 API가 제공하는 가입 도메인·제한을 표시하며 정책 조회가 불가능하면 일반 안내를 유지합니다. 기존 계정의 로그인은 유지하고 실제 가입 정책은 API에서 검사합니다.
- CI·Docker는 Node.js 24.22.1과 Node 24 타입 선언을 사용하며 개발 최소 버전은 Node.js 22.13입니다. 일부 흐름은 Chromium·Firefox·iPhone 에뮬레이션 WebKit으로 검사합니다.
- API는 **0.1.0**을 유지합니다. IndexedDB **4**, 로컬 기록 암호화 **3**, 동기화 암호화 **1**, 복구 형식 `base32-hkdf-sha256-v1`, 암호화 백업 **1**의 계약도 유지하며 이번 클라이언트 릴리스로 새 데이터 형식 마이그레이션이 필요하지 않습니다.

릴리스 이후의 CI·의존성 관리는 [클라이언트 개발](Client-Development.ko)에서 별도로 표시합니다. 기능 문서는 릴리스 동작을 설명하며 운영 준비 완료나 새로운 테스트 실행을 보증하지 않습니다.

## 클라이언트 문서

- [클라이언트 개발](Client-Development.ko)
- [자체 호스팅](Self-Hosting.ko)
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

영어 문서와 .ko 문서를 함께 갱신합니다. 계약 변경에는 해당 구성요소 버전을 표시하고 이전 형식 정의와 마이그레이션 설명을 보존합니다. 제품 버전과 API 경로·암호화·백업·IndexedDB 버전을 구분합니다. 자료 이전 시 출처와 기존 라이선스 범위를 유지합니다.
