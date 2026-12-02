# Contributing to StealthBridge

Thank you for contributing to StealthBridge, an open-source Stellar platform being built for privacy-preserving cross-border stablecoin payments. We welcome engineering, security, documentation, design, testing and developer-experience contributions that improve the real product for individuals, businesses and payment providers.

Start with the [organization profile](profile/README.md), the [product roadmap](ROADMAP.md), the [canonical privacy model](https://github.com/stealthbridge-labs/stealthbridge-contracts/blob/main/PRIVACY-MODEL.md) and the README/CONTRIBUTING guide in the repository you intend to change.

## Find the right repository

| Repository | Areas of contribution | Primary checks |
| --- | --- | --- |
| [Frontend](https://github.com/stealthbridge-labs/stealthbridge-frontend) | Next.js/TypeScript, personal and business workflows, accessible UI, BFF integration | `npm run typecheck`, `npm run lint`, `npm run build`, landing/SEO checks, Node tests and Playwright |
| [Backend](https://github.com/stealthbridge-labs/stealthbridge-backend) | Rust/Axum, PostgreSQL, account/organization authorization, event observation, payment state and webhooks | `cargo fmt`, Clippy, tests with a disposable PostgreSQL database, migration and OpenAPI guards |
| [SDK](https://github.com/stealthbridge-labs/stealthbridge-sdk) | TypeScript ESM, Stellar wallet signing, client-side privacy operations, typed API clients and package exports | `npm run verify`, package consumer tests and privacy-lock compatibility |
| [Contracts](https://github.com/stealthbridge-labs/stealthbridge-contracts) | Soroban integration, upstream pins, reproducible WASM, privacy lock and deployment verification | Lock tests, source verification, reproducible pool build and local E2E |

Use the issue tracker for the relevant repository. Check labels, current roadmap and acceptance criteria before starting work. For a cross-repository change, identify all affected repos and coordinate wire-model, privacy-lock and SDK compatibility changes rather than implementing one side in isolation.

## Contribution workflow

1. Read the relevant repository instructions and current implementation before proposing a design.
2. Choose an open issue or create a focused issue describing the user problem, scope, constraints and acceptance criteria.
3. For external contributions, fork the repository or create a topic branch in your own namespace. Keep the change focused and avoid mixing unrelated formatting, generated files or refactors.
4. Add or update tests alongside the behavior change. Include documentation when the public API, supported capability or operator workflow changes.
5. Run the relevant repository checks and include the exact commands/results in your pull request.
6. Open a pull request against `main`, link the issue, describe design choices and trade-offs, and include screenshots for meaningful UI changes or reproducible evidence for protocol changes.
7. Address review feedback and keep the branch up to date. Do not deploy, publish, run privileged Testnet operations or apply production migrations as part of an ordinary contribution.

A comment expressing interest does not imply issue assignment. Passing CI does not authorize a deployment or financial operation.

## Product and privacy integrity

- StealthBridge is not a public XLM payment app. The purpose is confidential cross-border stablecoin payments on Stellar.
- Use the upstream Stellar Private Payments implementation for the Personal privacy rail. Do not invent custom cryptography, circuits, value-bearing verifiers or trusted setups.
- Smart accounts are for onboarding and authorization, not payment privacy.
- Deposits and withdrawals are public. In the first release, the submitting account, time, fee payer and pool are also observable; the in-pool recipient and amount are hidden. Read the canonical privacy model before changing copy or code.
- Privacy depends on the anonymity set and has metadata limitations. Do not claim anonymity or confidentiality beyond the documented properties.
- Mainnet and real-value execution remain disabled until all release prerequisites and explicit owner approval exist.
- Never silently fall back from a requested private payment to a public payment.
- Never invent balances, FX rates, fees, liquidity, corridors, providers, KYC status, transaction history, receipts or payout success. Synthetic data is acceptable only in clearly isolated tests.
- A blockchain transaction confirmation is not proof of fiat payout completion. Track on-chain settlement and off-chain payout separately.
- Keep shielded keys, notes, witnesses and proof material on the user's device. Do not put them in backend requests, application logs, issues, screenshots or fixtures.

## Security-sensitive changes

Changes to wallet signing, shielded key derivation/recovery, privacy disclosures, relayer authorization, issuer/asset assumptions, Soroban authorization, API credentials, webhook signatures, tenant isolation or payment-state transitions require focused threat-model review and negative tests.

Do not publish vulnerability details in public issues. Follow [SECURITY.md](SECURITY.md) and report security findings privately. Never upload production credentials, private keys, recovery phrases, real customer data or KYC records.

Testnet work must use test assets and disposable identities. Contract deployment, upgrade, TTL extension, admin changes and other privileged on-chain state changes require explicit maintainer/owner authorization for the exact operation. Mainnet operations are out of scope.

## Engineering standards

- Follow the local style and toolchain documented in each repository.
- Add regression tests for defects and negative tests for authorization or privacy boundaries.
- Keep API wire models, generated SDK types, runtime validators and frontend consumers compatible.
- Keep the contracts privacy lock as the source of truth for upstream versions, artifact hashes, deployments and rail gates.
- Preserve third-party LICENSE, NOTICE and attribution files. Do not change the license of an upstream dependency.
- Prefer accessible, responsive, plain-language user experiences; target WCAG 2.2 AA and respect reduced motion.
- Use Conventional Commits where practical (`feat(scope):`, `fix(scope):`, `security(scope):`, `docs(scope):`).

## Licensing

StealthBridge is licensed under the **Apache License, Version 2.0**. The repository root `LICENSE` contains the complete Apache-2.0 text. New contributions to this repository are submitted under Apache-2.0. Preserve copyright notices and all third-party `LICENSE` and `NOTICE` files; this project license change does not alter the licenses of upstream dependencies.

## Community

Please follow the [Code of Conduct](CODE_OF_CONDUCT.md). For usage questions, consult [SUPPORT.md](SUPPORT.md). For vulnerabilities, use [SECURITY.md](SECURITY.md).
