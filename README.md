# Shieldara Security | Public Audit Ledger

Official public repository of smart contract security reviews, with proof-of-concept tests and fix verifications, by Shieldara Security.

## Published Audit Reports (2026)

| Date | Protocol | Scope & Status |
|------|----------|----------------|
| Dec 2026 | Spin ([@spindottrading](https://x.com/spindottrading)) | Robinhood Chain / Arbitrum: core contracts, bot guard, positions, creator vaults, perps. Fix review verified |
| Dec 2026 | Miki Onchain Agent Patterns ([@noura_besh](https://x.com/noura_besh)) | Base / EVM: multi-agent execution and arbitration. Fix review verified |

## Audit Methodology

Every engagement combines manual review with executable proof:

- **Manual architecture and logic review:** line-by-line inspection of access control, economic invariants, state transitions and cross-contract trust boundaries.
- **Executable proofs of concept:** Foundry tests that reproduce each finding, run on a fork of the live chain wherever possible. If a finding can't be proven, it isn't reported.
- **Automated analysis:** static analysis and fuzzing for edge-case regressions.
- **Post-fix verification:** a dedicated review confirming each patch resolves the issue and does not introduce new ones.

## Request an Audit

Need a fast, PoC-backed review before mainnet or a major upgrade?

- Website: [shieldara.xyz](https://shieldara.xyz)
- Telegram: [t.me/shieldara](https://t.me/shieldara)
- X: [@shieldarasec](https://x.com/shieldarasec)
