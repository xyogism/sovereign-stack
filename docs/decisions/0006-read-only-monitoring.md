# ADR 0006: Read-only monitoring separated from privileged operations

- **Status:** Accepted
- **Date:** 2026-12

## Context

The primary host runs a Bitcoin node, an index, Docker apps, and the tailnet client. Operators need to see sync state, disk, containers, and unexpected listeners. A monitoring agent with restart rights, secret access, or a public bind becomes a second control plane.

## Decision

Use **[aegis-status](https://github.com/xyogism/aegis-status)** as the read-only dashboard:

- No sudo, no restarts, no buttons that change state.
- Does not read `.env` files, wallets, keys, cookies, or container environment variables.
- Docker inspection uses a fixed field list (name, state, health, restarts, image).
- The web view binds to the tailnet address (or localhost), never `0.0.0.0` or the LAN.
- Runs as a user service; lingering keeps it up after boot without an interactive session.

Privileged operations (restarts, config edits, restores, ACL changes) stay on an SSH session with a FIDO2 key, following a runbook.

## Consequences

- A compromised dashboard process cannot rotate credentials or bounce `bitcoind`.
- Operators still need a separate path to act. Runbooks name the check commands; they do not grant the dashboard write access.
- Monitoring gaps (a probe timeout, a missing binary) show as failed rows rather than silent success.

## Alternatives considered

- **Full monitoring stack with agents and auto-remediation:** more coverage; larger attack surface. Out of scope for this host.
- **SSH in and run ad-hoc commands only:** works in an incident; too slow for routine watch.
- **Expose the dashboard on the LAN:** easier on a phone at home; rejected so the view stays on the mesh.
