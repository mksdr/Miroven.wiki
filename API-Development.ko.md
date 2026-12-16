# API 개발

[English](API-Development) · **한국어**

API와 클라이언트는 독립적으로 릴리스합니다. 명령은 별도 표시가 없으면 API 작업 폴더에서 실행합니다. Python 3.12·PostgreSQL·SMTP와 계약 도구용 Node.js 26.x 및 해당 버전에 동봉된 npm이 필요하며 컨테이너 개발에는 Docker Compose Linux 엔진을 사용합니다.

루트 `.nvmrc`는 Node.js 26을 선택하고 `package.json`은 `>=26 <27` 지원 범위를 선언합니다. CI는 `.nvmrc`를 읽고 `check-latest: true`로 사용 가능한 최신 26.x 릴리스를 선택합니다. nvm을 사용한다면 계약 도구를 설치하기 전에 API 작업 폴더에서 다음을 실행합니다.

```sh
nvm install
nvm use
node --version
npm --version
```

Node 버전이 `v26.x.y`인지 확인하고 해당 릴리스에 동봉된 npm을 사용합니다. Node.js는 개발용 계약 도구에만 필요하며 API/worker 운영 이미지는 Python을 사용합니다.

## 개발 스택

`.env`가 없을 때만 `.env.example`을 복사한 뒤 실행합니다.

```sh
docker compose up -d --build --wait
```

API `http://localhost:8000`, 대화형 명세 `/docs`, Mailpit `http://localhost:8025`입니다. 마이그레이션 후 API/worker가 시작합니다. `docker compose down`은 볼륨을 보존합니다. 기본 Compose와 Mailpit은 개발 전용입니다.

클라이언트도 실행하려면 형제 폴더에 `Miroven/`을 두고 다음 명령을 실행합니다.

```sh
docker compose -f compose.yaml -f compose.web.yaml up -d --build --wait
```

앱은 `http://localhost:8080`입니다. 브라우저 통합 검증은 [클라이언트 개발](Client-Development.ko)을 따릅니다.

## PostgreSQL: Compose와 호스트 임시 인스턴스

개발 Compose와 새로 생성하는 호스트 로컬 설정은 합성 계정용으로 DEFAULT 가입 그룹에
`example.com`을 명시합니다. 기존 `.env`는 보존하므로 호스트 로컬 검증 시 개발 서버 환경에
`MIROVEN_EMAIL_DOMAINS_DEFAULT=example.com`을 명시하고 로컬 SMTP를 설정합니다.
운영에 이 재정의를 복사하지 않습니다. 테스트는 전용 테스트 설정에서 DEFAULT 그룹을 재정의합니다.

이메일 정책·번역 유지보수 방법은 API의 `app/email/README.md`에 있습니다. 영어 기준 파일
`locales/en.json`을 먼저 수정하고 `ko.json`/`ja.json`의 같은 키를 번역한 뒤
`uv run pytest tests/test_email_policy.py -q`로 문구·치환 변수·영어 대체 동작을 검사합니다.

`.env`를 구성하기 전에 DB 개발 방식을 선택합니다. 두 방식은 포트와 접속 자격 증명이 다릅니다.

| 개발 방식 | PostgreSQL 주소 | 설정 |
| --- | --- | --- |
| Compose 개발 스택 | 호스트: `127.0.0.1:5432`, API/worker 컨테이너: `db:5432` | `.env.example`은 호스트 포트 `5432`를 사용합니다. Compose는 컨테이너의 DB URL을 `db:5432`로 덮어씁니다. |
| 호스트 임시 PostgreSQL | `127.0.0.1:55432` | `scripts/bootstrap_local.py`가 임의로 생성한 자격 증명으로 `.env`와 `.runtime/pg-password`를 만듭니다. 기존 설정은 보존하며 PostgreSQL 자체를 시작하지는 않습니다. |

임시 인스턴스 방식은 `.env`를 만들기 전에 `uv run python scripts/bootstrap_local.py`를 실행하고, 사용자 `miroven`과 `.runtime/pg-password`에 저장된 비밀번호로 `127.0.0.1:55432`에서 임시 PostgreSQL 인스턴스를 별도로 시작합니다. DB가 실행되면 다음을 실행합니다.

```sh
uv run python scripts/prepare_local_db.py
uv run python scripts/test_local_postgres.py
```

`prepare_local_db.py`는 `miroven`과 `miroven_test` DB가 없으면 생성합니다. `test_local_postgres.py`는 같은 인스턴스의 `miroven_test`를 `TEST_DATABASE_URL`로 설정하여 pytest를 실행합니다. 두 도우미는 DB URL이 `127.0.0.1:55432`가 아니면 거부하므로, 포트 `5432`의 Compose DB에서는 그대로 사용할 수 없습니다. Compose나 다른 인스턴스에서는 전용 `_test` DB를 만들고 호스트·포트·자격 증명이 맞는 `TEST_DATABASE_URL`을 명시적으로 설정한 뒤 `uv run pytest -q`를 직접 실행합니다. 개발 방식을 전환할 때는 기존 `.env`의 DB URL과 자격 증명을 확인합니다. bootstrap은 기존 설정을 덮어쓰지 않습니다. 호스트에서 실행할 때 SMTP도 별도로 설정합니다.

## 검증과 생성 계약

관리자 테스트를 실행하거나 호스트에서 실행 중인 API의 `/admin`을 열기 전에 API 저장소 루트에서 `npm ci`와 `npm run admin:build`를 실행합니다. 관리자 허용 목록이 설정되어 있으면 UI를 빌드하기 전까지 `/admin`은 503을 반환합니다. Svelte 검사에는 `npm run admin:check`를, 소스 변경 시 자동으로 다시 빌드하려면 `npm run admin:dev`를 사용합니다. FastAPI는 재시작 없이 새 번들을 제공합니다. Docker 이미지에는 빌드된 UI가 포함됩니다.

현재 API는 트래픽을 열기 전에 Alembic `head` 전체를 적용합니다. 제공 Compose의 migrate 서비스가 이를 자동 실행합니다. 다중 사진은 `0004_attachments`부터 지원합니다. 현재 head에는 계정 한도 조회용 `0005_subscriptions`와 동기화 DB 사용량 집계용 `0006_sync_budgets`도 포함됩니다. [구독·관리자 운영](API-Operations.ko#구독과-관리자-운영)을 함께 참고합니다.

```sh
uv sync --locked
uv run pytest -q
uv run ruff check app scripts tests migrations deploy/truenas/manage.py
uv run ruff format --check app scripts tests migrations deploy/truenas/manage.py
uv run python scripts/export_openapi.py --check
npm ci
npm run typecheck
```

DB 테스트는 테이블을 비웁니다. `TEST_DATABASE_URL`에는 이름이 **`_test`로 끝나는 전용 DB**만 설정합니다. 없으면 DB 테스트는 생략되므로 통과로 해석하면 안 됩니다. 운영 DB나 일반 개발 데이터에는 실행하지 않습니다. CI는 `.github/workflows/ci.yml`입니다.

계약 변경 시 `uv run python scripts/export_openapi.py`, `npm run generate`로 생성하고 `Miroven/web/`에서 `npm run api:generate`, `npm run api:check`로 복사·확인합니다. 정확한 요청/응답은 API 소스의 `contracts/openapi.json`이 기준이며 `contracts/api.d.ts`와 클라이언트 타입은 생성 산출물입니다.

Python 직접 실행은 `.env`에 DB/SMTP를 설정한 뒤 아래 순서로 진행합니다.

```sh
uv run alembic upgrade head
uv run python -m app.server
```

별도 터미널에서 worker를 실행합니다.

```sh
uv run python -m app.worker
```

[배포](API-Deployment.ko)·[운영](API-Operations.ko)·[검증 한계](API-Validation.ko)를 참고하고, API/클라이언트 패키지 버전과 데이터 형식 버전을 구분합니다.

## GitHub 보안 자동화

`.github/workflows/codeql.yml`은 `security-extended`로 Python, JavaScript/TypeScript 계약 도구, GitHub Actions를 검사합니다. PR, `main` push, 매주 월요일 03:47(Asia/Seoul), 수동 실행 시 동작하며 서비스 시작이나 앱 의존성 설치는 수행하지 않습니다.

`.github/dependabot.yml`은 uv(`pyproject.toml`/`uv.lock`), npm 계약 도구, GitHub Actions, Dockerfile 이미지, Docker Compose 이미지를 매주 월요일 09:00(Asia/Seoul)에 확인합니다. uv·npm·Actions의 minor/patch 업데이트는 생태계별로 묶고 major 업데이트는 분리합니다. 자동 병합은 설정하지 않습니다.

`.github/workflows/dependency-review.yml`은 PR에서 runtime·development·unknown 범위에 moderate 이상 알려진 취약점이 추가되면 실패합니다. 별도의 라이선스 허용·차단 규칙은 추가하지 않습니다. GitHub dependency graph가 `uv.lock`을 직접 해석하지 않으므로 PR의 정확한 base·head 커밋에 대해 Python 의존성 스냅샷을 제출한 뒤 검토합니다. `main` push와 수동 실행에도 현재 스냅샷을 제출합니다. npm·Actions는 GitHub의 기본 매니페스트 분석을 사용합니다. [지원 생태계](https://docs.github.com/en/code-security/reference/supply-chain-security/dependency-graph-supported-package-ecosystems)를 참고합니다.

fork·Dependabot PR의 스냅샷도 `contents: write`로 제출하기 위해 API 워크플로는 `pull_request_target`을 사용합니다. 스냅샷 작업은 GitHub Contents API로 `uv.lock`만 내려받아 UvLock detector에 전달합니다. PR 코드를 checkout하거나 패키지를 설치하거나 PR 스크립트를 실행하지 않습니다. 워크플로 수정 시 이 경계를 유지해야 합니다. 검토 작업은 `contents: read`만 사용하며 PAT나 추가 secret은 필요하지 않습니다. 스냅샷 제출 오류나 빈 검출 결과는 작업 실패로 처리합니다. detector가 실행 중 upstream Component Detection 바이너리를 내려받으므로 네트워크 접근이 필요합니다.

### Trivy 검사

API CI는 개발 의존성을 포함한 `uv.lock`·`package-lock.json`, 비밀정보, Dockerfile 설정을 검사합니다. `verify`는 기존 CI Docker 빌드를 재사용해 OS와 이미지에 설치된 애플리케이션 패키지를 검사합니다. 런타임 Dockerfile은 앱 의존성을 설치하기 전에 사용 가능한 Debian 업데이트를 적용합니다. 안정 태그에서는 정식 태그를 붙이기 전에 실제 배포 이미지의 두 digest를 검사합니다. 고정된 Trivy 바이너리는 SHA-256으로 검증하며 검사 작업에는 릴리스 쓰기 인증정보나 운영 시크릿을 전달하지 않습니다.

모든 CRITICAL과 수정판이 보고된 HIGH 취약점은 검사 실패로 처리합니다. 수정판이 없는 취약점과 예외 처리한 항목도 보고서에 남깁니다. 비밀정보와 Dockerfile 설정 위반은 원문 일부를 포함하지 않고 보고합니다. `.github/trivy-exceptions.json`의 각 예외에는 `id`, `package`, `installed_version`, `scope`, `reason`, `expires_on`(`YYYY-MM-DD`)을 입력합니다. `scope`에는 `filesystem`, `ci-image`, `linux/amd64`, `linux/arm64` 중 하나를 사용합니다. 예외는 만료일 00:00 UTC부터 적용이 종료됩니다. 예외를 검토할 때 대상 의존성과 완화 조치를 함께 확인합니다.

**Weekly Trivy scans**는 한국 시간 매주 화요일 10:20에 실행되며 기본 브랜치에서 수동으로도 실행할 수 있습니다. 갱신된 취약점 DB로 기본 브랜치 파일시스템과 최신 공개 안정 릴리스의 두 배포 digest를 검사합니다. 예약 및 수동 실행의 보고서는 `trivy-report-weekly` 아티팩트에 보관합니다. 공개 배포본이 아직 없으면 그 사실을 기록하고 파일시스템 검사를 진행합니다. 이전 릴리스를 계속 배포 중이라면 별도로 검사합니다.

GitHub에서 업로드를 허용하면 PR, 기본 브랜치 push, 주간·수동 검사 결과를 **Security → Code scanning**에서 확인할 수 있습니다. 패키지 취약점은 `CRITICAL`과 수정 버전이 있는 `HIGH`를 게시하며, 비밀정보와 Dockerfile 설정 경고도 게시합니다. 원문을 제거한 전체 JSON과 SARIF는 작업 브랜치 push, 안정 태그 실행 및 SARIF 쓰기가 제한된 PR에서도 `trivy-report-*` Actions 아티팩트로 14일간 제공됩니다. 파일시스템이나 CI 이미지 검사에 실패하면 브랜치 필수 검사인 `verify`가 실패합니다. GitHub 스케줄은 지연되거나 비활성화될 수 있으며 Trivy 탐지 범위는 지원 스캐너와 upstream 취약점 데이터에 따릅니다. [GitHub 스케줄 동작](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule) · [Trivy 취약점 검사 범위](https://trivy.dev/docs/latest/scanner/vulnerability/)

기본 브랜치에 파일을 병합하고 **Settings → Advanced Security**(또는 **Code security**)에서 dependency graph, Dependabot alerts와 security updates를 활성화합니다. CodeQL은 advanced setup을 사용하며 기존 default setup이 있다면 비활성화합니다. `pull_request_target`은 워크플로가 base 브랜치에 존재한 이후부터 실행됩니다. Security에서 스냅샷·경고와 첫 Actions 결과를 확인합니다. 병합을 차단하려면 첫 실행 후 `main` ruleset에 `Dependency Review`와 CodeQL 분석 검사를 필수로 지정하고, 경고 심각도에 따른 차단은 code scanning merge protection으로 설정합니다. CodeQL 작업 성공만으로 취약점이 없다고 판단할 수는 없습니다. 저장소 설정은 커밋된 파일과 별도로 적용해야 합니다.

## 커밋 규칙과 자동 릴리스

기여 규칙은 Conventional Commit PR 제목과 squash 병합 메시지를 사용하도록 안내합니다. [기여 안내](https://github.com/mksdr/Miroven-API/blob/main/CONTRIBUTING.md#한국어)와 [릴리스 안내](https://github.com/mksdr/Miroven-API/blob/main/.github/RELEASING.md#한국어)를 따릅니다. API와 클라이언트는 독립 버전이며 제품 버전 증가는 API 경로·통신 형식·마이그레이션을 자동 변경하지 않습니다.

Release Please의 현재 버전 상태와 최초 비교 ref는 `.release-please-manifest.json`·`release-please-config.json`에서 확인합니다. 프로젝트·패키지·lock 메타데이터, FastAPI 버전과 생성 OpenAPI info.version을 함께 갱신하고 기존 `uv sync --locked`와 exporter·타입 검사를 유지합니다. 버전만 바꾸면 요청·응답 스키마는 바뀌지 않습니다. 일반 문장형 커밋은 첫 릴리스 노트에서 수동 검토하고 초기 이력은 저장소 릴리스 안내를 참고합니다.

릴리스 PR 병합 후 저장소 범위 GitHub App 토큰으로 초안 GitHub Release와 안정 태그를 만듭니다. 태그 CI는 Trivy 파일시스템 검사가 포함된 **verify**와 **compose-smoke** 통과 후 다중 아키텍처 GHCR 후보를 빌드합니다. 공개 패키지의 후보 태그는 검사가 끝나기 전에도 내려받을 수 있습니다. 두 플랫폼 digest가 Trivy를 통과하면 동일 인덱스에 정식 태그를 붙이고 불변 `deployment.json`, CycloneDX SBOM 두 개와 체크섬을 첨부한 뒤 초안을 공개합니다. 릴리스 노트는 보존합니다. 업로드 실패 시 초안으로 남으며 재실행할 수 있습니다. TrueNAS는 계속 공개 안정 릴리스의 기존 descriptor 형식을 사용합니다.

새 **Commit and release policy** 워크플로는 외부 의존성 없는 Python 3.12 제목·버전 검사와 발행 실패 경로 테스트를 실행합니다. App 설정·squash·태그 보호·필수 검사는 GitHub에서 별도로 활성화해야 하고 초기 릴리스 PR 자동 병합은 꺼 둡니다. 소스 파일은 외부 설정과 실제 레지스트리·TrueNAS 동작의 검증 증거가 아닙니다. 활성화·복구는 릴리스 안내를 참고하세요.
