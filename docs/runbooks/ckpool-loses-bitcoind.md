# ckpool losing bitcoind connection

## Symptom

- LAN miners show zero hashrate or repeated reconnects.
- `ckpool` logs: RPC timeout, connection refused, or authorization failure to `127.0.0.1:8332`.
- `aegis-status` may still show the miner host up while Bitcoin Core is red.

## Check

```sh
systemctl status bitcoind ckpool --no-pager
bitcoin-cli getblockchaininfo
ss -lnt | grep 8332          # expect localhost only
journalctl -u ckpool -u bitcoind -n 80 --no-pager
```

Confirm:

- `bitcoind` is running, RPC is bound to localhost, and the node is not in initial block download.
- `ckpool` uses the same RPC user as Core (`rpcauth`), with the password only in the live config.
- Stratum is still LAN-only; a connection failure is not "fixed" by opening the port to the internet.

## Fix

1. Restore `bitcoind` first (process, disk, sync). `ckpool` cannot mint work without a current node. See [bitcoind-electrs-sync-or-disk.md](bitcoind-electrs-sync-or-disk.md).
2. If Core is healthy and RPC auth fails, restore the matching `rpcauth` / ckpool RPC secret from the `age` backup. Restart `ckpool` after Core accepts RPC.
3. If Core is healthy and RPC works but `ckpool` is wedged, restart `ckpool` only.
4. Point miners at `stratum+tcp://<lan-ip>:3333` on `primary-host`. Confirm the host firewall still allows 3333 from the LAN subnet only.

## Verify

- `bitcoin-cli getblockchaininfo` is current.
- `ckpool` logs show a successful RPC connection and new work.
- A LAN miner submits shares. No stratum listener on a public interface.
- `aegis-status` Bitcoin section is green.

## Prevent

- Start order: `bitcoind` before `ckpool` (systemd `After=` / `Requires=`).
- Keep RPC on localhost; never publish 8332.
- Monitor Core sync and disk; those fail `ckpool` before the pool process itself dies.
- After Core upgrades, confirm RPC before leaving miners unattended.
