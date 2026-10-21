# API development

**English** · [한국어](API-Development.ko)

Applies to Miroven-API **0.1.0**, independently of client v1.1.0. Paths/commands on this page are relative to the API checkout unless stated otherwise. Requires Python 3.12, PostgreSQL, SMTP, Node.js/npm for contract tooling, and Docker Compose with a Linux engine for container development.

## Development stack

Copy `.env.example` to `.env` only if no `.env` exists, then:

```sh
docker compose up -d --build --wait
```

API: `http://localhost:8000`, interactive reference: `/docs`, Mailpit: `http://localhost:8025`. Migrations precede API/worker startup. Stop with `docker compose down`, preserving volumes. The default Compose/Mailpit stack is development-only.

For the client too, place `Miroven/` beside `Miroven-API/` and run:

```sh
docker compose -f compose.yaml -f compose.web.yaml up -d --build --wait
```

App: `http://localhost:8080`. See [client development](Client-Development) for browser integration checks.

## PostgreSQL: Compose and disposable host instance

Development Compose and newly generated host-local settings explicitly use `example.com`
in the DEFAULT signup group for synthetic accounts. Existing `.env` files are preserved:
for host-local tests, explicitly set `MIROVEN_EMAIL_DOMAINS_DEFAULT=example.com` in the
development server environment and configure local SMTP. Never reuse that override in
production. Tests override the DEFAULT group in their dedicated test settings.

Email policy/catalog maintenance lives in API `app/email/README.md`. English is canonical;
update `locales/en.json`, translate corresponding keys in `ko.json`/`ja.json`, and run
`uv run pytest tests/test_email_policy.py -q` for message/placeholder/fallback checks.

Choose the database setup before configuring `.env`; the two workflows use different ports and credentials:

| Workflow | PostgreSQL address | Configuration |
| --- | --- | --- |
| Compose development stack | Host: `127.0.0.1:5432`; API/worker containers: `db:5432` | `.env.example` targets the host port `5432`. Compose overrides the container database URL to `db:5432`. |
| Disposable host PostgreSQL | `127.0.0.1:55432` | `scripts/bootstrap_local.py` creates `.env` and `.runtime/pg-password` with generated credentials. It preserves existing settings and does not start PostgreSQL. |

For the disposable workflow, run `uv run python scripts/bootstrap_local.py` before creating `.env`, then separately start a disposable PostgreSQL instance on `127.0.0.1:55432` with user `miroven` and the password saved in `.runtime/pg-password`. Once it is running:

```sh
uv run python scripts/prepare_local_db.py
uv run python scripts/test_local_postgres.py
```

`prepare_local_db.py` creates `miroven` and `miroven_test` if missing. `test_local_postgres.py` sets `TEST_DATABASE_URL` to `miroven_test` on the same instance and runs pytest. Both helpers reject database URLs outside `127.0.0.1:55432`, so they cannot be used unchanged with the Compose database on `5432`. For Compose or another instance, create a dedicated `_test` database, explicitly set `TEST_DATABASE_URL` with the matching host, port, and credentials, and run `uv run pytest -q` directly. When switching workflows, review the existing `.env` URL and credentials; bootstrap will not replace them. Configure SMTP separately for host execution.

## Checks and generated contracts

```sh
uv sync --locked
uv run pytest -q
uv run ruff check app scripts tests migrations
uv run ruff format --check app scripts tests migrations
uv run python scripts/export_openapi.py --check
npm ci
npm run typecheck
```

Database tests clear tables. Set `TEST_DATABASE_URL` to a **dedicated database ending in `_test`**; without it, database tests are skipped. Never point it at production or ordinary development data. CI is `.github/workflows/ci.yml`.

When the contract changes, export it with `uv run python scripts/export_openapi.py`, run `npm run generate`, then copy/check it from `Miroven/web/` with `npm run api:generate` and `npm run api:check`. The API checkout's `contracts/openapi.json` defines exact request/response types; `contracts/api.d.ts` and the client's copied types are generated artifacts.

For direct Python execution, configure DB/SMTP in `.env`, then run migrations, the API, and the worker (the worker in a separate terminal):

```sh
uv run alembic upgrade head
uv run python -m app.server
```

```sh
uv run python -m app.worker
```

See [deployment](API-Deployment), [operations](API-Operations), and [validation boundaries](API-Validation). Keep API and client format versions distinct.

## GitHub security automation

`.github/workflows/codeql.yml` analyzes Python, JavaScript/TypeScript contract tooling, and GitHub Actions with `security-extended`. It runs on pull requests, pushes to `main`, weekly on Monday at 03:47 Asia/Seoul, and manual dispatch, without starting services or installing application dependencies.

`.github/dependabot.yml` checks uv (`pyproject.toml`/`uv.lock`), npm contract tools, GitHub Actions, Dockerfile images, and Docker Compose images weekly on Monday at 09:00 Asia/Seoul. uv/npm/Actions minor and patch version updates are grouped per ecosystem; major updates remain separate. No automatic merge is configured.

`.github/workflows/dependency-review.yml` fails pull requests introducing known vulnerabilities rated moderate or above across runtime, development, and unknown scopes. License allow/deny rules are not added by this workflow. GitHub's dependency graph does not directly parse `uv.lock`, so the workflow submits Python dependency snapshots for both the exact base and head commits before reviewing the PR. It also submits a current snapshot on `main` pushes and manual dispatch. npm and Actions use GitHub's native manifest analysis. See [supported dependency graph ecosystems](https://docs.github.com/en/code-security/reference/supply-chain-security/dependency-graph-supported-package-ecosystems).

The API workflow uses `pull_request_target` so fork and Dependabot PR snapshots can be submitted with `contents: write`. The snapshot job downloads only `uv.lock` through GitHub's Contents API and runs the UvLock detector; it never checks out PR code, installs packages, or runs PR scripts. Keep this boundary when editing the workflow. The review job has only `contents: read`; no PAT or additional secret is needed. Snapshot submission errors or an empty detection fail the workflow. The detector downloads the upstream Component Detection binary at runtime, so network access is required.

Merge the files into the default branch, enable dependency graph, Dependabot alerts and security updates in **Settings → Advanced Security** (or **Code security**), and use CodeQL advanced setup, disabling any existing default setup. The first `pull_request_target` run is available after the workflow exists on the base branch. Confirm snapshots and alerts under Security and inspect the first Actions runs. To enforce merge blocking, require `Dependency Review` and CodeQL analysis checks in the `main` branch ruleset after they have run; configure code scanning merge protection for blocking by alert severity. Successful CodeQL execution alone does not mean there are no findings. These repository settings are separate from the committed files.
