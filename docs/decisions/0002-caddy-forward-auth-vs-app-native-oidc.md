# ADR 0002: Caddy forward-auth vs app-native OIDC

- **Status:** Accepted
- **Date:** 2026-12

## Context

Several apps need a login gate. Authentik can speak OIDC to apps that support it, or sit behind Caddy `forward_auth` for apps that only understand HTTP.

filebrowser in this repository has no first-class OIDC integration in the reference setup. BTCPay and similar apps can use OAuth2 / OpenID directly. Putting every app on one mechanism would either skip SSO for OIDC-capable apps or force a weaker session model onto apps that already speak OpenID.

## Decision

- **Default gate for apps without OIDC:** Caddy `forward_auth` to Authentik's embedded outpost (`/outpost.goauthentik.io/auth/caddy`). The Files virtual host in [`caddy/Caddyfile`](../../caddy/Caddyfile) is the reference.
- **Apps with native OIDC:** integrate an Authentik OAuth2/OpenID provider. Do not wrap those apps in forward-auth as the primary login.
- **Apps with their own auth (ntfy):** leave application auth in place. ntfy is deny-all by default; SSO in front of it would break token clients.

The edge Caddy is the auth edge for public hostnames. Setup steps for the proxy provider are in [authentik-sso.md](../authentik-sso.md).

## Consequences

- One identity provider, two integration styles, chosen per app.
- Forward-auth depends on Authentik and the outpost path being healthy. If Authentik is down, gated apps fail closed (redirect / 401), which is the desired failure mode.
- Each new hostname needs an explicit Caddy block and, for forward-auth, an Authentik application bound to the outpost.

## Alternatives considered

- **Forward-auth everywhere:** simpler Caddyfile; worse fit for OIDC apps and token APIs.
- **App-native logins only:** no shared session; more passwords to rotate.
- **VPN-only admin UIs with no SSO:** useful as a second layer; insufficient as the only gate for browser apps.
