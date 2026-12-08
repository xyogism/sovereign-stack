# Putting an app behind Authentik with Caddy

The Caddyfile protects `files.example.com` with `forward_auth`. Caddy asks Authentik "is this visitor logged in?" for every request and redirects to the login page if not.

1. In Authentik: **Applications > Applications > Create with provider**.
2. Name it "Files", slug `files`. Provider type: **Proxy**, mode **Forward auth (single application)**, external host `https://files.example.com`.
3. **Applications > Outposts**: edit the built-in **authentik Embedded Outpost** and add the Files application to it.
4. (Recommended) Create a policy or group binding so that only your user or group can open the app.
5. Reload Caddy: `docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile`.

To protect another app, add a Proxy provider for its hostname, add it to the outpost, and copy the `files.example.com` block in the Caddyfile with the new upstream.

Notes
- The embedded outpost is served by the Authentik server on port 9000, which is why the Caddyfile reverse-proxies `/outpost.goauthentik.io/*` there.
- Apps that have their own OIDC support (BTCPay, Grafana, and others) are better integrated with an OAuth2/OpenID provider in Authentik than with forward auth.
