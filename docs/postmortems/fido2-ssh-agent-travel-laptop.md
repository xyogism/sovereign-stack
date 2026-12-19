# Postmortem: FIDO2 SSH key refused on a travel laptop

- **Status:** Resolved
- **Impact:** Operator SSH from `travel-laptop` to mesh hosts failed during an ACL tightening window. No data loss. Production services stayed up.

## Summary

A resident FIDO2 SSH key (`ed25519-sk`) on `travel-laptop` was refused because the desktop SSH agent intercepted the identity and would not complete the hardware-key operation. The same window included tightening Headscale ACL CIDR host aliases, which removed a previously loose path and made the SSH failure obvious. Access returned after the client SSH config pinned the hardware key and stopped consulting the desktop agent.

## What happened

1. Headscale ACL host aliases were being narrowed from broad CIDR shortcuts to explicit hosts. That work was intentional and reduced lateral reach.
2. From `travel-laptop`, SSH to a mesh host failed. The resident `ed25519-sk` key was present, but the desktop agent was in the path and refused the key.
3. Other factors (network, `sshd`, authorized keys) were checked. The failure followed the agent, not the server.
4. The host stanza was updated to:

```
Host primary-host
  HostName <tailnet-ip>
  User <operator-user>
  IdentityFile ~/.ssh/id_ed25519_sk
  IdentitiesOnly yes
  IdentityAgent none
```

5. With `IdentitiesOnly yes` and `IdentityAgent none`, `ssh` talked to the hardware key directly. Login succeeded. ACL tightening continued on the intended policy.

## Root cause

OpenSSH asked the desktop agent for identities. The agent did not correctly handle the resident FIDO2 key on that laptop, so the server never saw a valid signature. Tightening ACL aliases did not cause the cryptographic failure; it removed fallback paths that had made client SSH config sloppiness easier to miss.

## What went well

- ACL tightening was already in progress, so the mesh was moving toward least privilege.
- The hardware key itself was intact. No key rotation was required for the fix.
- Server `sshd` policy (keys only) stayed unchanged.

## What went poorly

- Travel-laptop SSH config relied on the desktop agent for a key type the agent mishandled.
- The failure mode looked like a mesh or ACL problem until the agent was taken out of the path.

## Action items

- Pin FIDO2 host stanzas on travel clients: `IdentityFile`, `IdentitiesOnly yes`, `IdentityAgent none`.
- Keep a second enrolled hardware key and the [lockout runbook](../runbooks/authentik-fido2-lockout.md).
- Continue expressing ACL sources as explicit hosts, not wide CIDR aliases.
- After client or agent updates, re-test SSH from `travel-laptop` before relying on it in the field.
