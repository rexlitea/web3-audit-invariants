# Governance & Voting-Escrow Invariants

General-purpose audit checklist for EVM DAO governance plugins, multisigs, timelocks, and vote-escrowed (`ve`) token models.

## 1. Snapshot & Flash-Loan Resistance

- Proposal creation and voting-power checks must snapshot strictly in the past (`block.number - 1` or `block.timestamp - 1` for ERC-6372 timestamp clocks) so flash-borrowed tokens cannot inflate voting weight.
- Check vote transferability: ensure a holder cannot vote with tokens, transfer them to a fresh address, and vote a second time on the same proposal or epoch.
- Verify ERC-6372 `CLOCK_MODE()` and `clock()` compatibility when integrating external `IVotes` governance tokens.

## 2. Quorum, Support & Execution Safety

- Verify rounding direction on quorum (`minParticipation`) and approval thresholds: thresholds should round **up** (ceil) so fractional dust never passes a proposal below requirement.
- Enforce checks-effects-interactions on proposal execution (`proposal.executed = true` before external `execute()` calls) to prevent reentrant double execution.
- Verify `allowFailureMap` / partial-execution bitmaps behave identically in simulation and on-chain execution, and cannot be misused to skip mandatory post-condition checks.
- Confirm proposal cancellation and veto windows cannot be bypassed via start/end timestamp edge cases (`startDate == 0`, `endDate == startDate`, or `uint64` timestamp overflow).

## 3. Vote-Escrow (`ve`) & Delegation Accounting

- **Conservation of Voting Power:** The sum of individual active lock voting powers should match global `totalVotingPower()` within bounded fixed-point integer rounding across deposits, withdrawals, splits, merges, and lock extensions.
- **Delegation Checkpointing:** Transfers, mints, and burns must keep delegated balances, delegatee checkpoints, and historical `getPastVotes()` binary-search indices monotonically ordered by timestamp/block.
- **Same-Block Deposit/Exit Guards:** Ensure flash-deposit -> vote/claim -> immediate exit cannot occur within a single block or epoch.
