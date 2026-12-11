<div align="center">
  <img src="assets/banner-v2.svg" alt="Vahe Aramyan — systems, cryptography, blockchain" width="100%" />
</div>

<p align="center">
  <a href="https://vaheweb.xyz">Portfolio</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/vahe-aramyan-192272159">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://t.me/Va_devs">Telegram</a> &nbsp;·&nbsp;
  <a href="mailto:offers@vaheweb.xyz">offers@vaheweb.xyz</a>
</p>

I design and build systems end to end: protocol, backend, mobile clients and the infrastructure under them. My focus is **post-quantum cryptography, private communication and blockchain infrastructure**.

## Flagship systems

### [Umbera](https://umbera.app) — private communication platform
**Goal:** the server should learn as little as possible about who talks to whom. No phone number, no email.

- Hybrid post-quantum key agreement, Double Ratchet, sealed sender, MLS group chats, key transparency
- Rust cryptographic core and a Kotlin layer, a Go backend, native Android and iPhone apps
- Open core with a written protocol and tests that check the security claims

**Verify:** [source](https://github.com/UmberaAPP/UMBERA) · [protocol](https://github.com/UmberaAPP/UMBERA/blob/main/docs/PROTOCOL.md) · [proof](https://github.com/UmberaAPP/UMBERA/blob/main/docs/PROOF.md) · [crates.io](https://crates.io/crates/umbera-core) · [docs.rs](https://docs.rs/umbera-core) · [App Store](https://apps.apple.com/app/umbera-private-messenger/id6805525799) · [Google Play](https://play.google.com/store/apps/details?id=cc.umbera.app)

### [QSN](https://qsnchain.com) — post-quantum Layer-1 blockchain · public testnet
**Goal:** a chain whose transactions stay safe against quantum attacks without giving up existing contract ecosystems.

- Written from scratch in Rust, with hybrid Ed25519 + CRYSTALS-Dilithium transaction signatures
- Three virtual machines: its own QVM, EVM for Solidity, TVM for FunC and Tact
- Core node, explorer, web, desktop and native Android wallets
- Peak 14,469 TPS with post-quantum signatures on a single-host testnet bench

**Verify:** [benchmarks and method](https://qsnchain.com/en/tests) · [documentation](https://github.com/Vahe327/Quantum-Sharded-Network-Docs)

### [NeuroArb](https://github.com/Vahe327/neuroarb-open) — DEX arbitrage engine · open source, work in progress
**Goal:** find and execute arbitrage across decentralised exchanges with flash loans.

- Go backend, Rust bots for Avalanche and Sonic, Solidity contracts, React dashboard
- A single transaction gate for stop and mode control, AES-256-GCM encryption for managed wallet keys
- Built for myself and paused for other projects. Known limitations are documented and contributions are welcome

**Verify:** [source and docs](https://github.com/Vahe327/neuroarb-open/tree/main/docs)

### [NixelSysteam](https://nixelsysteam.com) — marketplace analytics SaaS · in production
Unit economics, P&L, repricer, ad bidder and demand forecasting for Wildberries and Ozon sellers. Rust, Python, Next.js, PostgreSQL, ClickHouse.

## More work

| Project | What it is |
|:---|:---|
| [TonPulse](https://github.com/Vahe327/TonPulse) | DeFi terminal inside Telegram: swaps, liquidity and yield on TON |
| [QsnDEX](https://github.com/Vahe327/QsnDEX) | Multichain DEX contracts on Taiko L2 and Arbitrum |
| [PayFlow](https://github.com/Vahe327/Payment-Platform-Test) | Asynchronous payment platform with signed webhooks |
| Nixel Chain · private | Layer-1 with DAG + GHOSTDAG and ring signatures |
| [BTCS](https://github.com/btcsymbiotic/BTCSD) · 2021 | A CryptoNote coin in C++: daemon, wallets, mining pool, explorer |

Much of my work lives in private repositories. I am glad to walk through any of it on a call.

## Toolbox

| Area | Tools |
|:---|:---|
| Systems and backend | Rust, Go, Python, C++, PostgreSQL, ClickHouse, Redis, Docker |
| Cryptography | ML-KEM, ML-DSA, Double Ratchet, MLS, ZK circuits (Circom) |
| Chains and contracts | Solidity, FunC, Tact, EVM, TVM, Solana |
| Clients | Kotlin and Jetpack Compose, TypeScript, React, Next.js, WebRTC |

## Path

| Year | Focus |
|:---|:---|
| 2018–2019 | Bitcoin internals and applied cryptography: secp256k1, key generation and entropy |
| 2020 | Backend in Python and Go |
| 2021–2022 | Own coin in C++, then smart contracts, DEX and exchange platforms |
| 2023–2024 | TON and Telegram Mini Apps, Rust, real-time voice and video |
| 2025–2026 | Post-quantum Layer-1, Umbera on the App Store and Google Play, NixelSysteam in production |

<sub>Vanadzor, Armenia · working remotely worldwide</sub>
