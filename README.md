# luminary

**An open-source Rust library of audited, composable DeFi primitives for the Stellar/Soroban ecosystem.**

> *luminary (n.) — a source of light and inspiration. Named after Stellar's native currency, Lumens (XLM).*

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Stellar](https://img.shields.io/badge/Stellar-Soroban-purple)](https://stellar.org/soroban)
[![Status](https://img.shields.io/badge/status-active%20development-green)]()

---

## The problem

Every team building DeFi on Soroban today re-implements the same foundational logic from scratch — TWAP price calculations, liquidation math, fee accrual, interest rate models, governance vote tallying. There is no shared, audited library for these patterns.

This means:

- Developers waste weeks re-solving solved problems
- Security vulnerabilities get duplicated across protocols
- New contributors face a steep learning curve with no reference implementations
- The Stellar DeFi ecosystem grows slower than it should

---

## What this is

`luminary` is a modular Rust crate designed to be the **foundational building block layer** for DeFi on Stellar. Think of it as the Stellar equivalent of OpenZeppelin — except focused specifically on DeFi mechanics rather than token standards.

Every module is:

- Written in idiomatic Rust, compiled to WASM via Soroban SDK
- Independently usable — import only what you need
- Covered by unit tests and fuzz tests
- Documented with integration examples

---

## Modules (planned)

| Module | Description | Status |
|--------|-------------|--------|
| `twap` | Time-weighted average price oracle adapter (compatible with Reflector) | 🔨 In progress |
| `liquidation` | Collateral health factor tracking and liquidation trigger logic | 📋 Planned |
| `interest-rate` | Compound and linear interest rate models (compatible with Blend pools) | 📋 Planned |
| `fee-accrual` | Protocol fee accumulation, distribution, and sweep logic | 📋 Planned |
| `governance` | On-chain vote tallying, quorum checks, and timelock primitives | 📋 Planned |
| `math` | Fixed-point arithmetic, percentage calculations, safe overflow wrappers | 📋 Planned |

---

## Who this is for

**Protocol builders** — integrate `luminary` instead of writing your own interest rate model. Ship faster, with fewer bugs.

**Wallet developers** — use the liquidation module to surface health factor data to users without re-implementing the math.

**Auditors and security researchers** — a single, well-maintained target is easier to audit comprehensively than dozens of fragmented implementations.

**New contributors to Stellar DeFi** — use this repo as a learning ground. Every module includes detailed inline documentation explaining not just *what* the code does, but *why* the financial logic works the way it does.

---

## Relationship to the Stellar ecosystem

`luminary` is designed to be a dependency, not a competitor, to existing Stellar DeFi protocols.

```
Your dApp
    │
    ├── Blend (lending)         ← uses luminary/interest-rate
    ├── Reflector (oracle)      ← luminary/twap wraps its feeds
    ├── Soroswap (DEX)          ← uses luminary/math
    └── luminary                ← this library
```

The yield router (`stellar-yield-router`, a companion project by StellarForge Labs) is the first application built entirely on top of this library, serving as a live reference implementation.

---

## Getting started

> Full installation and usage docs will be published at launch. The following is a preview of the intended API.

```rust
use luminary::twap::TwapOracle;
use luminary::liquidation::HealthFactor;

// Fetch a 30-minute TWAP price from Reflector
let price = TwapOracle::get(&env, asset, 1800);

// Calculate a borrower's health factor
let hf = HealthFactor::compute(&env, collateral_value, debt_value, liquidation_threshold);

if hf.is_below_threshold() {
    // trigger liquidation
}
```

---

## Contributing

This project is actively seeking contributors through the **Drips Wave / Stellar Wave program**.

Contribution areas include:

- Implementing individual modules (Rust/Soroban)
- Writing fuzz tests for existing modules
- Documentation and inline code comments
- Integration examples with Blend, Reflector, and Soroswap

Issues will be scoped and labeled for contributor accessibility. Watch this repo for the first Wave cycle.

**Prerequisites:** Rust, Soroban CLI, basic familiarity with DeFi mechanics. New to Soroban? We will include onboarding issues suitable for first-time contributors.

---

## Roadmap

**Phase 1 — Foundation**
- Repo structure, CI pipeline, contribution guidelines
- `math` and `twap` modules (core dependencies for everything else)

**Phase 2 — Core DeFi primitives**
- `interest-rate`, `liquidation`, `fee-accrual` modules
- Integration tests against Soroban testnet

**Phase 3 — Governance and advanced**
- `governance` module
- Security audit
- Mainnet reference integrations

---

## Organisation

`luminary` is a project by [StellarForge Labs](https://github.com/stellarforge-labs), an open-source organisation building foundational infrastructure for the Stellar DeFi ecosystem.

Companion project: [`stellar-yield-router`](https://github.com/stellarforge-labs/stellar-yield-router) — a live application built on this library.

---

## License

MIT — free to use, fork, and build on.
