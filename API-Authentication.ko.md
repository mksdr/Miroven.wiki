# 인증·보안 설계

[English](API-Authentication) · **한국어**

Miroven-API **0.1.0** 기준입니다. 클라이언트 v1.1.0과 독립적으로 버전을 관리합니다.


현재 인증·보안 계약. 독립 보안 감사는 미완료다.

## 신뢰 경계

API는 이메일 계정을 인증하고 소유자별 암호문 접근을 통제한다. 금고 해제와 기록의 암호화·복호화는 클라이언트가 담당한다. 서버의 로그인 코드 또는 이메일 계정 접근권만으로 기존 금고를 복구할 수 없다.

프로필의 이름·Bio·표시용 ID·이미지도 동일한 금고로 암호화한다. 서버는 계정별 예약 ID와 revision·암호문 크기·변경 시각을 알 수 있지만 내용을 검증하거나 복호화하지 않는다. 이미지 100×100px와 필드 제한은 클라이언트가 저장·수신 시 검증하며, 서버는 암호문 크기와 파일 연결 금지·계정 소유권을 검사한다. 표시용 ID는 인증 식별자나 공개 고유 사용자명이 아니다.

현재 클라이언트의 복구 키 봉투 규격을 유지한다. AES-GCM으로 감싼 48-byte 금고 키, 12-byte nonce, 16-byte recovery salt를 canonical base64로 전송한다. `recovery_format=base32-hkdf-sha256-v1`, `crypto_version=1`, `key_version=1`만 허용한다. API는 암호문 형식과 길이만 검사하며 키 내용을 알 수 없다.

## 이메일 코드

1. `/api/v1/auth/code/request`에 이메일을 제출한다. 이메일은 검증 후 소문자로 정규화한다. 대소문자를 구분하는 이메일 local part는 별개 계정으로 지원하지 않는다.
2. DB에 HMAC-SHA-256 검증값을 저장하고, 이메일·코드는 암호화한 메일 작업 payload로 저장한다. 코드 원문은 로그에 출력하지 않는다.
3. 작업 프로세스는 SMTP로 코드를 전송하고 payload를 제거한다. 코드·작업의 기본 유효기간은 10분이다.
4. 검증 성공 시 코드를 소비하고 사용자·세션을 생성한다. 잘못된 코드 시도도 별도로 commit해 횟수 제한을 우회할 수 없게 한다.

기본 한도는 코드당 5회 검증, 이메일당 시간당 5회 요청, IP당 시간당 30회 요청, 재발송 간격 60초다. 검증 endpoint에는 IP당 시간당 150회 한도가 있다. 요청 횟수는 PostgreSQL의 원자적 upsert로 공유하고, 이메일 단위 transaction advisory lock으로 재발송과 검증을 직렬화한다.

요청 제한 또는 재발송 대기 중에도 같은 202 응답을 반환한다. 코드를 발송하지 않았는지 또는 기존 계정이 있는지를 응답으로 구분하지 않는다. 검증 실패는 같은 401 오류로 처리한다. 제한은 UTC 고정 시간 창 기준이며 시간 경계의 burst는 허용될 수 있다.

## 세션과 CSRF

- 세션 토큰은 CSPRNG 32 bytes에서 생성한다. DB에는 HMAC 검증값만 저장한다. 기본 만료는 30일이며 sliding refresh는 없다.
- 쿠키는 HttpOnly, SameSite=Lax, Path=/다. HTTPS origin에서는 Secure를 적용한다. 개발용 HTTP origin에서만 Secure를 생략한다.
- 모든 상태 변경 API는 `Origin`이 `MIROVEN_PUBLIC_ORIGIN`과 정확히 일치해야 한다. 로그인 성공 또는 `/auth/session` 조회로 받은 `csrf_token`을 인증된 상태 변경 요청의 `X-CSRF-Token`에 전달한다.
- CSRF 토큰은 세션 토큰에서 별도 purpose의 HMAC으로 파생한다. 브라우저 새로고침이나 여러 탭에서 세션 조회가 다른 탭의 토큰을 무효화하지 않는다.
- credential CORS는 `MIROVEN_PUBLIC_ORIGIN`의 앱 origin 하나에만 허용한다. API 호스트·Secure 쿠키 기준은 `MIROVEN_API_ORIGIN`이며 생략 시 기존 동일 origin 구성을 유지한다. 홈페이지·Pages preview는 허용하지 않는다. 분리 배포는 같은 site의 두 HTTPS 서브도메인을 사용하고 API host-only SameSite=Lax 쿠키를 유지한다. 브라우저가 아닌 클라이언트도 Origin과 CSRF 계약을 따라야 한다. 상세 배치는 [배포](API-Deployment.ko)를 따른다.
- 인증 작업은 사용자 row lock을 기준으로 직렬화하고 최신 세션 폐기 상태를 재확인한다. 로그아웃·전체 로그아웃 후 해당 세션은 다음 요청에서 거부된다.

## 금고 갱신

금고 최초 등록은 `expected_version=0`을 요구한다. 갱신 시에는 조회한 `version`을 전달하고, 성공 시 1 증가한다. 다른 기기가 먼저 갱신하면 409 `vault_conflict`를 반환한다. 소유자는 세션에서 결정하며 body의 `user_id`는 허용하지 않는다.

## 작업 내구성과 보존

메일 작업은 API 트랜잭션 안에서 생성한다. 작업 프로세스는 `FOR UPDATE SKIP LOCKED`로 작업을 가져와 전송 결과를 commit한다. 프로세스가 종료되면 잠금이 풀려 다른 작업 프로세스가 재시도한다. SMTP 전송 성공 직후 DB commit 이전에 종료되면 같은 코드 메일이 중복 도착할 수 있다. 코드는 한 번만 사용할 수 있다.

메일 실패 시 최대 5회까지 지연 재시도한다. 만료·소비·시도 한도 초과 코드는 보내지 않는다. 완료·최종 실패·손상된 작업의 payload는 제거한다. 코드·메일 작업·rate window는 만료 후 하루가 지난 데이터를 매시간 정리한다. 세션도 만료 후 하루가 지나면 정리한다.

`MIROVEN_SECRET_KEY`를 바꾸면 기존 세션과 코드 검증, 대기 중인 메일 복호화가 무효화된다. 키는 API와 모든 작업 프로세스에서 동일해야 한다. 로컬 금고 복호화 키와는 별개다.

## 배포 조건

- production 설정은 개발용 secret, HTTP origin, 개발 DB 비밀번호를 거부한다. SMTP 계정 인증을 사용하는 production은 STARTTLS를 요구한다.
- `compose.yaml`은 개발용이다. 운영 통합 구성은 `compose.production.yaml`, API 전용 배포 구성은 `compose.truenas.yaml`이다. HTTPS reverse proxy·원본 IP 처리·백업 복구·계정 삭제의 로컬 검증은 완료했으며 실제 공개 환경은 추후 검증한다.
- Uvicorn은 기본 예제에서 proxy header를 신뢰하지 않는다. 실제 reverse proxy를 추가할 때 신뢰 범위를 명시하지 않으면 원본 IP 기반 요청 제한이 올바르게 동작하지 않는다.
- 일반 JSON body는 64 KiB, 동기화 push는 128 KiB로 제한한다. 파일은 별도 스트리밍 경로에서 기본 4 MiB 상한과 30초 전송 제한을 적용한다. 상세한 세션 재확인·파일 보존 계약은 [동기화 API](API-Sync-Protocol.ko)를 따른다.
- 예외 응답과 검증 오류는 입력값·SQL·비밀정보를 노출하지 않는다. 요청 ID는 서버가 생성한다. 운영 로그 수집 시에도 이메일·코드·세션 쿠키·암호화 전 데이터의 기록을 금지한다.
- AGPL 배포 시 실행 버전의 소스 접근 경로를 사용자에게 제공해야 한다. 공개 저장소 URL과 이미지 provenance는 저장소 공개·배포 단계에서 연결한다.

## 브라우저 계정 전환 방어

클라이언트는 인증된 금고·동기화 요청에 `X-Miroven-User-ID`를 보낸다. 서버는 세션의 소유자를 권한 근거로 사용하고 힌트와 다르면 409 `auth_scope_changed`로 거절한다. 다른 탭에서 쿠키 계정이 바뀐 후 이전 탭의 금고가 새 계정으로 전송되는 경쟁을 막기 위한 추가 검사다. 이 헤더만으로 인증하거나 소유자를 선택하지 않는다. 클라이언트는 별도로 API URL·사용자 ID를 IndexedDB의 로컬 금고에 바인딩한다.
