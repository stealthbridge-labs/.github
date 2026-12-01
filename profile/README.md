<div align="center">

<a href="https://stealthbridge.vercel.app/">
  <img src="https://raw.githubusercontent.com/stealthbridge-labs/.github/main/assets/stealthbridge-logo.svg" alt="StealthBridge" width="560" />
</a>

### Private cross-border stablecoin payments on Stellar.

Send USDC and EURC across borders without the public ledger showing who paid whom or how much.

[**Open the app**](https://stealthbridge.vercel.app) · [Public API](https://stealthbridge-backend.vercel.app/v1) · [Privacy model](https://github.com/stealthbridge-labs/stealthbridge-contracts/blob/main/PRIVACY-MODEL.md) · [Roadmap](#roadmap) · [Get involved](#contributing)

![Network: Stellar Testnet](https://img.shields.io/badge/network-Stellar%20Testnet-0d7867)
![Assets: test assets only](https://img.shields.io/badge/assets-test%20only-96580a)
![Mainnet: off](https://img.shields.io/badge/mainnet-off-b42820)
![License: MIT](https://img.shields.io/badge/license-MIT-0f1c24)

</div>

---

## Contents

- [What StealthBridge is](#what-stealthbridge-is)
- [Who it is for](#who-it-is-for)
- [How a private payment works](#how-a-private-payment-works)
- [What is private and what is public](#what-is-private-and-what-is-public)
- [Status, honestly](#status-honestly)
- [Try it](#try-it)
- [Architecture](#architecture)
- [Repositories](#repositories)
- [On-chain contracts we use (Testnet)](#on-chain-contracts-we-use-testnet)
- [Run everything locally](#run-everything-locally)
- [Roadmap](#roadmap)
- [Security](#security)
- [Accessibility](#accessibility)
- [Contributing](#contributing)
- [License](#license)

---

## What StealthBridge is

StealthBridge is open-source financial infrastructure on Stellar for private cross-border stablecoin payments. Individuals and businesses send USDC and EURC without exposing who paid whom or how much on the public ledger, using zero-knowledge proofs and passkey smart accounts. Developers and fintechs integrate the same payments through the StealthBridge SDK.

A normal Stellar payment is visible to everyone: sender, recipient, amount and time. That is fine for many uses, but not for paying family abroad, paying a supplier, or settling a fintech's customer transfers. StealthBridge makes privacy the default instead of an advanced mode, while staying as simple as a normal payment app.

**Privacy comes from zero-knowledge proofs, not from hiding data in our database.** Payments move through an upstream shielded pool on Stellar ([Stellar Private Payments](https://github.com/NethermindEth/stellar-private-payments) by Nethermind). The ledger records commitments, nullifiers and proofs; only the sender, the recipient and anyone they choose to show a receipt can see who received what.

We do not write our own cryptography. Every contract that carries value is upstream, pinned to an exact commit, rebuilt from source and checked byte-for-byte against what is deployed.

## Who it is for

| | What they do with StealthBridge |
| --- | --- |
| **People** | Send money to family or friends abroad without publishing the payment to everyone who reads the ledger. |
| **Businesses** | Pay suppliers, contractors and partners abroad privately, with team approvals, records they can reconcile, and disclosure to an auditor they choose. |
| **Developers and fintechs** | Integrate the same private payments through the TypeScript SDK and API: shield, send, scan, withdraw and receipts, with typed errors. |

## How a private payment works

```mermaid
sequenceDiagram
    autonumber
    participant A as Sender's device
    participant L as Stellar ledger (shielded pool)
    participant B as Recipient's device
    A->>A: Connect any Stellar wallet, derive shielded keys on the device
    A->>L: Shield: deposit EURC into the pool (public)
    A->>A: Prove the private payment in the browser
    A->>L: Send privately (recipient and amount hidden)
    B->>L: Scan pool events
    B->>B: Decrypt the note addressed to them
    B->>L: Withdraw to their own Stellar address (public)
    Note over A,B: Both sides get a receipt showing what was private and what was public
```

1. **Connect** any Stellar wallet (Freighter, xBull, LOBSTR, Albedo, hardware wallets and more through Stellar Wallets Kit). Later: a passkey account, no seed phrase.
2. **Shielded keys** are derived on your device. They never reach a StealthBridge server.
3. **Shield** test stablecoins (EURC first) into the shielded pool.
4. **Send privately** to the recipient's Stellar address. Your browser generates the zero-knowledge proof.
5. **Receive**: the recipient's app finds and decrypts the payment.
6. **Withdraw** to any Stellar address (later: to a local-currency anchor).
7. **Receipt** for both sides, stating exactly what was private and what was public.

## What is private and what is public

| Step | Public on the ledger | Hidden |
| --- | --- | --- |
| Shield (deposit) | Your account, the amount, the time | Which note was created for whom |
| Private send | That your address made a pool transaction, and when | **Who received it and how much** |
| Withdraw | The receiving account, the amount, the time | Which deposit paid for it |

Limits we state everywhere, in code, docs and the app:

- **Deposits and withdrawals are public.** Only payments inside the pool are private.
- **The submitting address is public in the first release.** A fresh, unlinked sender is the first task after Phase 1.
- **Privacy depends on the anonymity set.** With few pool users, timing and amounts can link payments.
- **Registering for payments by address is permanent and public.** The public-key registry binds a Stellar address to its shielded keys; it is opt-in.
- **Off-ramp partners see identity.** Anchors do KYC. StealthBridge gives privacy from the public, not from regulated partners.
- **Testnet only.** The pool is unaudited and uses a single-party trusted setup.

The full model: [PRIVACY-MODEL.md](https://github.com/stealthbridge-labs/stealthbridge-contracts/blob/main/PRIVACY-MODEL.md).

## Status, honestly

Each line says how we know.

| Capability | Status | Evidence |
| --- | --- | --- |
| Shield, private send, scan, withdraw on the pinned pool | **Verified on a local Stellar network** with the upstream client | Local transactions: deposit `7dc356a5…`, private transfer `2b11ec77…`, withdraw `20fdf9f4…` (2026-11-30). On-chain check: the transfer names no recipient. |
| Pinned pool code equals the Testnet code | **Verified** | CI rebuilds the pool from upstream source and compares hashes: `830977a5…`, `0b034947…` |
| Live Testnet verifier accepts a real proof and rejects tampered ones | **Verified by simulation** | `verify_privacy_dependency_lock.py --live-proof` |
| Testnet privacy rail in our code | **Enabled for Testnet, refused for mainnet** | SDK `assertRailEnabled(rail, network)`; backend relay allow-list; `/v1/diagnostics/features` reports `private_payments: "testnet"` |
| Sign in with a Stellar wallet (SEP-53 challenge) | **Live** | [stealthbridge.vercel.app/login](https://stealthbridge.vercel.app/login) |
| Organisations, team invitations, saved recipients | **Live** (some behind flags) | App and backend |
| Private sending from the app | **Being built (Phase 1)** | Not available in the app yet |
| Passkey onboarding | **Design spike next (Phase 1b)** | |
| Business approvals over private sends | **Planned (Phase 2)** | |
| USDC pool, mainnet, real money | **Off** | Needs an audited pool, a multi-party trusted setup, an independent audit and an explicit decision |

## Try it

| What | Where |
| --- | --- |
| The app | [stealthbridge.vercel.app](https://stealthbridge.vercel.app) (sign in with a Stellar wallet on Testnet) |
| API directory | [stealthbridge-backend.vercel.app/v1](https://stealthbridge-backend.vercel.app/v1) |
| What this deployment can run | [`/v1/diagnostics/features`](https://stealthbridge-backend.vercel.app/v1/diagnostics/features) |
| Dependency readiness | [`/ready`](https://stealthbridge-backend.vercel.app/ready) |
| Latest Testnet ledger | [`/v1/network`](https://stealthbridge-backend.vercel.app/v1/network) |
| SDK | `npm install @stealthbridge/sdk` (the 0.4 prerelease that follows the reset is not published yet) |

```bash
curl -s https://stealthbridge-backend.vercel.app/v1/diagnostics/features
# {"schema_version":2,"network":"testnet","features":{"account_beneficiaries":"…","relay":"…","private_payments":"testnet"}, …}
```

## Architecture

```mermaid
flowchart LR
    subgraph Device["User's device (browser)"]
        W["Any Stellar wallet<br/>(Stellar Wallets Kit)"]
        SDK["@stealthbridge/sdk<br/>shielded keys · proving · scanning"]
    end
    subgraph Web["stealthbridge-frontend (Next.js on Vercel)"]
        UI["App screens"]
        BFF["BFF route handlers<br/>session → HMAC"]
    end
    subgraph API["stealthbridge-backend (Rust/Axum on Vercel)"]
        ACC["Accounts · organisations · recipients"]
        RELAY["Scoped fee relay<br/>(passkey accounts)"]
        IDX["Event indexer (Phase 1)"]
    end
    subgraph Chain["Stellar Testnet"]
        POOL["Shielded pool + verifiers + ASP<br/>(upstream, pinned)"]
        REG["Public-key registry"]
    end
    DB[(PostgreSQL)]
    UI --> SDK
    SDK --> W
    SDK -->|proofs, signed transactions| POOL
    SDK -->|optional registration| REG
    UI --> BFF --> ACC --> DB
    BFF --> RELAY --> POOL
    IDX -->|public events only| POOL
```

What never leaves the device: wallet keys, shielded spending and viewing keys, notes, witnesses and proofs before submission. The server holds accounts, organisations and saved recipients, and later an archive of **public** pool events. It cannot decrypt payments.

## Repositories

| Repository | What it owns | Stack | Checks |
| --- | --- | --- | --- |
| [**stealthbridge-frontend**](https://github.com/stealthbridge-labs/stealthbridge-frontend) | The app, its public page and BFF route handlers | Next.js 16, React 19, Tailwind CSS 4, TypeScript, Playwright | Typecheck, ESLint, build, 34 unit tests, 29 browser tests |
| [**stealthbridge-sdk**](https://github.com/stealthbridge-labs/stealthbridge-sdk) | Wallet signer interface, shielded keys, private payments via the upstream client, typed API clients and validators | TypeScript ESM, Node ≥ 22, zero runtime dependencies today | 98 tests, packed-tarball Node, TypeScript and Next.js consumers |
| [**stealthbridge-backend**](https://github.com/stealthbridge-labs/stealthbridge-backend) | Accounts, organisations and roles, saved recipients, recipient and transaction checks, scoped fee relay, (Phase 1) event indexer | Rust, Axum 0.8, SQLx 0.8, PostgreSQL 16, stellar-xdr 30 | fmt, clippy `-D warnings`, 94 tests incl. isolated Postgres, migration and OpenAPI guards |
| [**stealthbridge-contracts**](https://github.com/stealthbridge-labs/stealthbridge-contracts) | Pins, reproduces and verifies the upstream privacy contracts; canonical privacy lock and privacy model | Python, Rust 1.97.1, Stellar CLI 30.0.1 | Lock tests, upstream source-blob check, byte-for-byte pool rebuild in CI |

## On-chain contracts we use (Testnet)

Deployed and operated by Nethermind (Stellar Private Payments at `25f64658`); pinned in the [privacy lock](https://github.com/stealthbridge-labs/stealthbridge-contracts/blob/main/integrations/privacy-dependency-lock.v2.json) and checked against the chain.

| Contract | Id |
| --- | --- |
| EURC pool (default) | [`CBQNV6RSE42CUKGWYCPPWKALTKCQJFDJKGAFYCICZJ7DO6JMCUCZRYWX`](https://stellar.expert/explorer/testnet/contract/CBQNV6RSE42CUKGWYCPPWKALTKCQJFDJKGAFYCICZJ7DO6JMCUCZRYWX) |
| XLM pool | [`CCW3LL6DAYESXPLCI5XVHYAM2I6XOW7PUAZLXDH4UAVETQN332B5XIHL`](https://stellar.expert/explorer/testnet/contract/CCW3LL6DAYESXPLCI5XVHYAM2I6XOW7PUAZLXDH4UAVETQN332B5XIHL) |
| Groth16 verifier (policy B) | [`CCGCOFDOT5BLUK75IJM7WDTJZNWEATYY2Z7ZWVPWCC4BUFT6WYH26DNJ`](https://stellar.expert/explorer/testnet/contract/CCGCOFDOT5BLUK75IJM7WDTJZNWEATYY2Z7ZWVPWCC4BUFT6WYH26DNJ) |
| ASP non-membership (blocklist) | [`CBDFZZZENBZTC4R2PEHTTBJR7SJLAW2UL3PBK7TO5TU2R4SVW67VVZJP`](https://stellar.expert/explorer/testnet/contract/CBDFZZZENBZTC4R2PEHTTBJR7SJLAW2UL3PBK7TO5TU2R4SVW67VVZJP) |
| ASP membership | [`CA6LPZEAKZJD4F5R2GRVI4KNZBJMK7II3GXKDIWD7ZCKPJAHTLCTGQ7M`](https://stellar.expert/explorer/testnet/contract/CA6LPZEAKZJD4F5R2GRVI4KNZBJMK7II3GXKDIWD7ZCKPJAHTLCTGQ7M) |
| Public-key registry | [`CDWAK76PYFEJDBLJGKPYNZAUP7CPVM5BEALB5S2KLV35RNXVAXWVRQ3V`](https://stellar.expert/explorer/testnet/contract/CDWAK76PYFEJDBLJGKPYNZAUP7CPVM5BEALB5S2KLV35RNXVAXWVRQ3V) |

The XLM pools with a global view key (`traceable`, `viewOnly`) are listed in the lock; StealthBridge defaults to pools without one.

## Run everything locally

Prerequisites: Node 22+, Rust (stable for the backend, 1.97.1 for contracts work), Docker or Podman, [Stellar CLI 30.0.1](https://github.com/stellar/stellar-cli/releases/tag/v30.0.1).

```bash
# Contracts: verify the pinned privacy contracts
git clone https://github.com/stealthbridge-labs/stealthbridge-contracts && cd stealthbridge-contracts
python3 -m unittest discover -s scripts -p 'test_*.py'
python3 scripts/verify_privacy_dependency_lock.py --live      # compares Testnet WASM
scripts/reproduce_spp_pool.sh                                  # rebuilds the pool, byte-for-byte

# Backend: API on :8080 with a throwaway Postgres
git clone https://github.com/stealthbridge-labs/stealthbridge-backend && cd stealthbridge-backend
docker run -d --rm --name sb-pg -e POSTGRES_PASSWORD=dev -p 55432:5432 postgres:16
export DATABASE_URL=postgres://postgres:dev@localhost:55432/postgres STELLAR_RPC_URL=https://soroban-testnet.stellar.org
cargo run --bin migrate -- --apply && cargo run --bin api-server

# SDK
git clone https://github.com/stealthbridge-labs/stealthbridge-sdk && cd stealthbridge-sdk
npm ci --ignore-scripts && npm run verify

# Frontend on :3000, talking to the local backend
git clone https://github.com/stealthbridge-labs/stealthbridge-frontend && cd stealthbridge-frontend
npm ci --ignore-scripts
STEALTHBRIDGE_API_URL=http://127.0.0.1:8080 STEALTHBRIDGE_WEB_SESSION_SECRET=$(openssl rand -hex 48) npm run dev
```

## Roadmap

| Phase | Outcome | Status |
| --- | --- | --- |
| 0. Reset | Off-vision code removed, Testnet privacy rail unblocked (mainnet still off), docs consolidated, CI green | **Done** (2026-11-30) |
| 1. Private transfer on Testnet | Shield, private send, receive, withdraw and receipts from the app with any Stellar wallet; event indexer beyond the RPC window | **In progress** |
| 1b. Seedless onboarding | Passkey accounts (OpenZeppelin `stellar-accounts`) authorise pool deposits through a narrowly scoped relay | Next |
| 2. Business | Organisations, roles, maker-checker before a private send is proven, batch payouts, auditor disclosure | Planned |
| 3. SDK for fintechs | The same code path as the app, with typed errors, docs and examples | Planned |
| 4. Cash-out | SEP-24 / SEP-31 anchor withdrawal to local currency on Testnet | Planned |
| 5. Before mainnet | USDC pool or production pool partner, multi-party trusted setup, independent audit, compliance policy | Planned |

"Done" always means a real transaction hash for each step, reproducible from a clean checkout, with tests.

## Security

- Report vulnerabilities **privately** with GitHub's *Report a vulnerability* on the affected repository, or see [SECURITY.md](https://github.com/stealthbridge-labs/.github/blob/main/SECURITY.md). Do not open public issues for security problems.
- The server never holds customer spending or viewing keys, notes, witnesses or proofs, and never signs for customers.
- The fee relay pays only for the exact calls it is allowed to (pool `transact` on locked pools, passkey account deployment); it has no admin rights.
- Contract deployments, upgrades and admin calls need an explicit owner decision. Mainnet and real money stay off.

## Accessibility

The app targets **WCAG 2.2 AA**: visible focus, full keyboard use, 44px touch targets, meaningful labels, contrast in both light and dark themes, and `prefers-reduced-motion` respected. Copy is plain language: no XDR, nullifier or Groth16 on customer screens; engineering detail sits behind "Details". Browser tests check keyboard use, reduced motion and phone layouts without horizontal scrolling. If something is hard to use, please [open an issue](https://github.com/stealthbridge-labs/stealthbridge-frontend/issues).

## Contributing

We welcome help with zero-knowledge integration, Stellar and Soroban, Rust, TypeScript, accessible product design and documentation.

1. Read the [privacy model](https://github.com/stealthbridge-labs/stealthbridge-contracts/blob/main/PRIVACY-MODEL.md) and the roadmap above. Work that moves a private payment forward comes first.
2. Read the `CONTRIBUTING.md` of the repository you want to work in, and run its checks before opening a change.
3. Never commit secrets, keys, notes or customer data. No custom cryptography for anything that carries value.
4. Follow the [Code of Conduct](https://github.com/stealthbridge-labs/.github/blob/main/CODE_OF_CONDUCT.md).

## License

MIT. Upstream dependencies keep their own licenses (Stellar Private Payments: Apache-2.0, with LGPL/GPL notices on circuit tooling; OpenZeppelin Stellar Contracts: MIT).

<div align="center">

**Privacy from proofs, not promises.**

[Open the app](https://stealthbridge.vercel.app) · [Frontend](https://github.com/stealthbridge-labs/stealthbridge-frontend) · [SDK](https://github.com/stealthbridge-labs/stealthbridge-sdk) · [Backend](https://github.com/stealthbridge-labs/stealthbridge-backend) · [Contracts](https://github.com/stealthbridge-labs/stealthbridge-contracts)

</div>
