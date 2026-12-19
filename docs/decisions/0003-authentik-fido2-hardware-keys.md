# ADR 0003: Authentik + FIDO2 hardware keys

- **Status:** Accepted
- **Date:** 2026-12

## Context

Interactive admin access (Authentik, SSH, recovery) needs phishing-resistant authentication. Passwords and TOTP still help, but a stolen password or a proxied TOTP prompt is enough to take the identity provider.

Non-interactive automation (ntfy tokens, backup pulls, health checks) cannot tap a hardware key.

## Decision

- **Interactive users:** Authentik with **FIDO2 / hardware keys** as the required factor for admin and SSO sessions.
- **SSH:** FIDO2 resident keys (`ed25519-sk`) where the client supports them. Host stanzas pin the intended identity (`IdentitiesOnly yes`) so a desktop agent cannot offer the wrong key. See [postmortems/fido2-ssh-agent-travel-laptop.md](../postmortems/fido2-ssh-agent-travel-laptop.md).
- **Automation:** scoped **app passwords** or service tokens with the smallest role that works (for example ntfy write-only for agents). App passwords are not a substitute for hardware-key login on interactive accounts.
- **Recovery:** a second enrolled hardware key and offline recovery documentation, stored as `age` ciphertext on USB media. Lockout steps: [runbooks/authentik-fido2-lockout.md](../runbooks/authentik-fido2-lockout.md).

## Consequences

- Losing every hardware key without the recovery path locks the operator out of SSO. That is accepted; recovery is rehearsed.
- Agents and scripts never receive the interactive admin credential.
- Travel laptops need an SSH config that does not depend on a desktop agent holding the resident key.

## Alternatives considered

- **Password + TOTP only:** easier recovery; weaker against phishing.
- **Hardware keys for automation:** not workable for unattended jobs.
- **Shared admin password in a vault for scripts:** rejected; scoped credentials only.
