# Setup

## 1. DNS and server
Create A/AAAA records for `hs`, `auth`, `ntfy`, `pay` and `files` pointing at your server. Open ports 80 and 443 (TCP) and 443 (UDP) only. Install Docker and the compose plugin.

## 2. Bring up the core
```sh
cp .env.example .env     # set DOMAIN and generate secrets with: openssl rand -base64 36
docker compose up -d
docker compose logs -f caddy      # watch certificates being issued
```

## 3. Headscale: your tailnet
```sh
docker compose exec headscale headscale users create me
docker compose exec headscale headscale preauthkeys create --user 1 --expiration 1h
```
On each device, install Tailscale, then:
```sh
tailscale up --login-server https://hs.example.com --authkey <the key>
```
With `magic_dns: true`, each device is reachable as `<hostname>.tailnet.example.com`. Keep `base_domain` different from the control server's domain.

## 4. Authentik: single sign-on
Open `https://auth.example.com/if/flow/initial-setup/` once to create the admin account, then follow [authentik-sso.md](authentik-sso.md).

## 5. ntfy: private push
```sh
docker compose exec ntfy ntfy user add --role=admin me
docker compose exec ntfy ntfy access me my-topic rw
docker compose exec ntfy ntfy token add me         # use this token from scripts and agents
```
Subscribe to `my-topic` from the ntfy mobile app, pointing it at `https://ntfy.example.com`. For agents, create a second user with write-only access to the topic (`ntfy access agents my-topic wo`), so a leaked agent credential cannot read your notifications.

## 6. BTCPay (optional)
Needs a Bitcoin Core node you control. Add an `rpcauth` line for BTCPay to `bitcoin.conf`, set `BITCOIN_RPC_USER` / `BITCOIN_RPC_PASSWORD` in `.env`, then `docker compose -f compose.yml -f compose.btcpay.yml up -d`. Create the admin account at `https://pay.example.com`. For a fully managed deployment with more options, see the official [btcpayserver-docker](https://github.com/btcpayserver/btcpayserver-docker).
