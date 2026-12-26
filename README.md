# Shieldara Security

**Smart contract security reviews, backed by proof.**

This is our public audit ledger. Every report here includes the findings, the proof-of-concept tests and the fix review.

[Website](https://shieldara.xyz) · [Telegram](https://t.me/shieldara) · [X](https://x.com/shieldarasec)

## Published Reports

| Date | Client | Network | Scope | Fix review | Report |
|------|--------|---------|-------|------------|--------|
| Dec 2026 | **Cloak** ([@cloakonelysium](https://x.com/cloakonelysium)) | Elysium (Arbitrum Orbit) | Sealed-bid launches, NFT drops, OTC sales, private vaults and swaps, buyback, governor | ✅ Completed | [📄 PDF](https://github.com/Shieldara-Security/Audits/blob/main/Cloak%20Security%20Review.pdf) |
| Dec 2026 | **Spin** ([@spindottrading](https://x.com/spindottrading)) | Robinhood Chain / Arbitrum | Core contracts, bot guard, positions, creator vaults, perps | ✅ Completed | [📄 PDF](https://github.com/Shieldara-Security/Audits/blob/main/Spin%20Security%20Review.pdf) |
| Dec 2026 | **Miki Onchain Agent Patterns** ([@noura_besh](https://x.com/noura_besh)) | Base / EVM | Multi-agent execution and arbitration | ✅ Completed | [📄 PDF](https://github.com/Shieldara-Security/Audits/blob/main/miki-onchain-agent-patterns%20Security%20Review.pdf) |

## How We Work

1. **Manual review.** We read the code line by line: access control, economic logic, state changes and trust between contracts.
2. **Proof for every finding.** Each issue is reproduced with a test or script, on a fork of the live chain wherever possible. If we can't prove it, we don't report it.
3. **Fuzzing and static analysis.** We test edge cases that are easy to miss by hand.
4. **Fix review.** We check that each fix works and look for new issues it may bring.

## What You Get

- A clear report with severity, impact and a recommended fix for each finding
- The full proof-of-concept tests and their outputs
- A fix review with the final status of every finding

## Request an Audit

Launching on mainnet or shipping a major upgrade? Talk to us before you deploy.

- **Telegram:** [t.me/shieldara](https://t.me/shieldara)
- **X:** [@shieldarasec](https://x.com/shieldarasec)
- **Website:** [shieldara.xyz](https://shieldara.xyz)

---

*A security review lowers risk but can't guarantee that code has no bugs. Each report covers only the commits and scope named in it.*
