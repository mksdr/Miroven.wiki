# Miroven Wiki

**English** · [한국어](Home.ko)

Technical documentation for the Miroven project, centralized in [mksdr/Miroven](https://github.com/mksdr/Miroven). These pages cover client **v1.2.0** and API **0.1.0**; website versions are independent.

## v1.2.0 baseline

The client release reference is [tag v1.2.0](https://github.com/mksdr/Miroven/tree/v1.2.0), commit `585d428e051eb71fbfac581731381fad1c59d31e`. The version in `package.json` alone does not identify a release snapshot; `main` can contain later changes with the same package version.

- Startup resolves onboarding and iOS storage guidance before the interactive layout; writing does not wait for account authentication. Quote/edit actions stay disabled until save bookkeeping finishes.
- Account shows the API-provided signup domains and restrictions, with generic guidance when policy lookup is unavailable. Existing accounts retain sign-in; the API enforces signup policy.
- CI and Docker use Node.js 24.22.1 and Node 24 type declarations; the supported development minimum remains Node.js 22.13. Browser coverage includes Chromium, Firefox, and iPhone-emulated WebKit for selected workflows.
- API remains **0.1.0**. IndexedDB **4**, local entry crypto **3**, sync crypto **1**, recovery format `base32-hkdf-sha256-v1`, and encrypted backup **1** retain their existing contracts. This client release does not require a new data-format migration.

Post-release CI and dependency maintenance is identified separately in [client development](Client-Development). Feature pages describe the release behavior; they do not certify production readiness or a new test run.

## Client documentation

- [Client development](Client-Development)
- [Self-hosting](Self-Hosting)
- [Architecture](Architecture)
- [Cryptographic format](Cryptographic-Format)
- [Image processing](Image-Processing)
- [Security model](Security-Model)
- [Product principles](Product-Principles)
- [Dependency licenses](Dependency-Licenses)
- [Account and sync](Account-and-Sync)
- [Backup and recovery](Backup-and-Restore)
- [Entry quotes](Entry-Quotes)
- [Profile document](Profile-Document)

## API documentation

- [API development](API-Development)
- [API deployment](API-Deployment)
- [Authentication and security](API-Authentication)
- [Sync protocol](API-Sync-Protocol)
- [Operations and recovery](API-Operations)
- [Validation and launch checks](API-Validation)

## Other components

Miroven-API provides optional authentication, encrypted synchronization, and file storage, documented above. Miroven-Web provides product information, help, and service policies; its improvements and documentation migration are a separate task.

User-facing website help is being prepared separately. The running client still provides English and Korean instructions at /guide. For contributions or private vulnerability reporting, see the repository's [contributing](https://github.com/mksdr/Miroven/blob/HEAD/CONTRIBUTING.md) and [security](https://github.com/mksdr/Miroven/blob/HEAD/SECURITY.md) files.

## Maintaining this Wiki

Keep the English page and its .ko counterpart aligned. State the applicable component release when changing contracts; preserve earlier format definitions and document migrations. Product release versions do not change API route, encryption, backup, or IndexedDB versions. Retain source provenance and existing license terms when moving material.
