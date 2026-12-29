---
title: "did:nostr (Nostr DID method for agent identity)"
category: technology
status: seed
sources: []
updated: 2026-12-29
---

# did:nostr

> An unofficial W3C Decentralized Identifier (DID) method (`nostrcg/did-nostr`)
> that derives a resolvable DID Document directly from a Nostr secp256k1 public
> key, supporting both offline-first derivation and HTTP/relay resolution.
> Active draft in 2026, with proposals targeting self-sovereign AI agent
> identity uniting authentication, messaging, and payments under one keypair.

## Details

- **Specification:** `nostrcg/did-nostr` (MIT, updated Oct 2026) specifies
  how to construct `did:nostr:<pubkey>`, resolve it offline to a minimal DID
  Document containing the secp256k1 verification method, or enrich it via HTTP
  and Nostr relays with profile and social-graph metadata.
- **Agent identity framing:** issue #112 in `nostrcg/did-nostr` documents the
  self-sovereign AI agent use case — collapsing cryptographic identity,
  Nostr relay messaging ([contextvm](contextvm.md), [nip-90-dvms](nip-90-dvms.md)),
  and Bitcoin/Lightning/[Cashu](cashu.md) payment credentials into a single
  keypair with no on-chain registration fee.
- **Contrast with ERC-8004:** unlike [erc-8004](erc-8004.md), `did:nostr`
  requires no smart-contract gas or chain-specific NFT registry, trading global
  on-chain discoverability for zero-permission, offline-derivable keys.

## How it serves the organism

Lets an organism present a standards-compatible DID Document to external
services and peer agents immediately on key generation, without paying gas,
registering with a foundation, or leaking an on-chain wallet graph. Pairs
directly with [frostr](frostr.md) for threshold-protected identity keys.

## How it fails

- **Draft status:** unofficial W3C Community Group draft; adoption by external
  verifiers and commerce protocols remains minimal compared to `did:web` or
  [erc-8004](erc-8004.md).
- **No built-in revocation or rotation:** a raw public-key DID cannot rotate
  its underlying key without changing the identifier itself unless wrapped in
  threshold signing ([frostr](frostr.md)).

## Related

[nostr](nostr.md) · [erc-8004](erc-8004.md) · [frostr](frostr.md) · [contextvm](contextvm.md) · [pubky](pubky.md)

## Sources

- did-nostr specification — <https://github.com/nostrcg/did-nostr>
- Self-sovereign AI agent identity use case (Issue #112) — <https://github.com/nostrcg/did-nostr/issues/112>
