# UUPS & Proxy Upgrade Invariants

General-purpose audit checklist for upgradeable EVM proxy architectures (UUPS / ERC-1822, Transparent Proxy, ERC-1967, and ERC-2535 Diamond).

## 1. Implementation Locking & Initialization

- Confirm every implementation constructor invokes `_disableInitializers()` so no external actor can initialize the logic contract directly and trigger `delegatecall` or ownership-takeover paths.
- Confirm proxy deployment and `initialize(...)` execute atomically inside the factory or setup contract to prevent initialization front-running.
- Confirm `reinitializer(n)` / post-upgrade migration functions are explicitly access-controlled (`onlyOwner` / DAO upgrade permission) rather than left externally callable after an upgrade.

## 2. Storage Layout & Slot Hygiene

- Verify base contract inheritance order is preserved across upgrades (`forge inspect <Contract> storage-layout`).
- Verify every newly added state variable (accounting for struct packing and nested mappings) is matched by an exact reduction in `uint256[N] private __gap`.
- When using ERC-7201 namespaced storage, independently recompute every storage slot constant from its namespace string (`keccak256(abi.encode(uint256(keccak256(id)) - 1)) & ~bytes32(uint256(0xff))`).
- For ERC-2535 Diamonds, check for function selector clashes across facets and ensure `diamondCut` cannot leave orphaned selectors pointing to deprecated facets.

## 3. Upgrade Authorization & Timelock Safety

- Verify `_authorizeUpgrade(address newImplementation)` is protected by governance / multisig / timelock roles, never a single unguarded deployer EOA in production.
- Check rollback and emergency-pause interactions: ensure pausing a core contract does not permanently block the governance path needed to unpause or execute a fix.
