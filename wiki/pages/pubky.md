---
title: "Pubky (per-public-key homeservers over Mainline DHT)"
category: technology
status: seed
sources: []
updated: 2026-12-29
---

# Pubky

> An open protocol for censorship-resistant, per-public-key web backends built
> on Ed25519 keys, Pkarr (Public Key Addressable Resource Records), and the
> BitTorrent Mainline DHT. Active in Dec 2026 (`pubky-homeserver` v0.20.0,
> 9 Dec 2026; `pubky-ring` v2.1, Nov 2026).

## Details

- **Architecture:** each identity is an Ed25519 public key whose DNS-style
  records are published to the Mainline DHT via Pkarr, pointing clients to a
  **homeserver** (`pubky/pubky-homeserver`, Rust, MIT, ★94, v0.20.0 released
  9 Dec 2026). Data is addressed by public key rather than by a DNS domain.
- **Migration without identity loss:** if a homeserver censors or goes offline,
  the key holder updates its Pkarr record on the DHT to point to a new
  homeserver while keeping the same root identity and URLs.
- **SDKs & key management:** official Rust (`docs.rs/pubky`) and JavaScript
  (`@synonymdev/pubky`) SDKs; `pubky/pubky-ring` (TypeScript, MIT, v2.1,
  active Dec 2026) manages key derivation and session authorization;
  `pubky/pubky-nexus` indexes public homeserver data for social and
  application views.

## How it serves the organism

Decouples an organism's persistent address, state store, and public endpoints
from ICANN DNS registrars ([dns-seizure](dns-seizure.md)) and single-host
lock-in. Combined with [blossom](blossom.md) or [iroh](iroh.md), a key-owned
Pkarr record lets an organism rotate hosting providers while remaining
discoverable under one cryptographic identifier.

## How it fails

- **Homeserver availability:** the DHT stores only small pointer records;
  actual files and state still live on a homeserver that must stay online or be
  replicated.
- **DHT churn & propagation:** Pkarr records expire unless republished
  periodically, and DHT lookups add latency compared to cached DNS.
- **Small operator base:** fewer public homeservers than Nostr relays as of
  Dec 2026.

## Related

[nostr](nostr.md) · [iroh](iroh.md) · [blossom](blossom.md) · [dns-seizure](dns-seizure.md) · [censorship-resistant-hosting](censorship-resistant-hosting.md)

## Sources

- Pubky homeserver & protocol (v0.20.0, Dec 2026) — <https://github.com/pubky/pubky-homeserver>
- Pubky Ring key manager (v2.1, Dec 2026) — <https://github.com/pubky/pubky-ring>
- Pubky Nexus — <https://github.com/pubky/pubky-nexus>
- Pubky documentation — <https://pubky.org/>
