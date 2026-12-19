# bitcoind / electrs out of sync or disk full

## Symptom

- Wallets cannot sync or broadcast.
- `aegis-status` shows Bitcoin Core or `electrs` red: RPC down, initial block download, or index behind.
- `ckpool` stops handing out work (see [ckpool-loses-bitcoind.md](ckpool-loses-bitcoind.md)).
- Writes fail; logs mention `No space left on device` or database errors.

## Check

On `primary-host`:

```sh
df -h
bitcoin-cli getblockchaininfo
bitcoin-cli getnetworkinfo
systemctl status bitcoind electrs --no-pager
journalctl -u bitcoind -u electrs -n 80 --no-pager
```

Confirm:

- Root and data volumes have free space (leave headroom for the archival chain and the `electrs` index).
- `bitcoind` RPC answers on localhost.
- `blocks` vs `headers`, `initialblockdownload`, and peer count.
- `electrs` is running and its index height is catching Core.

Do not dump wallet files, cookies, or RPC passwords into tickets or chat.

## Fix

**Disk full**

1. Stop `electrs` first if the index volume is the one that filled, so it does not keep writing.
2. Free space that is safe to remove: old logs, unused Docker images, leftover IBD debris. Do not delete `blocks/` or `chainstate/` unless you intend a resync.
3. If the archival volume cannot grow, move the data directory to a larger volume, update the unit / config paths, and start Core before the index.

**Out of sync, disk healthy**

1. Confirm `bitcoind` has outbound peers and is not stuck on a corrupt block.
2. Let Core finish IBD or catch-up before expecting `electrs` to finish.
3. If `electrs` is wedged after Core is current, restart `electrs` only. Rebuild the index only if logs show index corruption.

**RPC auth or bind mistakes**

- RPC stays on `127.0.0.1`. Restore `rpcauth` from the offline `age` backup if the live config was lost. Do not paste credentials into the runbook copy.

## Verify

```sh
bitcoin-cli getblockchaininfo   # initialblockdownload false; blocks ~= headers
# electrs: index height matches Core; a wallet can sync
df -h                           # free space above the alert threshold
```

`aegis-status` shows Core and `electrs` green. `ckpool` reconnects if it was waiting on RPC.

## Prevent

- Alert on disk use before the volume is full (node + index + Docker).
- Keep `electrs` and `bitcoind` on monitored volumes; include both in the read-only dashboard.
- After upgrades, confirm Core is current before declaring the index healthy.
- Document data-directory paths in the offline recovery notes (`age`-encrypted), not in this repository.
