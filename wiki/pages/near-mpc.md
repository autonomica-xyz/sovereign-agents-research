---
title: "NEAR MPC (Chain Signatures)"
category: technology
status: stable
sources: [docs/research-notes.md]
updated: 2026-12-05
---

# NEAR MPC (Chain Signatures)

> A production threshold-signing network: an 11-of-17 set of nodes, now all in
> Intel TDX, signs transactions on many chains for NEAR accounts and contracts.
> It is the signing backend of [near-shade-agents](near-shade-agents.md).

## Details

- Cait-Sith threshold ECDSA plus FROST (RFC 9591) for Schnorr/EdDSA chains.
- All signing moved into TDX nodes on mainnet, attested on-chain; Trail of Bits
  audit published.
- Release 3.19.0 (12 Nov 2026) removed ECDSA presignatures, closing a
  TEE-rollback share-leak vector flagged 25 Sep 2026; key-share migration now
  needs an attested destination node.
- Release 3.19.1 (26 Nov 2026) is a testnet-only patch: bumps nearcore to
  2.15.0-rc.1 for protocol 89, node-only, no contract upgrade, no launcher
  vote; nearcore 2.15 migrates the node database on first start.
- Release 3.20.0 (4 Dec 2026) moves MPC nodes onto dstack 0.6.5. The launcher
  measures the image, runs the node in a non-root read-only container, and
  sets the contract id itself. Kickout is removed. A new participant set is
  accepted on votes from a threshold of current participants, not from every
  proposed participant. Old keyshares are deleted. Default triple batch size
  drops from 64 to 16.
- An independent tracker showed 16 nodes / threshold 11 after a removal on
  22 Oct 2026.

## How it serves the organism

A ready-made quorum to hold the organism's chain keys, released only to an
agent contract's rules.

## How it fails

- Single vendor (TDX) and a single network with its own governance.
- No proactive share refresh: shares are only re-shared on membership change.
- The agent contract's owner can change guardrails unless the contract is
  locked ([op-self-authorized-succession](op-self-authorized-succession.md)).

## Related

[threshold-custody](threshold-custody.md) · [near-shade-agents](near-shade-agents.md) · [frost](frost.md) · [rollback-protection](rollback-protection.md)

## Sources

- NEAR MPC repo and releases — <https://github.com/near/mpc/releases>
- near/mpc 3.20.0 (4 Dec 2026) — <https://github.com/near/mpc/releases/tag/3.20.0>
- Chain signatures in TEE (NEAR blog) — <https://www.near.org/blog/chain-signatures-tee>
