# Dependency license checks

**English** · [한국어](Dependency-Licenses.ko)

Run `npm run check:licenses` in `web/`. `verify:full` also runs it; CI exposes warnings and the `license-verification` artifact. The checker is offline and does not display verification warnings on `/notice`.

## Results and scope

`pass` matches a registered AGPL-3.0-only compatibility rule or a version-specific manual review. `incompatible` matches a registered incompatible combination. `review` needs inspection: missing metadata, conditional licenses/exceptions, changed reviewed versions, or unavailable platform-specific originals.

Warnings do not block CI and return zero. Checker failures—missing required packages, installed/locked version mismatches, invalid review configuration, or read/write failures—return failure. Check `license-reports/report.json` for `completed`; errors overwrite it with `completed: false` so stale reports cannot appear successful. Reports live outside browser-cleaned `test-results/`.

Reports contain package/version/location, one representative dependency path, installation state, scope, original-license paths, selected license branch, rationale, action, and sources. They do not enumerate every dependency path.

The policy baseline is `web/package.json`'s `AGPL-3.0-only`; update rules first if it changes. Inspect every locked package and compare installed versions/licenses. Uninstalled optional packages use lockfile metadata but retain an original-unverified warning. Development scope uses the lockfile `dev` flag; incompatible development tools become `review` to check distribution inclusion. Runtime classification is conservative, not an actual bundle analysis.

For SPDX expressions, `OR` prefers a compatible branch and `AND` checks all conditions, respecting parentheses and precedence. `WITH`, unknown identifiers, and invalid expressions require review. LGPL, MPL, GPL combination terms and CC-BY attribution need individual consideration. A `pass` does not certify fulfillment of notices, source distribution, or other obligations.

Rules live in `web/scripts/license-policy.mjs`. References include [GNU compatibility](https://www.gnu.org/licenses/license-compatibility.en.html), [GNU license list](https://www.gnu.org/licenses/license-list.html), and [Blue Oak FAQ](https://blueoakcouncil.org/license-faq).

## Embedded code and notices

Inspect Next.js `dist/compiled` license files individually. Missing identifiers stay `review`; do not infer a license from the original text automatically. Include the parent Next.js version in embedded-item versions so upgrades trigger review. Combined originals may have terms not captured by metadata.

HEIC/WebP codecs are registered with parent package versions in `web/scripts/bundled-licenses.json`. Check libheif/libde265 source headers; changed versions or headers trigger warnings. Extend known embedded/WASM/asset lists for new dependencies; the checker does not discover every binary's provenance.

Public notices use the same collector. After dependency or codec changes, run `npm run notices:generate`. Metadata-only packages are labeled accordingly; never invent missing copyright originals. Preserve the actual notice texts and the source README beside them.

## Manual review

Record a concrete, version-specific review in `web/scripts/license-reviews.json`; do not add broad exceptions just to reduce warnings. Required record fields are `name`, `location`, `version`, `license`, `status`, `reason`, `source`, `reviewedBy`, and `reviewedAt`. Use `status: "pass"` only after inspecting the actual license and usage. Use an empty `license` for absent identifiers and cite the original source.

Records match package name and install path; changed versions/licenses require review again. Manual records cannot hide metadata conflicts, changed embedded codec versions, or missing originals for uninstalled packages. Remove obsolete records when dependencies disappear.

After policy changes, run `npx vitest run tests/license-check.test.ts`, `npm run check:licenses`, and `npm run verify:fast`, and inspect the actual report.
