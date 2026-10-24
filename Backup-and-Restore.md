# Backup and recovery

**English** · [한국어](Backup-and-Restore.ko)

Keep the **encrypted backup file and that vault's recovery code** separately. Email sign-in alone cannot decrypt a vault, and browser storage does not guarantee permanent retention. Backup format v1 is the compatibility contract.

## Export and import

1. Unlock the vault and create or locate its recovery code.
2. Use encrypted backup download in Account to save `miroven-YYYY-MM-DD.miroven-backup.json`.
3. On an **empty vault**, enter the same recovery code and import the backup.
4. Keep the original file until entries, photos, pending operations, and conflicts have been checked.

If PIN locking is configured, remove it in Account settings using the current PIN before creating the first recovery code. Unlocking the vault with the PIN is not enough. After creating and saving the recovery code, set up PIN locking again. Recovery-code creation rejects a configured PIN without changing vault data, so the PIN envelope cannot retain the previous key when entries are re-encrypted.

Import does not overwrite existing entries, envelopes, Outbox, or cursors. Export rejects a locked vault, missing recoverable envelope, old-format records, or invalid ciphertext. Backup v1 allows at most 100 MiB and 100,000 entries/Outbox operations each, using v3 encrypted entries. Text, photos, and keys are encrypted, but IDs, revisions, times, sizes, and sync state can be visible in outer JSON. Do not edit it; see [format details](Cryptographic-Format).

The backup contains this device's entries, photos, and Outbox. It excludes remote changes not yet received, recovery codes, drafts, and recent searches. Export sets the API cursor to zero; restore establishes a fresh API/account binding and reconciles a full snapshot without reusing the old signed cursor.

## Another device or address

For already-synced records, sign in to the same API account and unlock with the recovery code. To move unsent changes too, use a file backup. Different domains or ports have separate IndexedDB; export at the old origin and import into an empty vault at the new origin. Local reset and server deletion are separate operations.

Recovery-code spaces/hyphens are ignored. The code needs 40 secret characters plus 2 checksum characters. Mismatch or corruption can indicate another vault's code or failed ciphertext validation. Confirm restoration before deleting originals or codes.

## Diagnostics

Account diagnostics JSON includes app version, time, browser, language, theme, connectivity, entry count, count of entries with photos, pending-operation/conflict counts, PIN/lock status, and storage estimates. `entriesWithImageCount` counts each entry with at least one legacy `image` or current `images[]` photo once, not the total number of photos. Entry-derived counts are zero while the vault is locked. It excludes entry text, photos, recovery codes, and keys. Metadata can still help identify someone: inspect it before sharing.
