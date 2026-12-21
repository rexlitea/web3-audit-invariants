# web3-audit-invariants

Concise invariant checklists and recurring vulnerability patterns used during offline EVM / Solidity security reviews.

All notes are written generically for security engineering reference and do not reference any private or embargoed disclosures.

## Contents

- [`invariants/uups-and-proxy-upgrades.md`](invariants/uups-and-proxy-upgrades.md) — Storage layout preservation, `__gap` arithmetic, initializer/reinitializer guards, and post-upgrade state backfill traps.
- [`invariants/governance-and-voting-escrow.md`](invariants/governance-and-voting-escrow.md) — Snapshot timing, quorum/supply accounting, delegation checkpoints, and Curve-style slope math.
- [`invariants/defi-vault-and-lending.md`](invariants/defi-vault-and-lending.md) — ERC-4626 share inflation, rounding direction invariants, fee-on-transfer/rebasing tokens, and liquidation/oracle checks.

## How to Use

During an audit, map each protocol subsystem to its core accounting invariants first, then verify whether any state transition (`deposit`, `withdraw`, `merge`, `split`, `delegate`, `upgrade`, `execute`) can break those invariants across epoch boundaries or multi-step call chains.
