# Hardening checklist

- [ ] Firewall: allow only 22 (ideally restricted to your tailnet after setup), 80, 443/tcp, 443/udp.
- [ ] SSH: keys only, no root login, no password auth. Consider reaching SSH only over the tailnet.
- [ ] `.env` is mode 600 and in `.gitignore`. Back up secrets in a password manager, not the repo.
- [ ] Pin image tags (done in `.env.example`) and update on a schedule; read release notes for Authentik and Headscale before upgrading.
- [ ] Back up the Docker volumes: Authentik Postgres, Headscale (`db.sqlite` and the noise key), ntfy `user.db`, BTCPay data. Test a restore.
- [ ] ntfy: `auth-default-access: deny-all` (set), separate write-only tokens for automation.
- [ ] Headscale: write an ACL policy before you have more than a handful of nodes; keys expire; remove old nodes.
- [ ] Bitcoin RPC: bind only to what BTCPay needs, use `rpcauth`, never expose 8332 publicly.
- [ ] Authentik: enforce MFA for admins; use a policy on each application.
- [ ] The Authentik worker in the upstream compose can mount the Docker socket for managed outposts. This reference leaves it off; add it back only if you need that feature, and understand it grants root-equivalent access.
