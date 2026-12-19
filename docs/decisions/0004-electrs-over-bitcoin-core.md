# ADR 0004: electrs over local Bitcoin Core for private wallet indexing

- **Status:** Accepted
- **Date:** 2026-12

## Context

Wallets need address history, balances, and transaction broadcast. Querying a public Electrum server leaks the wallet's addresses and balances to that operator. Bitcoin Core RPC can serve a wallet, but Electrum-protocol clients expect an index, not raw Core RPC.

The primary host already runs an archival `bitcoind`. The index should be built from that node.

## Decision

Run **`electrs` against the local archival `bitcoind`**. Wallets point at the private Electrum endpoint on the tailnet or localhost. Public Electrum servers are not used for operator wallets.

`electrs` follows Core: if `bitcoind` is behind, out of disk, or RPC-unreachable, the index stalls. Disk and sync failures are handled in [runbooks/bitcoind-electrs-sync-or-disk.md](../runbooks/bitcoind-electrs-sync-or-disk.md).

## Consequences

- Wallet queries stay on infrastructure the operator controls.
- Disk use grows with the index. The archival node and the index share the same disk budget; monitoring watches free space.
- Initial index build is slow and I/O heavy. It is scheduled, not done during unrelated maintenance.
- `electrs` is a read path for wallets. It is not a substitute for Core consensus or for `ckpool` templates.

## Alternatives considered

- **Public Electrum servers:** no local disk cost; rejected for privacy.
- **Bitcoin Core wallet only:** fine for Core's own wallet; poor fit for Electrum-protocol clients.
- **Other indexers:** possible; `electrs` is the one operated here, checked by `aegis-status`.
