# sovereign-stack

A sanitized, working reference for a **self-hosted, sovereign VPS stack**: your own tailnet, your own login, your own push notifications, your own Bitcoin payments, and your own files, behind one reverse proxy with automatic HTTPS. Every domain here is `example.com`; every secret is a placeholder.

I run this pattern for my own infrastructure and for the AI agents that work on it. It is here so that the next person does not have to rediscover the sharp edges.

*Built with Grok: the configs and docs were drafted with Grok-powered agents and checked against upstream docs.*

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

- [docs/setup.md](docs/setup.md): bring-up order, creating your first tailnet user and joining devices, ntfy users and tokens.
- [docs/authentik-sso.md](docs/authentik-sso.md): the proxy provider and embedded outpost that `forward_auth` needs.
- [docs/hardening.md](docs/hardening.md): what to lock down before you rely on it.

## Principles

1. **Everything private by default.** ntfy denies all access until you grant it; admin apps sit behind SSO; internal services are never published to the host.
2. **Own the control plane.** Headscale instead of a hosted coordination server; your own node behind BTCPay.
3. **Boring, pinned, inspectable.** Plain compose files, pinned image tags, no magic scripts.

These configs were checked for syntax but not deployed as-is from this repo. Treat them as a reference and read upstream docs for each project before you expose anything.

## License

MIT
