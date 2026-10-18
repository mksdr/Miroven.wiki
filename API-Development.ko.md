# API 개발

[English](API-Development) · **한국어**

Miroven-API **0.1.0** 기준입니다. 클라이언트 v1.0.0과 버전은 별도입니다. 명령은 별도 표시가 없으면 API 작업 폴더에서 실행합니다. Python 3.12·PostgreSQL·SMTP와 계약 도구용 Node.js/npm이 필요하며 컨테이너 개발에는 Docker Compose Linux 엔진을 사용합니다.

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

## 검증과 생성 계약

```sh
uv sync --locked
uv run pytest -q
uv run ruff check app scripts tests migrations
uv run ruff format --check app scripts tests migrations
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
