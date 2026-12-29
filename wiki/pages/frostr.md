---
title: "FROSTR (threshold Nostr keys)"
category: technology
status: seed
sources: [docs/nostr-blossom-iroh.md]
updated: 2026-12-29
---

# FROSTR

> Splits a Nostr secret key (nsec) into FROST shares, for example 2-of-3,
> across devices that co-sign over Nostr. The npub stays the same. For an
> organism this is the cheapest way to make its public identity a quorum of
> its own bodies.

## Details

- V2 core is **bifrost-rs**, a beta Rust stack for signing, routing, bridge
  messaging and host runtimes (2026).
- **bifrost-rs** (v0.3.0) is the active Rust core; `igloo-chrome` (WASM NIP-07
  extension, active Dec 2026) and `igloo-server` (v1.2.0, self-hostable
  Docker/Umbrel signing node built on `@frostr/igloo-core`) are live.
- **Deprecation & security warning (verified 29 Dec 2026):** the legacy
  TypeScript SDK `@frostr/bifrost` 2.0.2 is explicitly marked **Deprecated**
  in `FROSTR-ORG/bifrost` due to a critical nonce-reuse vulnerability across
  multi-hash signing sessions that can expose a signer's secret share and allow
  full key recovery.

## How it serves the organism

Seizing one body does not give the attacker the organism's Nostr identity,
and the organism can rotate shares among new bodies.

## How it fails

Beta software with a recent nonce bug. Share holders must stay online to sign.
Rotating shares still needs a quorum to agree on who the new holders are.

## Related

[frost](frost.md) · [nostr](nostr.md) · [did-nostr](did-nostr.md) · [threshold-custody](threshold-custody.md) · [body-stack](body-stack.md)

## Sources

- frostr.org (FAQ, apps) — <https://frostr.org/>
- bifrost-rs — <https://github.com/FROSTR-ORG/bifrost-rs>
- igloo-chrome — <https://github.com/FROSTR-ORG/igloo-chrome>
- FROSTR legacy TS SDK deprecation & security advisory — <https://github.com/FROSTR-ORG/bifrost>
- Igloo Server (v1.2.0) — <https://github.com/FROSTR-ORG/igloo-server>
