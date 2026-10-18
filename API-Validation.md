# API validation and launch checks

**English** · [한국어](API-Validation.ko)

Scope of the documented Miroven-API 0.1.0 behavior, not a certification or a new test run. Historical test counts, measurements, and implementation phases are not maintained here.

## Existing evidence and limits

Local PostgreSQL and storage checks cover authentication, sessions, vaults, files, push/pull, snapshots, quotas, cleanup/retry, account deletion, paired DB/blob backup/restore, and deletion-ledger replay. Profile checks cover encrypted payload boundaries, attachment rejection, quota exclusion, ownership isolation, revisions, snapshot/history preservation, and backup/restore. Local Chromium integration covers two-device recovery, offline changes, conflicts, logout, and deletion using a development mail sink. Arbitrary-origin static/Docker client builds and same-origin proxy behavior have also been exercised.

These checks do not establish TrueNAS/Pages production behavior, public DNS/TLS, external SMTP, proxy IP handling, actual S3-provider permissions/TLS/version retention/restore, physical iOS/Android behavior, remote CI success, independent security audit, or operating capacity/cost. Moto is an emulator. Local load numbers do not represent NAS/TLS or sustained workload capacity. Client validation is independent; see its [security model](Security-Model).

## Before opening traffic

1. Confirm DNS, TLS, SMTP, proxy trust and cache rules on the actual deployment.
2. Exercise new account → vault → photo entry → another-device recovery → conflict → logout → fresh-code account deletion → worker completion, including mobile devices.
3. Configure daily backups, seven-day expiry, current deletion-ledger export, monitoring/alerts, and a restore drill. Reapply deletions before restored data becomes accessible.
4. Measure workload, resources, and API/DB/storage/transfer/mail/backup cost over the same period/currency.

Before retiring an old service, inventory exact projects, environments, DBs, buckets, and deployments. After validating the replacement, stop old-client sync before retiring resources/keys. Keep local IndexedDB and encrypted backups. Automatic legacy remote migration/dual writes are not implemented; environment retirement is a separate operator action, not part of documentation migration.

See [deployment](API-Deployment), [operations](API-Operations), and [development checks](API-Development). Miroven-Web is a separate project; website changes and service-policy publication are outside this API documentation task.
