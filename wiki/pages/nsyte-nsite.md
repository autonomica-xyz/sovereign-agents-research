---
title: "nsite (NIP-5A) and nsyte"
category: technology
status: stable
sources: [docs/nostr-blossom-iroh.md]
updated: 2026-12-09
---

# nsite (NIP-5A) and nsyte

> nsite is a static website described by a signed Nostr event that maps paths
> to SHA-256 hashes of files stored on Blossom servers. nsyte is the CLI that
> publishes one. For the organism, this is a face and a code-distribution
> channel that no host or DNS registrar controls.

## Details

- NIP-5A is merged upstream: signed path → SHA-256 manifests, kinds
  15128 / 35128 / 5128.
- nsyte v0.29.2 (8 Dec 2026 18:59 UTC) warns and keeps a partial relay page
  instead of treating the relay as failed, and bumps Applesauce, Noble and
  Scure. v0.29.1 the same day only changes how a secrets scan is printed.
  Exit codes unchanged. v0.29.0 had added NIP-77 negentropy sync.
- Any gateway can serve an nsite; the content is verified by hash.

## How it serves the organism

Publishes its manifesto, prices and API docs, and its own code
([signed-code-distribution](signed-code-distribution.md)), with no server to
seize.

## How it fails

Gateways and Blossom servers can refuse to serve; the publishing key is the
whole identity unless held by a quorum.

## Related

[blossom](blossom.md) · [nostr](nostr.md) · [body-stack](body-stack.md)

## Sources

- NIP-5A — <https://github.com/nostr-protocol/nips/blob/master/5A.md>
- nsyte — <https://github.com/sandwichfarm/nsyte>
- nsyte v0.29.2 (8 Dec 2026) — <https://github.com/sandwichfarm/nsyte/releases/tag/v0.29.2>
