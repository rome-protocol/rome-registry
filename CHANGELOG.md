# Changelog

## 0.4.0

### Removed

- Breaking: `getAlts(chainId)` is removed, and the per-chain `alts.json` files are no longer published. Rome sends Solana v1 transactions and uses no address lookup tables, so the data had no use. If your code calls `getAlts`, delete the call.
