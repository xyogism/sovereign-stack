# Architecture

Operated topology for the sovereign stack. Hostnames, addresses, and domains below are placeholders.

This repository ships the sanitized control-plane compose files. Live production splits the public edge from the primary host, joins them on a Headscale mesh, and keeps mining and monitoring in the companion repositories.

## System diagram

```
                         Internet
                             |
                     +-------+--------+
                     |    edge-vps    |   public plane
                     |  Caddy :80/443 |   TLS + reverse proxy + auth edge
                     |  Headscale     |   tailnet control (hs.example.com)
                     +-------+--------+
                             |
              WireGuard / Headscale mesh (private plane)
                             |
         +-------------------+-------------------+
         |                                       |
  operator devices                         +-----+------+
  (travel-laptop,                          | primary-host|
   phone, ...)                             |             |
                                           | Caddy       |  LAN / tailnet TLS
                                           | Authentik   |  SSO, FIDO2
                                           | bitcoind    |  archival node
                                           | electrs     |  wallet index
                                           | ckpool      |  LAN-only stratum
                                           | Docker apps |  ntfy, files, BTCPay
                                           | aegis-status|  read-only monitor
                                           +------+------+
                                                  |
                                           LAN stratum :3333
                                                  |
                                           +------+------+
                                           | LAN miners  |
                                           +-------------+

  offline USB  --->  age-encrypted secrets, keys, recovery docs,
                     compressed DB dumps, SHA256SUMS
```

```mermaid
flowchart TB
  subgraph public["Public plane"]
    inet[Internet]
    edge["edge-vps<br/>Caddy TLS + auth edge<br/>Headscale control"]
  end

  subgraph mesh["Private mesh"]
    hs["Headscale / WireGuard tailnet"]
  end

  subgraph primary["Primary host"]
    caddyP["Caddy"]
    auth["Authentik + FIDO2"]
    btc["bitcoind archival"]
    el["electrs"]
    pool["ckpool LAN-only"]
    apps["Dockerized apps"]
    mon["aegis-status read-only"]
  end

  subgraph lan["LAN"]
    miners["LAN miners"]
  end

  subgraph offline["Offline"]
    usb["USB media<br/>age-encrypted backups"]
  end

  devices["Operator devices"]

  inet --> edge
  edge --> hs
  devices --> hs
  hs --> caddyP
  caddyP --> auth
  caddyP --> apps
  btc --> el
  btc --> pool
  miners --> pool
  mon -.-> btc
  mon -.-> el
  mon -.-> apps
  usb -.-> primary
  usb -.-> edge
```

## Network planes

| plane | reachability | services |
|---|---|---|
| Public | Internet, ports 80/443 (and 443/udp) on `edge-vps` | Caddy TLS termination, Headscale login server, public hostnames (`hs.`, `auth.`, `ntfy.`, `pay.`, `files.` on `example.com`) |
| Mesh | Headscale-coordinated WireGuard | Operator SSH, private app access, monitoring web view bound to the tailnet address |
| Primary host | Tailnet and LAN; not a public origin | `bitcoind`, `electrs`, `ckpool`, Authentik, Caddy, Docker apps, `aegis-status` |
| LAN | Local subnet only | Miners speak stratum to `ckpool`; RPC stays on localhost |
| Offline | Unplugged USB | `age`-encrypted backup set |

Headscale must be reachable from the public internet so a device can join the tailnet before it has a mesh address. Everything else prefers the mesh or the LAN.

The reference Caddyfile in [`caddy/Caddyfile`](../caddy/Caddyfile) shows the hostname split. In production the edge proxy terminates public TLS and forwards to backends on the mesh; the primary host runs Caddy for local and tailnet virtual hosts.

## Trust boundaries

1. **Internet → edge-vps.** Only Caddy and the Headscale HTTPS endpoint are published. SSH on the edge is key-only and, after bring-up, preferably tailnet-only.
2. **Edge → mesh.** The edge proxy may reach Authentik and private apps on `primary-host` over the tailnet. Headscale ACLs decide which nodes can talk to which ports.
3. **Mesh → primary-host.** Operator devices authenticate with FIDO2 hardware keys. Automation uses scoped app passwords, never the interactive admin login.
4. **LAN → ckpool.** Stratum is bound to the LAN. The router does not forward the stratum port. `bitcoind` RPC stays on `127.0.0.1`.
5. **Monitoring → host.** `aegis-status` reads service state. It does not restart units, read secrets, or bind to all interfaces.
6. **Host → offline media.** Backups leave the machine as `age` ciphertext. Restore requires the offline identity and a verified `SHA256SUMS` manifest.

## Service roles

| service | where it runs | role |
|---|---|---|
| Headscale | `edge-vps` | Self-hosted tailnet control, MagicDNS |
| Caddy (edge) | `edge-vps` | Public TLS, reverse proxy, `forward_auth` |
| Caddy (host) | `primary-host` | Local / tailnet reverse proxy |
| Authentik | `primary-host` | SSO, FIDO2 for interactive users |
| ntfy | Docker on `primary-host` | Private push; deny-all until granted |
| filebrowser | Docker on `primary-host` | Files UI behind Authentik |
| BTCPay Server | Docker on `primary-host` (optional) | Payments against local `bitcoind` |
| `bitcoind` | `primary-host` | Archival full node, RPC on localhost |
| `electrs` | `primary-host` | Electrum index for private wallets |
| `ckpool` | `primary-host` | Solo-mining stratum, LAN only |
| `aegis-status` | `primary-host` | Read-only dashboard |
| Backup media | offline USB | `age` ciphertext + checksums |

## Boot and availability

`primary-host` uses an unencrypted ext4 root filesystem so the machine comes back without a passphrase after power loss. systemd user lingering keeps user services (including the monitoring web view) available without an interactive login. Core order after boot: network, `bitcoind`, `electrs`, `ckpool`, Docker, Caddy / Authentik, then monitoring. See [runbooks/power-loss-unattended-boot.md](runbooks/power-loss-unattended-boot.md).

Backups and secrets are `age`-encrypted. Interactive authentication is FIDO2. Root-disk encryption is intentionally omitted on the primary host; that is a boot-availability choice, documented here so it is not mistaken for full-disk encryption.

## Related docs

- Decision records: [decisions/](decisions/)
- Operations (backup, restore, updates): [operations.md](operations.md)
- Companion mining stack: [solo-mining-stack](https://github.com/xyogism/solo-mining-stack)
- Companion monitoring: [aegis-status](https://github.com/xyogism/aegis-status)
