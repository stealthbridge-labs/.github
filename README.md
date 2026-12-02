# StealthBridge — Organization hub

This is the special GitHub organization repository for **[StealthBridge](https://github.com/stealthbridge-labs)**.

> **GitHub renders [`profile/README.md`](profile/README.md) as our public organization homepage.**
> That is the product introduction. This root README is the maintainers' directory for organization-wide policies and architecture—not a second marketing profile.

## What belongs here

| Source of truth | Purpose |
| --- | --- |
| [`profile/README.md`](profile/README.md) | Public product mission, audiences, current capability status, repository map and ways to contribute |
| [`ROADMAP.md`](ROADMAP.md) | Shared product phases, repository ownership and completion criteria |
| [`assets/`](assets/) · [brand guide](docs/BRAND.md) | Official landscape logo and symbol; consistent naming and presentation |
| [Platform vision](docs/PLATFORM-VISION-AND-ARCHITECTURE.md) | Product scope, security boundaries, architecture, and future capabilities |
| [Integration topology](docs/INTEGRATION-TOPOLOGY.md) | Frontend ↔ backend ↔ SDK ↔ deployed Soroban read path; ownership and verification gates |
| [Testnet contract evidence](docs/SOROBAN-TESTNET-DEPLOYMENT-STATUS.md) | Real governance contract IDs, receipts, verification methods, and limitations |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) · [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | Shared contribution workflow, engineering standards and community expectations |
| [`SECURITY.md`](SECURITY.md) · [`SUPPORT.md`](SUPPORT.md) | Vulnerability reporting and assistance |
| [`GOVERNANCE.md`](GOVERNANCE.md) | Organization decision-making |
| [Issue templates](.github/ISSUE_TEMPLATE/) · [PR template](.github/PULL_REQUEST_TEMPLATE.md) | Consistent reviews and work intake |

## Repository ownership

Product code and source-level specifications live in their respective repositories:

- [stealthbridge-frontend](https://github.com/stealthbridge-labs/stealthbridge-frontend) — Next.js public site and customer application, personal/business/provider UX and same-origin BFF.
- [stealthbridge-backend](https://github.com/stealthbridge-labs/stealthbridge-backend) — Rust/Axum API, identity and organizations, tenant authorization, persistence, public-chain observation and provider integrations.
- [stealthbridge-contracts](https://github.com/stealthbridge-labs/stealthbridge-contracts) — pinned upstream Soroban privacy components, reproducible builds, privacy dependency lock and verification evidence.
- [stealthbridge-sdk](https://github.com/stealthbridge-labs/stealthbridge-sdk) — TypeScript wallet/signing interface, client-side private-payment integration, typed API clients and developer package.

The organization profile should explain **why** StealthBridge exists; individual repos explain **how** their part works. This hub should link to those documents instead of copying their content.

## Documentation rules

Keep every statement about financial execution grounded in reproducible evidence. Stellar Testnet governance deployments do **not** imply that private transfers, custody, payouts, or fee collection are active. Distinguish code passing CI, successful Vercel builds, live runtime availability, and verified cryptographic/privacy properties. Never publish wallet seeds, private keys, database credentials, or internal provider access.

For cross-repository API changes, update backend OpenAPI, SDK validators and frontend consumers together; verify live integration at the actual deployment boundary. For contract changes, retain pinned WASM, release receipts and administrator-transition evidence. Changes to the public organization profile should be concise, comprehensible and appropriate for prospective businesses, users and contributors.


## Product roadmap and licensing

The shared product scope, phases and repository responsibilities are documented in [ROADMAP.md](ROADMAP.md). Individual repositories maintain their own detailed roadmaps and contributor instructions.

StealthBridge is licensed under Apache License 2.0. Third-party dependencies retain their own licenses and notices.


## Licensing

StealthBridge is licensed under the **Apache License, Version 2.0**. The repository root `LICENSE` contains the complete Apache-2.0 text. New contributions to this repository are submitted under Apache-2.0. Preserve copyright notices and all third-party `LICENSE` and `NOTICE` files; this project license change does not alter the licenses of upstream dependencies.
