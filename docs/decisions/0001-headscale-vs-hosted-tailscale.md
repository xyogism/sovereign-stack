# ADR 0001: Headscale vs hosted Tailscale

- **Status:** Accepted
- **Date:** 2026-12

## Context

Operator devices, `edge-vps`, and `primary-host` need a private mesh. Tailscale clients are the practical WireGuard UX. The coordination server is the trust root: it admits nodes, assigns tailnet addresses, and serves MagicDNS.

Hosted Tailscale is simpler. It also puts node identity, ACL evaluation, and DNS policy on a third-party control plane.

## Decision

Run **Headscale** on `edge-vps` as the tailnet control server. Clients still use Tailscale apps, pointed at `https://hs.example.com`. MagicDNS uses a dedicated base domain (`tailnet.example.com`) that is not the control-server hostname.

TLS for the control server terminates at Caddy. Headscale listens on the private Docker network. Public DERP relays may carry encrypted traffic; they do not see plaintext.

## Consequences

- The operator owns node admission, key expiry, and the ACL policy file.
- Headscale availability becomes a production dependency: if the control server is down, existing tunnels can linger, but new logins and some rekeys fail.
- Client updates (desktop and mobile) must be treated as control-plane changes. See [postmortems/mobile-tailscale-dns-toggle.md](../postmortems/mobile-tailscale-dns-toggle.md).
- ACL host aliases and CIDRs must stay tight. Loose aliases recreate a flat network.

## Alternatives considered

- **Hosted Tailscale:** less to operate; rejected because the control plane would sit outside the stack.
- **Plain WireGuard:** full ownership, weaker device enrollment and DNS. Rejected for day-to-day operator use.
