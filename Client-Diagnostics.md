# Client diagnostics

**English** · [한국어](Client-Diagnostics.ko)

Use the JSON report from Account to investigate client failures. The lightweight activity recorder starts with the journal. Report generation and download (`web/app/lib/diagnostics.ts`) load on demand. Preparation starts when Account opens, and the download handler loads the implementation as needed. A loading failure affects only diagnostics and offers a retry. Once the module is ready, export can run offline.

## Read a report

The report includes app version, time, browser, language, theme, connectivity, journal and sync counts, PIN and lock state, and storage estimates. `entriesWithImageCount` counts entries containing at least one photo, whether stored as the legacy `image` or current `images[]`. Entry-derived counts are zero while the vault is locked.

Schema version `2` keeps the earlier fields and adds the following:

| Field | Contents |
| --- | --- |
| `activity` | The latest 200 events in this tab's memory, including operation starts and completions. Sequence, tab-local operation number, relative timing, duration, and outcome help trace journal, photo, PIN, backup, recovery, sync, conflict, API and Account operations, as well as connectivity, visibility, unhandled errors, and Service Worker events. |
| `runtime` | Viewport and scale, time zone, browser or standalone display mode, whether the API is configured, known authentication and sync state, and Service Worker support and control. The API address is omitted. Unknown authentication or sync state is `null`. |
| `collectionStatus` | Each measurement reports `ok`, `failed`, `unsupported`, or `locked`. Consult this readout when a field falls back to zero, `false`, or `null`. A measured zero storage estimate is represented as `"0.0"`. |

The activity recorder accepts fixed operation labels and allowlisted error categories. It excludes journal text, photos, search/input values, filenames, entry/account/blob identifiers, URLs, headers, request or response bodies, error messages and stacks, recovery codes, and keys. The app keeps activity in memory and never uploads it automatically. Review the exported metadata, including browser, time zone, and event timing, before sharing it.

## When activity is cleared

Reload, leaving the page (`pagehide`), locking, explicit sign-in or sign-out, account deletion, a subsequent discovered identity change, and local vault reset clear activity. Explicit sign-in clears activity even for the same account. A late completion from before the reset cannot refill it. Report collection or download that crosses the same boundary is canceled.

The first session lookup preserves startup history and pending completions whether it finds a signed-in or signed-out session. Later refreshes for the same identity also preserve them. If the initial lookup fails over the network, `runtime.authenticated` stays `null`. A successful retry still preserves startup history. After a session has been resolved, discovering a different identity or an expired session clears activity.

## Reproduce a failure

Keep the tab open. If Account is available, export before reloading, locking, signing in, or signing out. Review the metadata and use the event order to reproduce the failure with synthetic data in the reported browser and app version. If the tab crashes or Account is unavailable, there is no separate export path.

See [diagnostic tests](Client-Development#diagnostic-reproduction-checks) and the [privacy boundary](Security-Model#diagnostic-activity-privacy).
