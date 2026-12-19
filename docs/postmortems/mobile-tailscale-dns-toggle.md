# Postmortem: mobile Tailscale update broke private DNS

- **Status:** Resolved
- **Impact:** A phone lost private name resolution on the Headscale tailnet after a client update and rollback. Mesh connectivity returned before DNS did. No data loss.

## Summary

A mobile Tailscale client update crashed on startup. Recovery required a full uninstall and rollback. The reinstall registered the device as a new node with a new tailnet IP and reset the **Use Tailscale DNS** toggle. Restoring the original tailnet IP in Headscale's database brought the address back, but private DNS stayed broken until Tailscale DNS was turned on again on the client.

## What happened

1. The mobile Tailscale client updated and then crashed at startup.
2. The client was fully uninstalled and rolled back to a working build.
3. On reinstall, Headscale treated the device as a new registration and assigned a new tailnet IP (`<tailnet-ip-new>`). The previous address (`<tailnet-ip>`) was no longer bound to that node.
4. The reinstall also reset **Use Tailscale DNS** to off.
5. The original tailnet IP was restored in Headscale's database so ACLs and bookmarks that keyed on the old address matched again.
6. Private names (`*.tailnet.example.com`) still failed. Public DNS worked. The remaining fault was the client toggle, not the restored IP.
7. Re-enabling **Use Tailscale DNS** restored MagicDNS and private resolution.

## Root cause

Two independent client-side resets followed the uninstall:

- Node identity changed, so Headscale issued a new tailnet IP.
- The DNS preference returned to the client default (Tailscale DNS off).

Repairing only the Headscale address left the phone querying ordinary resolvers, which do not know tailnet names. The database fix was necessary for address stability and insufficient for DNS.

## What went well

- Uninstall / rollback recovered a crashing client.
- Headscale still owned the address assignment, so the original IP could be restored.
- The failure was limited to one mobile node.

## What went poorly

- Client updates were not treated as a control-plane change with a DNS checklist.
- Restoring the IP looked like a complete fix; the DNS toggle was easy to miss because some traffic still worked.

## Action items

- After any mobile Tailscale reinstall or rollback: confirm the tailnet IP, confirm **Use Tailscale DNS** is on, and resolve a MagicDNS name before closing the incident.
- Prefer fixing the crashing client without uninstall when the vendor path allows it; if uninstall is required, expect a new registration.
- Keep Headscale MagicDNS documented (`magic_dns: true`, `override_local_dns: true` in [`headscale/config.yaml`](../../headscale/config.yaml)).
- Record the expected tailnet IP for operator devices in offline recovery notes, not in this repository.
