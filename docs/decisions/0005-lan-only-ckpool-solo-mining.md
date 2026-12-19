# ADR 0005: LAN-only ckpool solo mining

- **Status:** Accepted
- **Date:** 2026-12

## Context

Solo mining through a public pool means trusting that pool's node, seeing payout addresses on their infrastructure, and accepting their block template. The primary host already runs `bitcoind`.

An open stratum port is an invitation: strangers can mine to their own address through the operator's node, and the port is a denial-of-service target.

## Decision

Run **`ckpool` in solo mode on `primary-host`**, talking to `bitcoind` over localhost RPC. Bind stratum to the LAN. Firewall the stratum port to the LAN subnet. Do not forward it on the router.

Miners on the LAN use a payout address the operator controls as the stratum username. `ckpool` never holds private keys. Sample configs and security notes live in [solo-mining-stack](https://github.com/xyogism/solo-mining-stack).

If `ckpool` loses `bitcoind`, follow [runbooks/ckpool-loses-bitcoind.md](../runbooks/ckpool-loses-bitcoind.md).

## Consequences

- Templates come from a fully validated local node.
- Solo mining is high variance. It is operated as verification and sovereignty, not as expected income.
- Mining stops when `bitcoind` is down, unsynced, or out of disk. That coupling is intentional.
- LAN-only bind means a miner off-LAN cannot reach stratum without joining a network the operator controls.

## Alternatives considered

- **Public pool:** steadier payouts; rejected for this stack's goals.
- **Stratum on the tailnet or internet:** convenient for remote miners; rejected because of abuse and exposure.
- **ckpool talking to a remote node:** weaker verification; rejected.
