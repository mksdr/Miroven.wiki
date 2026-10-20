# Client development

**English** · [한국어](Client-Development.ko)

Applies to the Miroven v1.1.0 client. Place the client in `Miroven/` and the API checkout beside it in `Miroven-API/`. Requires Node.js 22.13 or later and npm; the combined development stack also needs Docker Compose with a Linux engine.

## Local development

From the Miroven root:

```sh
cd web
npm ci
npm run dev
```

With `NEXT_PUBLIC_MIROVEN_API_URL` unset, the app uses only its local encrypted vault. `npm run build` creates the static export in `web/out/`. Use the full build command so CSP and Service Worker post-processing run. See [self-hosting](Self-Hosting) for build configuration.

## Checks

Run these commands in `Miroven/web/`:

| Command | Scope |
| --- | --- |
| `npm run verify:fast` | Secret scan, ESLint, and unit tests |
| `npm run verify:full` | License inspection, fast checks, build, CSP, SW, bundle budgets, rendered HTML, and browser tests |
| `npm run api:generate` | Copy generated API types from the sibling API checkout |
| `npm run api:check` | Verify that those types match |

Prepare local test browsers with `npx playwright install chromium webkit`. Checks for a change should cover the affected behavior. A test run is evidence for that environment, not proof of public HTTPS, real SMTP, or physical mobile compatibility. API integration requires the API checkout and a dedicated local development stack; it is separate from local-only browser tests.

## Same-origin development stack

In `Miroven-API/`:

```sh
uv run python scripts/bootstrap_local.py
docker compose -f compose.yaml -f compose.web.yaml up -d --build --wait
```

The app is at `http://localhost:8080` and Mailpit at `http://localhost:8025`. Bootstrap preserves existing environment files. Stop the stack with `down` using the same Compose file combination; keep volumes.

## Split-origin integration checks

Use only the development Mailpit stack. First stop any same-origin stack with its original Compose file combination. In PowerShell, start this from the API folder:

```powershell
docker compose -f compose.yaml -f compose.split-dev.yaml up -d --build --wait
```

Then in `Miroven/web/`:

```powershell
$env:NEXT_PUBLIC_APP_URL='http://127.0.0.1:3100'
$env:NEXT_PUBLIC_MIROVEN_API_URL='http://127.0.0.1:8000/api/v1'
npm run build
$env:MIROVEN_INTEGRATION_URL='http://127.0.0.1:3100'
$env:MIROVEN_INTEGRATION_API_ORIGIN='http://127.0.0.1:8000'
npm run test:integration
```

Playwright starts the static server. Stop the API stack with the same Compose files and `down`. Integration tests can leave synthetic accounts and ciphertext in the development database; Mailpit does not deliver external email.

For the Free/Pro integration case, add a synthetic email to the dedicated development API's `MIROVEN_ADMIN_EMAILS` and set `MIROVEN_INTEGRATION_ADMIN_EMAIL` to that same address when running `test:integration`. This case signs in both member and administrator through Mailpit and verifies server-driven trial, cancellation, expiry and quota display. Without the administrator setting it is reported separately as skipped; the existing sync/deletion cases still run.

Distinguish sandbox connection/file restrictions from application failures. If needed, point `TEMP` and `TMP` to the ignored `web/.local/tmp` for Vitest caches. Follow the repository's `web/AGENTS.md` when using coding agents.

## GitHub security automation

The client uses `.github/workflows/codeql.yml` for JavaScript/TypeScript and GitHub Actions analysis with the `security-extended` query suite. It runs on pull requests, pushes to `main`, weekly on Monday at 03:23 Asia/Seoul, and manual dispatch. Analysis does not install application dependencies or build the app.

`.github/dependabot.yml` checks npm in `/web`, GitHub Actions, and root Dockerfile images weekly on Monday at 09:00 Asia/Seoul. npm and Actions minor/patch version updates are grouped; major updates remain separate. Security updates are controlled separately in repository settings. Updates are reviewed and verified before merging.

`.github/workflows/dependency-review.yml` runs on every pull request. It fails when a dependency change introduces a known vulnerability rated moderate or above, including runtime, development, and unknown scopes. Existing license checks remain in the main CI workflow.

To activate these files, merge them into the default branch. In **Settings → Advanced Security** (or **Code security**), enable the dependency graph, Dependabot alerts, and Dependabot security updates. Use CodeQL advanced setup for the committed workflow; disable any existing default setup to avoid duplicate/conflicting scans. After the first successful runs, require `Dependency Review` and the CodeQL analysis checks in the `main` branch ruleset if they should block merging. CodeQL findings are managed in code scanning; an analysis job completing successfully does not mean no findings exist. Use code scanning merge protection for an alert-severity gate.

Workflow configuration does not itself enable repository settings or branch protection. Confirm actual Actions runs and Security alerts after merging. See the [Dependency Review action](https://github.com/actions/dependency-review-action) for prerequisites and check behavior.
