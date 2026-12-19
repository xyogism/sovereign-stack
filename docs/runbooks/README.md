# Runbooks

Each playbook follows **Symptom → Check → Fix → Verify → Prevent**. Commands use placeholder hosts and paths. Privileged steps run over SSH with a FIDO2 key, not from the monitoring dashboard.

| Runbook | When |
|---|---|
| [bitcoind-electrs-sync-or-disk.md](bitcoind-electrs-sync-or-disk.md) | Node or index out of sync, or disk full |
| [ckpool-loses-bitcoind.md](ckpool-loses-bitcoind.md) | Solo pool loses the local node |
| [authentik-fido2-lockout.md](authentik-fido2-lockout.md) | Hardware-key lockout |
| [caddy-tls-certificate.md](caddy-tls-certificate.md) | TLS certificate failure |
| [power-loss-unattended-boot.md](power-loss-unattended-boot.md) | Power loss and unattended boot order |
