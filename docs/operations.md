# Operations

Backup, restore, remote pulls, and update cadence for the operated stack. Paths and hostnames are placeholders. Live secrets stay in mode-600 files and in `age` ciphertext, never in git.

Related: [architecture.md](architecture.md), [hardening.md](hardening.md), [runbooks/](runbooks/).

## What is protected

| class | examples | where it lives at rest |
|---|---|---|
| Secrets and keys | `.env` values, Headscale noise key, SSH / FIDO2 recovery material, app passwords | `age`-encrypted files |
| Recovery docs | break-glass steps, enrolled-key inventory, expected tailnet names | `age`-encrypted files |
| Databases | Authentik Postgres, Headscale SQLite, ntfy `user.db`, BTCPay Postgres | compressed dumps, then `age` |
| Integrity | per-file hashes | `SHA256SUMS` next to the ciphertext |

The primary host root disk is unencrypted ext4 so the machine boots unattended after power loss. That choice does not apply to backups: backup payloads are `age`-encrypted. Interactive access remains FIDO2.

## Backup set (offline USB)

Offline USB media holds:

1. `age`-encrypted secrets, keys, and recovery documents
2. Compressed database dumps
3. A `SHA256SUMS` manifest covering the ciphertext files

The USB stays unplugged except during a backup or restore. It is not a boot device and not a live secrets store.

### Create a backup

On a trusted machine, with the `age` recipient public key (the private identity stays offline):

```sh
# compressed dumps (examples; adjust container names to the live compose project)
docker compose exec -T authentik-db pg_dump -U authentik authentik | gzip > authentik.sql.gz
docker compose exec -T headscale cat /var/lib/headscale/db.sqlite > headscale.db
# ntfy user.db and BTCPay dumps follow the same pattern

tar -czf secrets-and-recovery.tar.gz <secret-files> <recovery-docs>
age -r <age-recipient> -o secrets-and-recovery.tar.gz.age secrets-and-recovery.tar.gz
age -r <age-recipient> -o authentik.sql.gz.age authentik.sql.gz
# repeat age for each dump

sha256sum *.age > SHA256SUMS
```

Copy the `.age` files and `SHA256SUMS` to the USB. Wipe the plaintext dumps and tarball from the working directory.

### Verify the backup

```sh
sha256sum -c SHA256SUMS
age -d -i <age-identity> -o /tmp/restore-test.sql.gz authentik.sql.gz.age
gzip -t /tmp/restore-test.sql.gz
```

A backup that has not been checksum-verified and decrypt-tested is not a backup. Decrypt tests use a scratch directory; shred the plaintext afterward.

### Restore

1. Confirm `SHA256SUMS` on the USB.
2. Decrypt with the offline `age` identity.
3. Stop the affected services.
4. Restore dumps into empty volumes (Authentik Postgres, Headscale SQLite + noise key, ntfy `user.db`, BTCPay as applicable).
5. Restore secrets to mode-600 files.
6. Start services in boot order ([runbooks/power-loss-unattended-boot.md](runbooks/power-loss-unattended-boot.md)).
7. Verify: Authentik login with FIDO2, Headscale node list, ntfy publish/subscribe, Bitcoin RPC if BTCPay was restored.

Headscale restore must include the noise key as well as `db.sqlite`. A database without the noise key will not speak to existing nodes.

## Remote VPS backup pulls

`edge-vps` holds Headscale state and Caddy certificate storage. Those volumes are pulled periodically to the operator workstation or `primary-host` over **SSH with a FIDO2 key**, then `age`-encrypted and added to the USB set.

```sh
ssh -o IdentitiesOnly=yes -o IdentityAgent=none -i ~/.ssh/id_ed25519_sk \
  <operator-user>@edge-vps '...'   # stream dumps; do not leave plaintext on the VPS disk longer than the pull
```

The pull account is not a shared password. After the pull, encrypt, checksum, and copy to USB using the same verify steps as above.

## Update and dependency-vetting cadence

Image tags in [`.env.example`](../.env.example) are pinned. Updates are deliberate.

| cadence | action |
|---|---|
| On each vendor release you intend to take | Read release notes for Headscale, Authentik, Caddy, ntfy, BTCPay / NBXplorer, Bitcoin Core, `electrs`, and `ckpool`. Skip unread upgrades. |
| Before changing a pin | Diff the compose / config change; confirm volume and env compatibility; note rollback (previous tag + last verified backup). |
| After the upgrade | Run the relevant runbook checks: TLS, SSO + FIDO2, Headscale login, `bitcoind` sync, `electrs` height, `ckpool` RPC, `aegis-status` green. |
| After any Tailscale client update | Confirm tailnet IP and **Use Tailscale DNS**. See [postmortems/mobile-tailscale-dns-toggle.md](postmortems/mobile-tailscale-dns-toggle.md). |
| Periodic | Pull `edge-vps` backups over SSH+FIDO2; refresh the USB set; `sha256sum -c SHA256SUMS`; decrypt-test one artifact. |

Do not float tags (`latest`) in production. Do not upgrade Headscale and Authentik in the same window unless the release notes require it; each has its own rollback.

## Access rules during operations

- Privileged work: SSH with FIDO2, runbooks, backups.
- Monitoring: `aegis-status` only; it does not apply updates or restore dumps.
- Automation: scoped app passwords / tokens, never the interactive admin login.
- Chat and tickets: placeholders only. No tailnet IPs, LAN IPs, real hostnames, private domains, usernames, keys, or recovery codes.
