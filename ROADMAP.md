# StealthBridge product roadmap

This is the shared product roadmap for the StealthBridge organization. The four product repositories implement one coordinated payment platform; their individual roadmaps describe their own responsibilities and should not invent separate product priorities.

## Product mission

StealthBridge is open-source financial infrastructure on Stellar for privacy-preserving cross-border stablecoin payments. It is being built for:

- **Individuals** sending money to family, friends and recipients in other countries.
- **Businesses** paying suppliers, contractors and partners abroad, with appropriate team controls, reconciliation and selective disclosure.
- **Payment providers and fintechs** integrating the same payment capabilities through a typed SDK and authenticated API.

The product should make an international payment feel as straightforward as a normal payment while making its privacy properties and limitations clear. It is not a general-purpose Stellar wallet, an XLM payment app, a blockchain explorer or a smart-account product. Smart accounts are an optional onboarding and authorization mechanism; they do not create transaction privacy.

## Privacy and release principles

The Personal payment path uses the upstream [Stellar Private Payments](https://github.com/NethermindEth/stellar-private-payments) shielded pool. StealthBridge integrates and verifies upstream components rather than inventing its own value-bearing cryptography.

The privacy model must be described accurately:

| Operation | Public/observable | Hidden in the pool |
| --- | --- | --- |
| Shield/deposit | Depositing account, amount, time and pool | Which note is created for whom |
| Private in-pool send (first release) | Submitting account, time, fee payer and pool | Recipient, amount and spent-note details |
| Withdrawal | Receiving account, amount, time and pool interaction | Which deposit funded the withdrawal |

Privacy depends on the anonymity set and timing patterns. Registry participation and RPC access can reveal metadata. Regulated off-ramp partners perform their own checks and see information needed to process a payout. A smart-account address is public and is not itself private.

The current privacy rail is for **Stellar Testnet and test assets only**. The upstream pool remains a developer preview with an unaudited implementation and single-party trusted setup. Mainnet and real-value execution remain NO_GO until an acceptable production pool, multi-party trusted setup, independent security review, verified asset/issuer arrangements, operational controls, compliance policy and explicit owner release decision exist. No UI, API, SDK flag or successful Testnet test may bypass these constraints.

## Roadmap phases

### Phase 0 — Product and architecture alignment

- Keep all repositories focused on the same private cross-border payments product.
- Retire obsolete public-payment, legacy settlement, custom privacy-verifier and custom smart-account paths that do not serve the approved architecture.
- Use upstream SPP for Personal confidentiality, and OpenZeppelin Stellar account components only where the reviewed onboarding flow needs them.
- Keep the contracts privacy dependency lock as the canonical source for upstream versions, network gates, contract identifiers and hashes.
- Keep backend OpenAPI as the canonical HTTP contract and the SDK as the typed consumer interface.
- Align documentation, feature flags and UI copy with implemented and verified capabilities.

### Phase 1 — Personal private payments on Stellar Testnet

**Customer journey:** connect wallet → establish shielded identity on device → shield a supported test asset → prepare and review a private transfer → authorise and submit → recipient scans and receives → withdraw → view receipt and history.

- Start with a supported Stellar wallet through Stellar Wallets Kit and the shared SDK signer interface.
- Use EURC first where the upstream Testnet pool is pinned and available. Do not offer USDC until its pool and asset configuration are independently verified.
- Keep shielded keys, notes, witnesses and proof generation on the user's device.
- Implement the same flow in the app and SDK with meaningful errors and progress states.
- Add a durable public-event archive/indexer for note discovery beyond the RPC event-retention window. The archive must not decrypt private notes.
- Add real account-scoped payment observations, activity and receipts based on observed chain data. A transaction is not complete because the client says it is.
- Support local end-to-end reproduction first, then approved Testnet user operations with disposable identities and test assets.

**Exit criteria:** the supported Personal journey works reproducibly against the pinned upstream flow; each state is backed by actual local/Testnet evidence; the app and SDK agree on statuses; privacy disclosures match the canonical model; no Mainnet or real-value path is enabled.

### Phase 1b — Seedless onboarding

- Design the passkey and recovery model before implementation.
- Use OpenZeppelin `stellar-accounts` for account authorization where appropriate; avoid custom smart-account contracts.
- Keep passkey account authorization separate from shielded-key derivation and backup.
- Explain to users that a smart account does not provide confidentiality by itself.
- Limit fee sponsorship to the exact reviewed and validated operations.

### After Phase 1 — Reduce sender linkability

- Evaluate a fresh, unlinked pool sender and relayer/sponsored-reserve approaches.
- Demonstrate that the new submitting address is not publicly linked through funding or operation before changing privacy claims.
- Keep the first-release disclosure explicit: the connected wallet address is visible as the submitting account.

### Phase 2 — Business payments

- Complete organization onboarding, membership, roles and invitations with backend-enforced tenant boundaries.
- Add beneficiaries and business payment preparation on the same supported Personal payment rail.
- Add maker-checker approval before proof generation/submission where separation of duties is required.
- Add batch preparation and per-payment results, durable reconciliation and operational audit history.
- Add selective disclosure for an auditor explicitly authorised by the business.
- Keep organization verification, compliance review and payment enablement as distinct states. A pending business must not have financial authority.

### Phase 3 — Payment-provider and fintech platform

- Deliver authenticated provider payment-intent and status APIs using the same supported payment lifecycle.
- Provide scoped API credentials with hashing, rotation and revocation.
- Enforce idempotency, stable error codes, tenant isolation, rate limits and pagination.
- Deliver signed outbound webhooks with replay protection, retries, delivery history and secret rotation.
- Keep backend OpenAPI, SDK types/validators and runnable integration examples synchronized.
- Do not invent exchange rates, quotes, liquidity, payout partners or corridor availability.

### Phase 4 — Fiat cash-out

- Select and integrate a real SEP-24/SEP-31 or equivalent anchor only after its onboarding, API and operational requirements are established.
- Make the information disclosed to the regulated partner clear.
- Model Stellar withdrawal and local-currency payout as separate events with independent evidence.
- Never claim that a confirmed on-chain withdrawal proves that an off-chain payout has completed.

### Phase 5 — Mainnet readiness

Mainnet is a separate release decision, not an automatic consequence of completing Testnet milestones. Require an acceptable audited pool or production partner, multi-party trusted setup, independent audit/remediation, verified assets and issuer arrangements, operational monitoring and incident response, compliance policy and explicit owner approval. Keep all Mainnet and real-value execution disabled until those conditions are met.

## Repository responsibilities

| Repository | Owns | Must not own |
| --- | --- | --- |
| [stealthbridge-frontend](https://github.com/stealthbridge-labs/stealthbridge-frontend) | Public site, customer app, personal/business/provider UI, same-origin BFF and presentation | Payment cryptography, proof generation or client-side authorization decisions in place of the backend |
| [stealthbridge-backend](https://github.com/stealthbridge-labs/stealthbridge-backend) | Rust API, identity, organizations, RBAC, persistence, public-chain observation, workflow state, reconciliation and webhook delivery | Customer signing keys, shielded keys, note decryption or proof witnesses |
| [stealthbridge-sdk](https://github.com/stealthbridge-labs/stealthbridge-sdk) | TypeScript signer interface, client-side private-payment integration, note handling, typed API clients and validators | Server secrets, authoritative tenant policy or fabricated transaction state |
| [stealthbridge-contracts](https://github.com/stealthbridge-labs/stealthbridge-contracts) | Upstream Soroban integration, privacy dependency lock, reproducible builds, interface and deployment verification | New custom cryptographic systems, UI, customer data or off-chain payment orchestration |
| [.github](https://github.com/stealthbridge-labs/.github) | Organization-wide roadmap, contribution guidance, security and community policy | A second implementation or conflicting product specification |

## How progress is measured

A roadmap item is not complete because a page exists, code compiles, a unit test is green or a contract address appears in a manifest. Mark capabilities accurately as designed, implemented, locally verified, Testnet verified, deployed or independently audited.

For every user-facing capability, require:

- real frontend → SDK → backend/contract integration where applicable;
- server-side authorization and account/organization isolation;
- real chain or partner evidence for payment states;
- negative tests for unsupported networks, missing dependencies, replay and permission failure;
- accurate customer disclosures and no fake data or silent public-payment fallback;
- accessibility and responsive behavior;
- current documentation and versioned compatibility across affected repositories.

## Sources of truth

- [Canonical privacy model](https://github.com/stealthbridge-labs/stealthbridge-contracts/blob/main/PRIVACY-MODEL.md)
- [Canonical privacy dependency lock](https://github.com/stealthbridge-labs/stealthbridge-contracts/blob/main/integrations/privacy-dependency-lock.v2.json)
- [Frontend roadmap](https://github.com/stealthbridge-labs/stealthbridge-frontend/blob/main/ROADMAP.md)
- [Backend roadmap](https://github.com/stealthbridge-labs/stealthbridge-backend/blob/main/ROADMAP.md)
- [Contracts roadmap](https://github.com/stealthbridge-labs/stealthbridge-contracts/blob/main/ROADMAP.md)
- [SDK roadmap](https://github.com/stealthbridge-labs/stealthbridge-sdk/blob/main/ROADMAP.md)
