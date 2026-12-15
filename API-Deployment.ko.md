# 배포와 자체 호스팅

[English](API-Deployment) · **한국어**

Miroven-API의 동작과 운영 계약을 설명합니다. API와 클라이언트는 독립적으로 릴리스합니다.

소스 수정 없이 환경 변수·Compose 설정으로 도메인·DB·SMTP·저장소·한도를 바꿀 수 있습니다.
비밀값과 실제 env는 공개하지 않습니다. 명령은 별도 표시가 없으면 API 작업 폴더에서 실행합니다.

## 구성 선택

| 구성 | Compose | env 예제 |
| --- | --- | --- |
| 동일 origin 웹·API | `compose.production.yaml` | `.env.production.example` |
| API 전용 호스트, 웹은 별도 정적 호스팅 | `compose.api.yaml` | `.env.api.example` |

각 운영 Compose는 단독 파일입니다. 원하는 예제를 `.env.production`으로 복사하고 난수
DB 비밀번호·SECRET_KEY, SMTP, 고유 이미지 tag/digest를 설정합니다. DB URL 비밀번호도 맞춥니다.
`MIROVEN_DOMAIN`은 Caddy의 API/통합 호스트, `MIROVEN_PUBLIC_ORIGIN`은 **앱 origin**,
`MIROVEN_API_ORIGIN`은 **API origin**이며 생략 시 앱 origin을 사용합니다.
같은 origin 또는 같은 site의 HTTPS 서브도메인 구성을 사용합니다. 서로 다른 site의 쿠키 인증은 지원하지 않습니다.
홈페이지·미리보기·임의 origin에 credential CORS를 열지 않습니다. [인증 경계](API-Authentication.ko) 참조.

## 서버 설치

가입 정책의 기본값은 배포본의 `app/email/domains.json`에 있습니다. `DEFAULT` 그룹은 영어, `KR`은 한국어, `JP`는 일본어로 메일을 보냅니다.
`MIROVEN_EMAIL_DOMAINS_DEFAULT`, `MIROVEN_EMAIL_DOMAINS_KR`, `MIROVEN_EMAIL_DOMAINS_JP`는
각 그룹 전체를 대체합니다. 모든 API 인스턴스에 같은 설정을 적용하고 변경 후 재시작합니다.
개발용 `example.com` 재정의는 운영에 복사하지 않습니다. 새 관리자 계정도 가입 허용 도메인이어야 하며
관리자 목록은 가입 제한을 우회하지 않습니다. 기존 계정의 접근은 유지합니다. worker를 API보다 먼저
업데이트하면 새 언어 필드가 있는 작업을 번역해서 발송합니다. 구형 worker도 새 작업을 처리할 수 있지만
영어로 발송합니다. 이번 정책·번역 변경에는 DB 마이그레이션이 없습니다.
구형 API는 가입 정책을 검사하지 않으므로 제한에 의존하기 전에 모든 API 인스턴스를 업데이트합니다.

1. API·클라이언트의 호환성을 확인한 태그 또는 전체 커밋 SHA를 선택하고 둘 다 기록합니다. API 작업 폴더에서 `docker build -t miroven-api:local .`로 예제 이미지를 준비합니다.
   통합 구성은 선택한 형제 Miroven 소스에서 `docker build -t miroven-web:local --build-arg NEXT_PUBLIC_APP_URL=https://journal.example.com --build-arg NEXT_PUBLIC_MIROVEN_API_URL=/api/v1 --build-arg NEXT_PUBLIC_WEBSITE_URL=https://www.example.com .`로 웹 이미지를 만듭니다.
   env 템플릿의 이미지 예시를 실제 빌드한 이미지·digest로 바꾸고 `MIROVEN_API_IMAGE`·`MIROVEN_WEB_IMAGE`를 모두 설정합니다. 예시가 호환되는 두 소스를 자동 선택하지는 않습니다. `:local`은 공개 레지스트리 이미지가 아닌 로컬 빌드 예시이며 운영 배포에는 불변 digest 또는 운영자가 관리하는 버전 태그를 기록·사용합니다. 이미지는 필요에 따라 배포 호스트로 전달합니다.
2. NAS의 영속 volume 저장 풀·디스크 여유·재부팅 자동 시작과 80/443 점유를 확인합니다.
   TrueNAS 관리 UI와 충돌하면 서비스 IP·포트를 분리합니다. DB와 blob은 함께 백업합니다.
3. DNS·외부 80/443을 Caddy로 연결합니다. API/DB 포트는 직접 공개하지 않습니다.
   예제는 Caddy 직접 TLS 구성입니다. 별도 proxy/Tunnel 사용 시 ingress와 신뢰 proxy를 조정하고
   전달된 IP 정보를 API가 신뢰할 범위를 확인하고 IP별 제한을 검증하세요. TrueNAS 25.10의 Custom App과 Cloudflare Tunnel을 함께 사용한다면 `deploy/truenas/manage.py`와 `deploy/truenas/*.env.example`을 참고하세요. API 응답은 CDN에 캐시하지 않습니다.

```sh
# API 전용 예시. 통합 배포는 -f 파일명을 compose.production.yaml로 변경한다.
docker compose --env-file .env.production -f compose.api.yaml config --quiet
docker compose --env-file .env.production -f compose.api.yaml up -d --wait --wait-timeout 180
docker compose --env-file .env.production -f compose.api.yaml exec api python scripts/check_integrity.py
```

외부에는 `/api/*`만 전달하고 readiness는 내부에서 검사합니다. 실제 env는 소유자만 읽도록 제한합니다.
백업·삭제 원장·복원·업그레이드는 [운영 절차](API-Operations.ko)를 따릅니다.
S3는 `.env.example`과 [저장소 계약](API-Sync-Protocol.ko)의 권한·검증 범위를 먼저 확인합니다.

## TrueNAS 설치 비밀값과 CodeQL 검토

`deploy/truenas/manage.py init`은 dataset 루트와 `secrets/`를 root 소유, `0700`으로 만듭니다.
생성한 `db.env`·`api.env`는 root 소유 `0600`이며, 대화형으로 입력한 Cloudflare Tunnel 토큰은
`secrets/tunnel-token`에 UID/GID `65532:65532`, `0400`으로 저장합니다. 비밀 파일은 생성 시점부터
접근 권한을 제한하고 독점 생성하며, 인증정보를 쓰기 **전에** 파일 디스크립터의 소유권과 최종 권한을
설정합니다. 기존 인증정보는 보존합니다. 메타데이터 설정 실패 시 비밀 내용을 쓰지 않으며, 남은 빈 파일은
재시도 전에 비공개로 확인합니다. 이 권한 보장은 Linux/TrueNAS 기준이며 Windows ACL 검증을 뜻하지 않습니다.

Preflight는 `REPLACE` placeholder를 거부합니다. origin·SMTP 호스트·발신자/사용자 메일 주소·관리자
이메일 목록은 실제 호스트를 파싱한 뒤 `example.com` 또는 그 하위 도메인인지 검사하며 대소문자와
끝의 DNS 점을 정규화합니다. `myexample.com` 같은 다른 도메인이나 비밀번호·메일 주소의 local part·표시 이름
안에 나타나는 문자열은 허용합니다. 이는 템플릿 검사이며 별도의 HTTPS origin 검사는 계속 적용합니다.

토큰 생성 경로의 CodeQL `py/clear-text-storage-sensitive-data` 지적은 의도된 복구 가능한 인증정보
저장에 해당합니다. Cloudflared의 [`--token-file` 인터페이스](https://developers.cloudflare.com/tunnel/reference/run-parameters/#token-file)는
원래 토큰을 요구하므로 별도 비밀 전달 구조 없이 해시나 애플리케이션 암호화를 적용하면 시작할 수 없습니다.
Compose 템플릿은 해당 파일만 cloudflared에 읽기 전용으로 마운트하고 경로를 전달하므로 토큰은 명령 인자나
배포 JSON에 들어가지 않습니다. 설치기는 토큰을 출력하지 않습니다.

이는 **암호화 저장이나 오탐 주장이 아닌 의도된 사용·잔여 위험 수용 예외**다. 배포 통제를 검토한 관리자는
운영 토큰 생성 경로의 해당 경고만 **Won't fix**로 처리하며 다음 근거를 남길 수 있습니다.
“cloudflared가 복구 가능한 토큰 파일을 요구합니다. 독점 생성, 쓰기 전 권한 설정, UID 65532/0400,
root 전용 상위 디렉터리, 컨테이너 읽기 전용 마운트, 설치기 출력 제외로 접근을 제한합니다.
호스트 관리자와 오프라인 dataset/백업을 읽을 수 있는 주체는 여전히 신뢰 대상입니다.”
실제 테스트 코드가 아닌 이 경로를 **Used in tests**로 처리하지 않습니다. 쿼리를 끄거나 배포 스크립트 전체를
검사에서 제외하지 않습니다. 코드 변경은 경고를 자동 해제하지 않으며 CodeQL 재실행은 별도로 필요합니다.
오프라인 저장장치 접근에 대한 보호가 필요하면 dataset과 백업 암호화를 적용합니다.

## 정적 앱 설정

Miroven의 `web/`에서 아래 **공개 빌드 변수**를 설정하고 `npm run build`를 실행합니다.
결과 `out/`을 정적 호스팅합니다. 변경 후 반드시 재빌드합니다.

```dotenv
NEXT_PUBLIC_APP_URL=https://journal.example.com
NEXT_PUBLIC_MIROVEN_API_URL=https://api.example.com/api/v1
NEXT_PUBLIC_WEBSITE_URL=https://www.example.com
```

API URL이 비어 있으면 로컬 전용, `/api/v1`이면 같은 origin입니다. 앱 주소는 canonical·OG·sitemap·robots, 홈페이지 주소는 소개·약관·개인정보 링크에 반영됩니다.
이 안내 페이지는 Miroven-Web에서 제공하며 앱에는 포함하지 않습니다. 생략 시 공식 주소가 기본값입니다.
Docker 빌드도 같은 이름의 `--build-arg` 세 개를 지원합니다. 실행 후 컨테이너 env만 바꿔서는 정적 JS가 바뀌지 않습니다.
`out/_headers`의 CSP와 SW/보안 헤더를 실제 호스트에도 적용합니다. 앱/API origin이 바뀌면
IndexedDB가 자동 이동하지 않으므로 기존 주소에서 암호화 백업을 내보내 새 주소에서 복구합니다.
운영자의 정책·연락처·제공업체 설명도 실제 운영에 맞춰 검토합니다. 현재 API는 트래픽을 열기 전에 Alembic `head` 전체를 적용합니다. 제공 Compose의 migrate 서비스가 이를 자동 실행합니다. 다중 사진은 `0004_attachments`부터 지원합니다. 현재 head에는 계정 한도 조회용 `0005_subscriptions`와 동기화 DB 사용량 집계용 `0006_sync_budgets`도 포함됩니다.

제공 Caddy 설정을 참고해 `/api/*`, 선택적 관리자 화면 `/admin`, 관리자 번들 `/admin/assets/*`를 API로 전달합니다. 관리자 화면과 번들은 API origin에서 제공합니다. 프록시는 API가 지정한 캐시 정책을 유지합니다. HTML과 JSON 응답에는 `no-store`를, 해시가 포함된 JS·CSS 번들에는 브라우저 전용 불변 캐시를, 번들 라이선스 고지에는 `no-cache`를 적용합니다. readiness는 내부에서 확인합니다.

## 공개 전 검증과 측정

[검증 범위와 공개 전 점검](API-Validation.ko)을 따릅니다. 이전 서비스의 자원과 키를 정리하기 전에 [공개 전 점검](API-Validation.ko#외부-트래픽-연결-전)의 서비스 전환 절차를 확인하세요.

기본 부하는 `uv run python scripts/benchmark.py --base-url http://localhost:8000`으로 재현합니다.
인증된 usage 측정은 테스트 쿠키를 `MIROVEN_BENCH_SESSION` 환경 변수로만 전달합니다.
기본 100회·동시 4개, 최대 10,000회·동시 32개이며 warm-up 뒤 p50/p95/max·상태·오류를 기록합니다.
`--output`은 새 파일만 허용합니다. NAS 자원·전체 sync·사진·worker·월별 운영비는 배포 후 별도 측정합니다.
