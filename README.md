# Nexus Trading

**AI DeFi Trading Protocol** — an experimental platform for managing on-chain portfolios through AI-assisted analysis, deterministic risk controls, and user-authorized execution.

> **Project status:** Early development. The initial milestone targets Solana localnet/devnet, test tokens, and paper trading. No real funds or mainnet execution are in scope for the MVP.

## Vision

Nexus Trading aims to let a user configure a portfolio strategy while specialized analysis agents evaluate market conditions and produce trade proposals. A deterministic Risk Manager validates each proposal before any execution path is considered.

AI-generated output is advisory: an LLM must never hold signing keys, authorize withdrawals, or bypass on-chain program constraints.

## Planned architecture

| Layer | Planned technologies | Responsibility |
|---|---|---|
| Blockchain | Solana, Rust, Anchor, SPL Token | Vault custody rules and on-chain validation |
| Backend | Java, Spring Boot | Identity, vault, portfolio, strategy, trading and indexing APIs |
| AI layer | Python, quantitative libraries, agent orchestration | Market analysis and trade proposals |
| Data | PostgreSQL, Kafka, Redis (when needed) | Persistence, events and caching |
| Frontend | Next.js, React, TypeScript | User dashboard and wallet interaction |
| Swap routing | Jupiter (subject to CPI and authorization validation) | Quote and swap route integration |

The initial implementation is intended to be a modular monorepo. Service boundaries may be extracted when justified by operational or domain needs.

## Core safety principles

- The Risk Manager is deterministic, independently testable, and separate from LLM reasoning.
- AI agents propose actions; they do not authorize or sign transactions.
- On-chain instructions validate ownership, executor permissions, token mints, amounts, slippage bounds, expiry, nonces, and replay protection.
- Withdrawals remain governed by explicit vault rules; an executor must not have arbitrary withdrawal authority.
- Emergency pause controls and operational limits are part of the design.
- Blockchain state is authoritative for balances and token movements; off-chain data must be reconciled.
- Secrets, private keys, and credentials must never be committed to the repository.

## MVP scope

1. Build and test an Anchor program on localnet.
2. Create an individual PDA-based vault per user.
3. Support deposits and withdrawals of test SPL tokens.
4. Add strategy configuration and bounded trade proposals.
5. Validate swaps and Jupiter CPI feasibility before implementing execution.
6. Integrate backend services, deterministic risk checks, and paper trading.
7. Add the frontend and wallet flows after core protocol behavior is tested.

Mainnet deployment and real funds are explicitly out of scope until extensive testing, independent security review/audit, and legal/regulatory assessment are completed.

## Repository layout (target)

```text
nexus-trading/
├── blockchain/       # Solana / Rust / Anchor program
├── backend/          # Java / Spring Boot modules
├── ai/               # Python agents and quantitative research
├── frontend/         # Next.js application
├── infrastructure/   # Local development and CI support
└── docs/             # Architecture, decisions and project management
```

Directories will be introduced incrementally as their respective work begins.

## Development workflow

- Keep changes small and use short-lived branches.
- Use Conventional Commits (for example, `feat(vault): add deposit instruction`).
- Open a Pull Request for review before merging into `main`.
- Run the relevant formatter, static checks, and tests before requesting review.
- Track current progress and decisions in `docs/project-management/CURRENT-STATE.md`.

## Getting started

The development toolchain and localnet setup will be documented as part of Sprint 0. Until then, this repository contains the project baseline and architecture direction.

## Disclaimer

This repository is a software engineering and research project. It is not investment advice, does not promise returns, and must not be used to manage real funds in its current state.
