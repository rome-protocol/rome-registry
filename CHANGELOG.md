# Changelog

## 0.4.0

### Added

- `getAgglayerDeployment(chainId)`: Rome's own test AggLayer deployment on Sepolia (Hadrian).
- Rubicon (7531) token list: SOL, ETH, OKB, USDT, WBTC.

### Removed

- Breaking: `getAlts(chainId)` is removed, and the per-chain `alts.json` files are no longer published. Rome sends Solana v1 transactions and uses no address lookup tables, so the data had no use. If your code calls `getAlts`, delete the call.
