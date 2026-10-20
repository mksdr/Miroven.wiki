# 배포와 자체 호스팅

[English](API-Deployment) · **한국어**

Miroven-API **0.1.0** 기준입니다. 클라이언트 v1.1.0과 독립적으로 버전을 관리합니다.


소스 수정 없이 환경 변수·Compose 설정으로 도메인·DB·SMTP·저장소·한도를 바꿀 수 있다.
비밀값과 실제 env는 공개하지 않는다. 명령은 별도 표시가 없으면 API 작업 폴더에서 실행한다.

## 구성 선택

| 구성 | Compose | env 예제 |
| --- | --- | --- |
| 동일 origin 웹·API | `compose.production.yaml` | `.env.production.example` |
| API 전용 호스트, 웹은 별도 정적 호스팅 | `compose.api.yaml` | `.env.api.example` |

각 운영 Compose는 단독 파일이다. 원하는 예제를 `.env.production`으로 복사하고 난수
DB 비밀번호·SECRET_KEY, SMTP, 고유 이미지 tag/digest를 설정한다. DB URL 비밀번호도 맞춘다.
`MIROVEN_DOMAIN`은 Caddy의 API/통합 호스트, `MIROVEN_PUBLIC_ORIGIN`은 **앱 origin**,
`MIROVEN_API_ORIGIN`은 **API origin**이며 생략 시 앱 origin을 사용한다.
같은 origin 또는 같은 site의 HTTPS 서브도메인 구성을 사용한다. 서로 다른 site의 쿠키 인증은 지원하지 않는다.
홈페이지·미리보기·임의 origin에 credential CORS를 열지 않는다. [인증 경계](API-Authentication.ko) 참조.

## 서버 설치

1. `docker build -t miroven-api:0.1.0 .`로 API 이미지를 준비하고 배포 호스트로 전달한다.
   통합 구성은 형제 Miroven에서 `docker build -t miroven-web:1.1.0 --build-arg NEXT_PUBLIC_APP_URL=https://journal.example.com --build-arg NEXT_PUBLIC_MIROVEN_API_URL=/api/v1 --build-arg NEXT_PUBLIC_WEBSITE_URL=https://www.example.com .`로 웹 이미지를 만든다.
   위 태그는 직접 만드는 이미지의 예시이며 공개 레지스트리 이미지를 뜻하지 않는다. API env 예제의 앱 태그는 0.1.0이므로 `MIROVEN_WEB_IMAGE`에 실제 빌드한 1.1.0 태그/digest를 명시한다. API 자체 버전은 0.1.0을 유지한다.
2. NAS의 영속 volume 저장 풀·디스크 여유·재부팅 자동 시작과 80/443 점유를 확인한다.
   TrueNAS 관리 UI와 충돌하면 서비스 IP·포트를 분리한다. DB와 blob은 함께 백업한다.
3. DNS·외부 80/443을 Caddy로 연결한다. API/DB 포트는 직접 공개하지 않는다.
   예제는 Caddy 직접 TLS 구성이다. 별도 proxy/Tunnel 사용 시 ingress와 신뢰 proxy를 조정하고
   위조 X-Forwarded-For가 IP 제한을 우회하지 않는지 검증한다(TrueNAS 25.10 Custom App + Cloudflare Tunnel 구성은 `deploy/truenas/manage.py`와 `deploy/truenas/*.env.example`을 지원한다). API 응답은 CDN에 캐시하지 않는다.

```sh
# API 전용 예시. 통합 배포는 -f 파일명을 compose.production.yaml로 변경한다.
docker compose --env-file .env.production -f compose.api.yaml config --quiet
docker compose --env-file .env.production -f compose.api.yaml up -d --wait --wait-timeout 180
docker compose --env-file .env.production -f compose.api.yaml exec api python scripts/check_integrity.py
```

외부에는 `/api/*`만 전달하고 readiness는 내부에서 검사한다. 실제 env는 소유자만 읽도록 제한한다.
백업·삭제 원장·복원·업그레이드는 [운영 절차](API-Operations.ko)를 따른다.
S3는 `.env.example`과 [저장소 계약](API-Sync-Protocol.ko)의 권한·검증 범위를 먼저 확인한다.

## 정적 앱 설정

Miroven의 `web/`에서 아래 **공개 빌드 변수**를 설정하고 `npm run build`를 실행한다.
결과 `out/`을 정적 호스팅한다. 변경 후 반드시 재빌드한다.

```dotenv
NEXT_PUBLIC_APP_URL=https://journal.example.com
NEXT_PUBLIC_MIROVEN_API_URL=https://api.example.com/api/v1
NEXT_PUBLIC_WEBSITE_URL=https://www.example.com
```

API URL이 비어 있으면 로컬 전용, `/api/v1`이면 같은 origin이다. 앱 주소는 canonical·OG·sitemap·robots, 홈페이지 주소는 소개·약관·개인정보 링크에 반영된다.
이 안내 페이지는 Miroven-Web에서 제공하며 앱에는 포함하지 않는다. 생략 시 공식 주소가 기본값이다.
Docker 빌드도 같은 이름의 `--build-arg` 세 개를 지원한다. 실행 후 컨테이너 env만 바꿔서는 정적 JS가 바뀌지 않는다.
`out/_headers`의 CSP와 SW/보안 헤더를 실제 호스트에도 적용한다. 앱/API origin이 바뀌면
IndexedDB가 자동 이동하지 않으므로 기존 주소에서 암호화 백업을 내보내 새 주소에서 복구한다.
운영자의 정책·연락처·제공업체 설명도 실제 운영에 맞춰 검토한다. 다중 사진 클라이언트 배포 전에 서버 migration `0004_attachments`를 적용한다.

## 공개 전 검증과 측정

[검증 범위와 공개 전 점검](API-Validation.ko)을 따른다. 구 서비스 자원·키 폐기는 대상과 환경을 확인한 별도 운영 작업이며 이번 문서 이전에 포함하지 않는다.

기본 부하는 `uv run python scripts/benchmark.py --base-url http://localhost:8000`으로 재현한다.
인증된 usage 측정은 테스트 쿠키를 `MIROVEN_BENCH_SESSION` 환경 변수로만 전달한다.
기본 100회·동시 4개, 최대 10,000회·동시 32개이며 warm-up 뒤 p50/p95/max·상태·오류를 기록한다.
`--output`은 새 파일만 허용한다. NAS 자원·전체 sync·사진·worker·월별 운영비는 배포 후 별도 측정한다.
