# Miroven Wiki

**English** · [한국어](Home.ko)

Technical documentation for developers and operators of [Miroven](https://github.com/mksdr/Miroven) and [Miroven-API](https://github.com/mksdr/Miroven-API). The app's [user guide](https://miroven-app.mksdr.bid/guide) is available in English and Korean. For a self-hosted client, open `/guide` on your app's address.

## Develop and verify

- [Client development](Client-Development) — Install dependencies, run the app, and verify client and API integration.
- [API development](API-Development) — Set up PostgreSQL and the API, run tests, and generate contracts.
- [Client performance measurement](Client-Performance) — Run and interpret startup measurements.
- [Dependency license checks](Dependency-Licenses) — Review dependencies, attribution, and corresponding source.

## Deploy and operate

- [Self-host the client](Self-Hosting) — Choose local-only or API-backed operation and deploy the static client.
- [Deploy the API](API-Deployment) — Configure and start the API, worker, and supporting services.
- [Operate and recover the API](API-Operations) — Manage subscriptions, account deletion, paired backups, and restores.
- [API validation and launch checks](API-Validation) — Review existing evidence and what to check before accepting public traffic.
- [Client backups and recovery](Backup-and-Restore) — Understand encrypted export, restore, and compatibility.
- [Client diagnostics](Client-Diagnostics) — Interpret diagnostic reports and reproduce failures with synthetic data.

## Understand implementation and compatibility

- [Architecture](Architecture) — Find the code and follow authentication, storage, and sync across the client and API.
- [Security model](Security-Model) and [API authentication](API-Authentication) — Understand the trust boundaries, sessions, PIN, and deletion.
- [Account and sync](Account-and-Sync) and [sync protocol](API-Sync-Protocol) — Follow client behavior and the API contract.
- [Cryptographic format](Cryptographic-Format) — Check persisted formats, version identifiers, and migrations.
- [PWA, offline use, and updates](PWA-and-Updates) and [image processing](Image-Processing) — Understand cache boundaries and on-device photo conversion.
- [Entry quotes](Entry-Quotes) and [profile document](Profile-Document) — Check the data contracts for these features.
- [Product and compatibility principles](Product-Principles) — Review design constraints and compatibility policy.

## Documentation scope

Miroven-API provides optional authentication, encrypted synchronization, and file storage. Miroven-Web provides product information, help, and service policies. The client, API, and website release independently. This Wiki follows the client and API source rather than a single product release.

Use manifests and lockfiles for current package and tool versions, and Dockerfiles and CI workflows for build runtimes. Choose compatible client/API refs for deployments and record the exact commits or tags and verification results. API path, IndexedDB, encryption, recovery, and backup versions are compatibility identifiers with their own lifecycles.

## Maintaining this Wiki

Update the English page and its `.ko` counterpart together. Link the source behind behavior changes, preserve earlier format definitions and migration guidance, and keep source attribution and license terms when moving material. Describe what verification actually covered, and identify any limits.

See the repository's [contributing guide](https://github.com/mksdr/Miroven/blob/HEAD/CONTRIBUTING.md) and [private vulnerability reporting instructions](https://github.com/mksdr/Miroven/blob/HEAD/SECURITY.md).
