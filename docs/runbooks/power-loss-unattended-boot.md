# Power-loss unattended boot order

## Symptom

- Site power returns; `primary-host` is unreachable or only partly up.
- `bitcoind` is running but `electrs` or `ckpool` is not.
- User services (monitoring web view) are missing because lingering is off.
- Someone expects a disk passphrase prompt. This host does not use one.

## Check

The primary host uses an **unencrypted ext4 root** so it can boot with nobody at the console. That is intentional. Backups and secrets are still `age`-encrypted; interactive login is still FIDO2.

After the host answers on the LAN or tailnet:

```sh
uptime
findmnt /
systemctl is-system-running
systemctl --failed
loginctl show-user <operator-user> -p Linger
systemctl status bitcoind electrs ckpool docker caddy --no-pager
systemctl --user status aegis-web --no-pager
```

Confirm root is ext4 and mounted without a cryptsetup prompt. Confirm linger is `yes` for the operator user that owns user units.

## Fix

**Host did not boot**

1. Console or BMC: confirm firmware boot order and that the root filesystem is the unencrypted ext4 volume.
2. If the machine stops for a passphrase, the wrong disk or an unexpected encrypted volume is in the boot path. Do not "fix" availability by putting secrets on the root disk.

**Host booted, services missing**

Start in dependency order:

1. Network / tailnet client
2. `bitcoind` (wait until RPC answers)
3. `electrs`
4. `ckpool`
5. Docker (Authentik, ntfy, filebrowser, optional BTCPay)
6. Caddy
7. User lingering services (`aegis-web`)

```sh
sudo loginctl enable-linger <operator-user>
systemctl --user start aegis-web
```

Replace `<operator-user>` with the local account that owns the user units. Do not put the real account name in this repository.

**Edge VPS**

`edge-vps` must return as well: Caddy and Headscale. Without the edge, public login and ACME fail even if the primary host is healthy.

## Verify

- `primary-host` is reachable on the tailnet without a local login.
- Core RPC answers; `electrs` is catching or current; `ckpool` has a node connection.
- Docker apps are healthy; `https://hs.example.com` and `https://auth.example.com` serve valid TLS.
- `aegis-status` / `aegis-web` respond on the tailnet bind address.
- A controlled reboot (when safe) comes back in the same order with no console interaction.

## Prevent

- Keep the unencrypted ext4 root decision documented; do not enable full-disk encryption on this host without a new boot plan.
- `loginctl enable-linger` for the operator user; user units `WantedBy=default.target`.
- systemd units declare `After=` / `Requires=` so `ckpool` and `electrs` wait for `bitcoind`.
- UPS where available; after any power event, run this checklist before declaring the stack healthy.
- Edge and primary backups stay current so a disk failure is a restore, not a rebuild from memory. See [operations.md](../operations.md).
