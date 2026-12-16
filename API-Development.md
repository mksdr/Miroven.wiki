# API development

**English** · [한국어](API-Development.ko)

The API and client have independent release cycles. Paths/commands on this page are relative to the API checkout unless stated otherwise. Requires Python 3.12, PostgreSQL, SMTP, Node.js 26.x with its bundled npm for contract tooling, and Docker Compose with a Linux engine for container development.

The root `.nvmrc` selects Node.js 26, and `package.json` declares support for `>=26 <27`. CI reads `.nvmrc` and selects the latest available 26.x release with `check-latest: true`. If you use nvm, run these commands from the API checkout before installing contract tools:

```sh
nvm install
nvm use
node --version
npm --version
```

Confirm that Node reports `v26.x.y`; use the npm bundled with that release. Node.js is needed for development contract tooling only; the API/worker production image uses Python.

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

Run `npm ci` and `npm run admin:build` from the API repository root before running administrator tests or opening `/admin` on a host-run API. With the administrator allowlist enabled, `/admin` returns 503 until the UI has been built. Use `npm run admin:check` for Svelte diagnostics and `npm run admin:dev` to rebuild on source changes. FastAPI serves the new bundles without a restart. The Docker image includes the built UI.

For the current API, apply its full Alembic `head` before serving traffic; the supplied Compose migration service does this automatically. Multi-photo support starts at `0004_attachments`. The current head also includes `0005_subscriptions` for account limits and `0006_sync_budgets` for sync database accounting. See [administrator and subscription operations](API-Operations#subscriptions-and-administrator-operations).

```sh
uv sync --locked
uv run pytest -q
uv run ruff check app scripts tests migrations deploy/truenas/manage.py
uv run ruff format --check app scripts tests migrations deploy/truenas/manage.py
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

### Trivy scans

API CI scans `uv.lock` and `package-lock.json`, including development dependencies, along with secrets and Dockerfile configuration. The `verify` job reuses the existing CI Docker build to scan the OS and installed application packages. The runtime Dockerfile applies available Debian updates before installing application dependencies. Stable tag runs scan both actual release image digests before promotion. The pinned Trivy binary is verified by SHA-256 and scan jobs lack release write credentials and production secrets.

All CRITICAL vulnerabilities and HIGH vulnerabilities with a reported fix fail the scan check. Reports retain unfixed and excepted findings. Secret findings and Dockerfile configuration findings are reported without source excerpts. An exception in `.github/trivy-exceptions.json` must specify `id`, `package`, `installed_version`, `scope`, `reason`, and `expires_on` (`YYYY-MM-DD`). Use `filesystem`, `ci-image`, `linux/amd64`, or `linux/arm64` for `scope`. The exception stops applying at 00:00 UTC on its expiry date. Review exceptions alongside the affected dependency and its mitigation.

**Weekly Trivy scans** runs on Tuesdays at 10:20 Asia/Seoul and supports manual dispatch on the default branch. It checks the default branch filesystem and both image digests in the latest published stable deployment using an updated Trivy database. Scheduled and manual runs retain reports in the `trivy-report-weekly` artifact. If no published deployment exists yet, the workflow records that and still checks the filesystem. Prior releases require separate scans if they are still deployed.

When GitHub permits uploads, **Security → Code scanning** shows findings from PRs, pushes to the default branch, and weekly or manual scans. It shows `CRITICAL` package vulnerabilities and `HIGH` package vulnerabilities with a fix, along with secret and Dockerfile configuration findings. The complete redacted JSON and SARIF reports are available as `trivy-report-*` Actions artifacts for 14 days, including working branch pushes, stable tag runs, and PRs with restricted SARIF permissions. Filesystem and CI image scan failures fail the required `verify` check. Scheduled runs can be delayed or disabled by GitHub. Trivy coverage depends on its scanners and upstream advisory data. [GitHub schedule behavior](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule) · [Trivy vulnerability coverage](https://trivy.dev/docs/latest/scanner/vulnerability/)

Merge the files into the default branch, enable dependency graph, Dependabot alerts and security updates in **Settings → Advanced Security** (or **Code security**), and use CodeQL advanced setup, disabling any existing default setup. The first `pull_request_target` run is available after the workflow exists on the base branch. Confirm snapshots and alerts under Security and inspect the first Actions runs. To enforce merge blocking, require `Dependency Review` and CodeQL analysis checks in the `main` branch ruleset after they have run; configure code scanning merge protection for blocking by alert severity. Successful CodeQL execution alone does not mean there are no findings. These repository settings are separate from the committed files.

## Commit policy and automated releases

The contribution policy requires Conventional Commit PR titles and squash merge messages. Follow [CONTRIBUTING](https://github.com/mksdr/Miroven-API/blob/main/CONTRIBUTING.md) and the bilingual [release guide](https://github.com/mksdr/Miroven-API/blob/main/.github/RELEASING.md). API and client versions remain independent. Product versions do not automatically change API routes, wire formats or migrations.

Release Please reads version state and the first-run comparison ref from `.release-please-manifest.json` and `release-please-config.json`. It updates project/package/lock metadata, FastAPI version and generated OpenAPI info.version together; existing `uv sync --locked` and exporter/type checks remain required. The request/response schemas are unaffected by a version-only update. Review nonconventional commits manually in the first release notes; see the repository release guide for bootstrap history.

Release PR merging creates a draft GitHub Release and a stable tag using a repository-scoped GitHub App token. Tag CI runs **verify**, including the Trivy filesystem check, and **compose-smoke**, then builds a multi-architecture GHCR candidate. Candidate tags in a public package are downloadable before scanning completes. After both platform digests pass Trivy, the publisher promotes the same index, attaches its immutable `deployment.json`, both CycloneDX SBOMs, and their checksums, then publishes the draft. Release notes are preserved. A failed upload leaves a draft and can be retried. TrueNAS continues to consume the existing descriptor format from published stable releases.

The new **Commit and release policy** workflow runs dependency-free Python 3.12 title/version checks and publisher failure-path tests. App configuration, squash settings, tag protection and required checks need separate GitHub activation; automatic release-PR merging is initially disabled. Source files do not prove those settings or actual registry/TrueNAS operation. See the release guide for activation and recovery.
