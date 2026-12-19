# Authentik / FIDO2 hardware-key lockout recovery

## Symptom

- Browser SSO loops or rejects the hardware key.
- SSH to `primary-host` or `edge-vps` asks for a key that the client will not sign.
- The operator cannot reach Authentik admin to enroll a replacement key.
- A travel laptop offers the wrong identity or the desktop agent refuses the resident `ed25519-sk` key.

## Check

1. Confirm the hardware key is the enrolled one, seated, and that the browser or `ssh` is allowed to talk to it (touch / PIN as configured).
2. On a client that can still authenticate:

```sh
ssh -v -o IdentitiesOnly=yes -o IdentityAgent=none -i /path/to/id_ed25519_sk operator@primary-host
```

3. From a working session, check Authentik containers and the outpost path:

```sh
docker compose ps
docker compose logs authentik-server --tail 80
```

4. Distinguish **key / client failure** from **Authentik down**. If `https://auth.example.com` does not load, fix Caddy / Authentik first ([caddy-tls-certificate.md](caddy-tls-certificate.md)).

Do not paste recovery codes, key handles, or enrollment QR payloads into chat.

## Fix

**Client / agent issue (Authentik still up)**

- Use the spare enrolled hardware key.
- For SSH, pin the resident key: `IdentitiesOnly yes` and `IdentityAgent none` in the host stanza so a desktop agent cannot intercept `ed25519-sk`.
- Retry the browser with the spare key.

**Locked out of Authentik, spare key unavailable**

1. Use the offline recovery path: decrypt the `age`-encrypted recovery document from USB media on a trusted machine.
2. Follow the stored break-glass steps (console or already-authorized session) to enroll a new FIDO2 device.
3. Revoke the lost key in Authentik and in `authorized_keys` on each host.
4. Re-enroll a second hardware key before closing the incident.

**Authentik data loss**

- Restore Authentik Postgres and `/data` from the verified backup set ([operations.md](../operations.md)). Confirm FIDO2 devices still appear after restore.

## Verify

- Interactive login to Authentik with the remaining (or newly enrolled) hardware key succeeds.
- A forward-auth app (`files.example.com`) completes SSO.
- SSH with the FIDO2 key succeeds from the travel laptop using the pinned identity.
- The lost key no longer authenticates.

## Prevent

- Keep two hardware keys enrolled; store the spare separately from the daily key.
- Keep `age`-encrypted recovery docs on offline USB, with `SHA256SUMS`.
- SSH configs on travel machines pin `IdentityFile`, `IdentitiesOnly yes`, and `IdentityAgent none` for FIDO2 hosts.
- Scoped app passwords stay on automation accounts; they are not a backdoor into the interactive admin user.
