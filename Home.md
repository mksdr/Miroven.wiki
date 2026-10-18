# Miroven Wiki

**English** · [한국어](Home.ko)

Technical documentation for the Miroven project, centralized in [mksdr/Miroven](https://github.com/mksdr/Miroven). These pages cover client **v1.0.0** and API **0.1.0**; website versions are independent.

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
