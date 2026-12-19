# Caddy TLS certificate failure

## Symptom

- Browsers show certificate errors for `hs.example.com`, `auth.example.com`, or other public names.
- Tailscale clients cannot log in to Headscale because HTTPS to the control server fails.
- Caddy logs: ACME challenge failed, rate limited, or storage permission errors.

## Check

On the host that terminates public TLS (`edge-vps` in production; the compose host in the reference bring-up):

```sh
docker compose logs caddy --tail 120
docker compose exec caddy caddy environ
# DNS: A/AAAA for each public name still point at the edge
# Ports 80 and 443 (tcp) and 443/udp reach Caddy
```

Confirm:

- Public DNS matches the Caddyfile hostnames.
- Nothing else is bound to 80/443.
- The ACME account email in the Caddyfile is the placeholder `admin@example.com` in this repo; production uses the operator contact, stored off-repo.
- Clock on the host is correct (ACME and TLS both fail on a skewed clock).

## Fix

1. Restore DNS and firewall so HTTP-01 / TLS-ALPN can complete.
2. Fix Caddyfile syntax, then reload:

```sh
docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile
```

3. If the certificate store is corrupt, stop Caddy, restore the `caddy_data` volume from backup if you have a known-good copy, or remove only the broken cert material and let Caddy re-issue. Avoid wiping the volume unless re-issue is acceptable (rate limits apply).
4. If Authentik is the failing hostname, remember Headscale login and SSO both depend on edge TLS. Restore `hs.example.com` first so operators can still reach the mesh.

## Verify

```sh
curl -fsSI https://hs.example.com
curl -fsSI https://auth.example.com
```

Browsers show a valid certificate. A Tailscale client can reach the login server. Forward-auth apps redirect to Authentik over HTTPS.

## Prevent

- Monitor certificate expiry and Caddy container health (read-only dashboard plus an external HTTPS check).
- Keep ports 80/443 mapped only to Caddy.
- Pin the Caddy image tag; read release notes before upgrades.
- After DNS changes, wait for propagation before forcing repeated ACME attempts.
