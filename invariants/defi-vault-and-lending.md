# DeFi Vault & Lending Invariants

Checklist for ERC-4626 vaults, lending/borrowing markets, and reward distributors.

## 1. Share Accounting & Rounding Direction

- Favor the protocol on every conversion:
  - `deposit` / `mint`: round shares **down** (or assets required **up**).
  - `withdraw` / `redeem`: round assets out **down** (or shares burned **up**).
- Test first-depositor / donation inflation attacks: check whether virtual shares/assets (`_decimalsOffset`) or dead shares are enforced and whether `totalAssets()` reads `balanceOf(address(this))` directly vs. internal accounting.

## 2. Token Integration Edge Cases

- **Fee-on-transfer tokens:** Compare `balanceBefore` and `balanceAfter` around `safeTransferFrom` if arbitrary ERC-20s are permitted, or explicitly revert on balance mismatch.
- **Non-standard return values:** Use `SafeERC20` for `transfer`, `transferFrom`, and `approve` (handle USDT-style zero-before-nonzero `approve` requirements).
- **Decimals & rebasing:** Confirm assumptions on 18-decimal precision (e.g., USDC 6 decimals, WBTC 8 decimals) and rebasing collateral balances.

## 3. Lending, Oracles & Liquidations

- Oracle staleness & sequencer checks: validate `updatedAt`, `answeredInRound >= roundId`, `price > 0`, and L2 sequencer uptime grace periods.
- Bad debt socialization: verify whether liquidating an underwater position leaves unbacked dust debt or reverts when collateral is insufficient to cover the liquidation bonus.
- Read-only reentrancy: verify external view functions (`getPricePerShare`, `get_virtual_price`, `totalAssets`) cannot be queried mid-callback while balances and total supply are temporarily out of sync.
