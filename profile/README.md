<div align="center">

<a href="https://stealthbridge.vercel.app/">
  <img src="https://raw.githubusercontent.com/stealthbridge-labs/.github/main/assets/stealthbridge-logo.svg" alt="StealthBridge" width="560" />
</a>

### Private cross-border stablecoin payments on Stellar.

Open-source financial infrastructure for individuals, businesses and payment providers moving stablecoins across borders with privacy built into the payment flow.

## Demo

[![StealthBridge demo: private stablecoin payments on Stellar Testnet](https://img.youtube.com/vi/QFb6yyijFn4/hqdefault.jpg)](https://www.youtube.com/watch?v=QFb6yyijFn4)

Watch the product demo on YouTube (Stellar Testnet, test assets only).

[**Explore StealthBridge**](https://stealthbridge.vercel.app) · [Product roadmap](https://github.com/stealthbridge-labs/.github/blob/main/ROADMAP.md) · [Privacy model](https://github.com/stealthbridge-labs/stealthbridge-contracts/blob/main/PRIVACY-MODEL.md) · [Contribute](https://github.com/stealthbridge-labs/.github/blob/main/CONTRIBUTING.md)

![Network: Stellar Testnet](https://img.shields.io/badge/network-Stellar%20Testnet-0d7867)
![Assets: test assets only](https://img.shields.io/badge/assets-test%20only-96580a)
![Mainnet: NO_GO](https://img.shields.io/badge/mainnet-NO__GO-b42820)
![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-0f1c24)

</div>

---

## What we are building

StealthBridge is an open-source payment platform on Stellar for private cross-border stablecoin transfers. It is designed for three connected audiences:

| Audience | Product need |
| --- | --- |
| **Individuals** | Send stablecoins to family, friends and recipients abroad without exposing the recipient and transfer amount in the public in-pool transaction. |
| **Businesses** | Pay suppliers, contractors and partners with team permissions, approvals, reconciliation and controlled auditor disclosure. |
| **Payment providers and fintechs** | Integrate supported payment workflows through a typed TypeScript SDK and authenticated API, with status tracking and signed webhooks. |

The product is built as one coordinated system: the customer app, Rust backend, TypeScript SDK and Soroban integration layer evolve together. The product is not a public XLM wallet, a blockchain explorer or a smart-account showcase.

## Privacy, accurately stated

The Personal payment path integrates the upstream [Stellar Private Payments](https://github.com/NethermindEth/stellar-private-payments) shielded pool. StealthBridge does not invent its own value-bearing cryptography.

| Operation | Public or observable | Hidden in the pool |
| --- | --- | --- |
| Deposit/shield | Depositing account, amount, time and pool | Which note is created for whom |
| Private in-pool send (first release) | Submitting account, time, fee payer and pool | Recipient, amount and spent-note details |
| Withdrawal | Receiving account, amount and time | Which deposit funded the withdrawal |

Privacy has limits: anonymity-set size and timing can affect linkability; registry and RPC activity can reveal metadata; regulated anchors conduct their own identity checks. A smart account does not make a payment private.

## Current release boundary

- The privacy rail is configured for **Stellar Testnet with test assets only**.
- The upstream pool is a developer preview and is unaudited, with a single-party trusted setup. Testnet integration does not establish production safety.
- Mainnet and real-value payments are **NO_GO** until the required production pool, trusted setup, independent audit, asset/issuer arrangements, operational controls, compliance policy and explicit owner release decision exist.
- The backend's live readiness endpoint currently distinguishes service readiness from payment execution: `/ready` reports service/dependency health, while its `payments` field remains `disabled`. Check the live [feature readiness endpoint](https://stealthbridge-backend.vercel.app/v1/diagnostics/features) for the current deployment capability; do not infer functionality from a static badge or screenshot.
- The app and repositories are under active development. A page, SDK method or passing build must not be read as proof that an end-to-end financial workflow is available.

## How the product fits together

```mermaid
flowchart LR
  U[Individuals and businesses] --> APP[Next.js customer app]
  APP --> SDK[TypeScript SDK]
  SDK --> WALLET[Stellar wallet / local keys]
  SDK --> POOL[Upstream shielded pool on Stellar]
  APP --> BFF[Same-origin BFF]
  BFF --> API[Rust backend]
  API --> DB[(PostgreSQL)]
  API --> OBS[Public chain observation / provider integrations]
  DEV[Fintech and provider integrations] --> SDK
  DEV --> API
```

Wallet signing, shielded-key handling, note decryption and proof generation belong on the user's device. The backend handles account authority, organizations, persisted operational state, public-chain observation and provider-facing services; it does not hold customer spending keys or decrypt shielded notes.

## Repositories

| Repository | Responsibility |
| --- | --- |
| [**stealthbridge-frontend**](https://github.com/stealthbridge-labs/stealthbridge-frontend) | Next.js public site, customer app, personal/business/provider experience and same-origin BFF |
| [**stealthbridge-backend**](https://github.com/stealthbridge-labs/stealthbridge-backend) | Rust/Axum API, identity, organizations, RBAC, persistence, public-chain observation and provider integrations |
| [**stealthbridge-sdk**](https://github.com/stealthbridge-labs/stealthbridge-sdk) | TypeScript wallet/signing interface, client-side privacy integration, typed API clients and developer package |
| [**stealthbridge-contracts**](https://github.com/stealthbridge-labs/stealthbridge-contracts) | Upstream Soroban integrations, pinned privacy dependency lock, reproducible builds and verification |
| [**.github**](https://github.com/stealthbridge-labs/.github) | Organization roadmap, contribution guidance, security and community policies |

## Roadmap

1. **Personal payments on Testnet:** connect a supported wallet, shield a test asset, send privately, receive/scan, withdraw and view evidence-based receipts.
2. **Seedless onboarding:** reviewed OpenZeppelin passkey-account flow with a separate shielded-key and recovery design.
3. **Reduced sender linkability:** evaluate a fresh, unlinked sender after the first Personal flow is proven.
4. **Business payments:** organizations, roles, maker-checker approval, batches, reconciliation and selective auditor disclosure.
5. **Provider platform:** authenticated APIs, scoped credentials, idempotency, signed webhooks and SDK integrations.
6. **Cash-out:** real anchor integration with a clear separation between Stellar withdrawal and fiat payout.
7. **Mainnet readiness:** independent security review, acceptable trusted setup and pool, verified assets, operational/compliance controls and explicit owner approval.

The [full roadmap](https://github.com/stealthbridge-labs/.github/blob/main/ROADMAP.md) and per-repository roadmaps contain scope and completion criteria.

## Contributing

We welcome contributions in Stellar/Soroban integration, Rust, TypeScript, wallet interoperability, privacy engineering, accessible product design, testing and documentation.

1. Read the [organization contribution guide](https://github.com/stealthbridge-labs/.github/blob/main/CONTRIBUTING.md) and the target repository's `CONTRIBUTING.md`.
2. Start from an existing issue or propose a focused issue with acceptance criteria.
3. For external contributions, use a fork or topic branch and submit a pull request for review.
4. Add real tests and evidence. Never submit private keys, shielded notes, witnesses, customer data or production credentials.

## Licensing

StealthBridge is licensed under the **Apache License, Version 2.0**. The repository root `LICENSE` contains the complete Apache-2.0 text. New contributions to this repository are submitted under Apache-2.0. Preserve copyright notices and all third-party `LICENSE` and `NOTICE` files; this project license change does not alter the licenses of upstream dependencies.
