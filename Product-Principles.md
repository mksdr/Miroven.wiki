# Product and compatibility principles

**English** · [한국어](Product-Principles.ko)

Design constraints for the client:

- Client/server software uses AGPL-3.0-only. Managed hosting is a service built on that code.
- Local writing, search, PIN locking, and file backup remain available. Authentication is optional and enables encrypted sync.
- Never send plaintext entries, photos, recovery codes, PINs, or usable decryption keys to the API. Email addresses, sizes, timestamps, and other metadata remain visible to it.
- Separate account login from vault unlock. Email access alone cannot decrypt the vault.
- Drafts and recent searches are encrypted on-device and excluded from sync, backups, and diagnostics.
- Preserve entry crypto v3, sync and recovery envelope v1, and authenticated backup v2. Preserve the documented import rules for legacy backup v1. Keep AAD stable across product renames and releases.
- Preserve the cursor and Outbox on snapshot failure. Conflicts require explicit user choice.
- Never automatically publish an existing vault to a different API or account.
- Account deletion requires a fresh email code, revokes all sessions, and uses a worker to finish cleanup. Clear only the current device vault bound to that account.
- Users separately remove other devices' local data and exported backups. The default server-backup retention policy is at most seven days; confirm the operator's actual policy.
- Each operator must define providers, retention, contacts, and public policies before launching their service.

These are technical/product constraints, not a replacement for an operator's terms or privacy policy. See [security](Security-Model) and [cryptographic compatibility](Cryptographic-Format).
