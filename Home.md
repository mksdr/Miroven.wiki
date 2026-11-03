# Miroven Wiki

**English** · [한국어](Home.ko)

Technical documentation for the Miroven project, centralized in [mksdr/Miroven](https://github.com/mksdr/Miroven). These pages describe the client and Miroven-API source and their compatibility contracts without fixing the Wiki to a product release. Client, API and website releases are independent.

## Documentation scope

Use repository manifests and lockfiles for current package/tool versions, and Dockerfiles/CI workflows for build runtimes. For deployment, choose compatible client/API tags or commit SHAs and record the exact sources and checks; a package version alone does not identify a source snapshot.

Feature pages describe implementation behavior, not a certification or a new test run. API route, IndexedDB, encryption, recovery and backup format versions are compatibility identifiers and remain explicit; see [cryptographic format](Cryptographic-Format) and [sync protocol](API-Sync-Protocol).

## Client documentation

- [Client development](Client-Development)
- [Self-hosting](Self-Hosting)
- [PWA, offline use, and updates](PWA-and-Updates)
- [Client performance measurement](Client-Performance)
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

Keep the English page and its .ko counterpart aligned. Link the relevant source contracts and explain compatibility changes; preserve earlier format definitions and document migrations. Record tested source refs in deployment/verification records instead of fixing every Wiki page to a product release. Product release versions do not change API route, encryption, backup, or IndexedDB versions. Retain source provenance and existing license terms when moving material.
