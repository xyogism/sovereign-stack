# sovereign-stack

Operated-system case study for a **self-hosted Bitcoin, infrastructure, and operations stack**: own tailnet, own login, own push notifications, own Bitcoin node and payments, own files, behind reverse proxies with automatic HTTPS. Every domain in this repository is `example.com`. Every secret is a placeholder.

This is the live pattern I operate. Companion repositories hold the mining and monitoring pieces:

- [solo-mining-stack](https://github.com/xyogism/solo-mining-stack): archival `bitcoind`, LAN-only `ckpool`, miner on the LAN
- [aegis-status](https://github.com/xyogism/aegis-status): read-only status dashboard (no sudo, no control surface)

*Built with Grok: the configs and docs were drafted with Grok-powered agents and checked against upstream docs.*

## What runs in production

Live production is split across two machines plus offline media.

| plane | host | what runs |
|---|---|---|
| Public edge | `edge-vps` | Headscale control server, Caddy reverse proxy and auth edge (TLS, `forward_auth`) |
| Private mesh | Headscale / WireGuard | Tailnet between operator devices, `edge-vps`, and `primary-host` |
| Primary host | `primary-host` | Archival `bitcoind`, `electrs`, LAN-only `ckpool`, Caddy, Authentik, Dockerized apps (ntfy, filebrowser, optional BTCPay), read-only monitoring |
| LAN | miners | Stratum to `ckpool` on `primary-host` only |
| Offline | USB media | `age`-encrypted secrets, keys, recovery docs, compressed DB dumps, `SHA256SUMS` |

The compose files in this repository are the sanitized, inspectable reference for the control-plane services (Caddy, Headscale, Authentik, ntfy, filebrowser, optional BTCPay). Production uses the same services and the same trust split; private values stay off-repo. Mining configs live in [solo-mining-stack](https://github.com/xyogism/solo-mining-stack). Monitoring lives in [aegis-status](https://github.com/xyogism/aegis-status).

**Encryption and authentication, stated precisely:** backups and secrets are `age`-encrypted. Interactive login uses FIDO2 / hardware keys (Authentik and SSH). The primary host intentionally uses an **unencrypted ext4 root disk** so it boots unattended after power loss, with systemd user lingering enabled. There is no full-disk encryption on that root volume.

```
                 Internet
                    |
              +-----------+            hs.example.com     -> Headscale (tailnet control server)
              |   Caddy   |  80/443    auth.example.com   -> Authentik (SSO)
              | auto-HTTPS|            ntfy.example.com   -> ntfy (push notifications)
              +-----+-----+            pay.example.com    -> BTCPay Server (optional)
                    |                  files.example.com  -> filebrowser, behind Authentik
          docker network "backend"
```

The diagram above is the control-plane slice this repository ships. The full operated topology (edge VPS, mesh, primary host, LAN miners, offline backups) is in [docs/architecture.md](docs/architecture.md).

| piece | role | files |
|---|---|---|
| **Caddy** | reverse proxy, automatic Let's Encrypt, `forward_auth` to Authentik | [`caddy/Caddyfile`](caddy/Caddyfile) |
| **Headscale** | self-hosted Tailscale control server with MagicDNS | [`headscale/config.yaml`](headscale/config.yaml) |
| **Authentik** | SSO / identity provider (server, worker, Postgres) | [`compose.yml`](compose.yml), [docs](docs/authentik-sso.md) |
| **ntfy** | self-hosted push notifications, private by default | [`ntfy/server.yml`](ntfy/server.yml) |
| **BTCPay Server** | Bitcoin payments against your own node | [`compose.btcpay.yml`](compose.btcpay.yml) |
| **filebrowser** | files in a browser, SSO-protected | [`compose.yml`](compose.yml) |

## Quick start

```sh
git clone https://github.com/xyogism/sovereign-stack && cd sovereign-stack
cp .env.example .env                       # fill in secrets: openssl rand -base64 36
grep -rl example.com . | xargs sed -i 's/example\.com/your-domain.tld/g'
# point DNS A/AAAA records for hs., auth., ntfy., pay., files. at your server
docker compose up -d
# optional, if you run Bitcoin Core on this host:
docker compose -f compose.yml -f compose.btcpay.yml up -d
```

Then follow the one-time setup: [docs/setup.md](docs/setup.md).

## Docs

Bring-up and hardening (this repository):

- [docs/setup.md](docs/setup.md): bring-up order, creating your first tailnet user and joining devices, ntfy users and tokens.
- [docs/authentik-sso.md](docs/authentik-sso.md): the proxy provider and embedded outpost that `forward_auth` needs.
- [docs/hardening.md](docs/hardening.md): what to lock down before you rely on it.

Operated-system case study:

- [docs/architecture.md](docs/architecture.md): system diagram, trust boundaries, network planes.
- [docs/decisions/](docs/decisions/): architecture decision records.
- [docs/runbooks/](docs/runbooks/): Symptom → Check → Fix → Verify → Prevent playbooks.
- [docs/operations.md](docs/operations.md): `age`-encrypted backup and restore, remote VPS pulls, update cadence.
- [docs/postmortems/](docs/postmortems/): blameless write-ups of sanitized ops incidents.

## Principles

1. **Everything private by default.** ntfy denies all access until you grant it; admin apps sit behind SSO; internal services are never published to the host.
2. **Own the control plane.** Headscale instead of a hosted coordination server; your own node behind BTCPay, `electrs`, and `ckpool`.
3. **Boring, pinned, inspectable.** Plain compose files, pinned image tags, no magic scripts.
4. **Monitoring cannot change the system.** Read-only dashboards stay off the privileged operations path.
5. **Unattended recovery after power loss.** Unencrypted ext4 root, user lingering, documented boot order.

## License

MIT
