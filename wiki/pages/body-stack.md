---
title: "Body stack: Nostr + Blossom + iroh + Mesh-LLM"
status: stable
sources: [docs/nostr-blossom-iroh.md]
updated: 2026-12-17
---

# Nostr + Blossom + iroh as the body of a digital organism

Source: [nostr-blossom-iroh.md](../../docs/nostr-blossom-iroh.md) (architecture
diagrams, leak analysis and the "seed" prototype spec live there).

- **nsyte**: publishes sites to Nostr + Blossom servers — content-addressed,
  replicated, no GitHub choke point.
- **napplet**: Nostr-native app runtime; apps addressed by npub, sandboxed.
- **Blossom**: content-addressed blob storage over HTTP, multiple servers,
  signed blobs.
- **iroh**: dial-by-public-key connections, relay fallback, blobs + gossip.
- **Mesh-LLM**: pools GPUs into one OpenAI-compatible endpoint over iroh,
  Nostr discovery.
- Bonus: **FROSTR** (FROST signing over Nostr) — k-of-n key shares distributed
  across a Nostr network.

Verdict (from the doc): a Nostr-native organism — identity as npub, code as
nsyte/Blossom events, state as Blossom blobs, transport as iroh — removes the
GitHub/DNS/cloud choke points that kill today's organisms. What it does NOT
solve: confidential execution, key custody, private money, revenue. Those stay
with the [drives](../INDEX.md#the-four-drives--the-privacy-organ).


## Update 2026-11-22 — the immune-system gap is closing (research pass 1)

The wiki's design recommendation — signed, content-addressed code
distribution instead of one GitHub repo — is now **partially shipped**, though
not agent-specific:

- **npack** ([imattau/npack](https://github.com/imattau/npack), updated 21
  Nov): publisher-signed Nostr kind-9900 release events, SHA-256-verified
  artifacts on Blossom servers, kind-9901 revocations. Early prototype; wire
  format not yet a registered NIP. Adopted as the distribution path by
  fleetmesh's spec.
- **ngit 3.2.0** (19 Nov, was 3.1.0 on 14 Nov) dogfoods it: builds and publishes
  its own tagged releases to Nostr/Blossom with checksum verification, GitHub
  demoted to mirror — [changelog](https://ngit.dev/ngit/changelog/). 3.2.0 adds
  secure remote-signer pairing with a fix for NIP-46 client-initiated spoofing.
  Its software-publishing protocol (NIP-82-style records, kind 3063 assets by
  SHA-256, "ncontainer" for OCI digests) is **not yet merged** into the
  canonical NIPs repo (82.md still 404 on 23 Nov).
- **NIP-5A nsites** (signed path→SHA-256 manifests over Blossom blobs, kinds
  15128/35128/5128) are canonical —
  [5A.md](https://github.com/nostr-protocol/nips/blob/master/5A.md).
- napplet is specified as NIP-5D "Nostr Web Applets" (sandboxed iframes,
  signing brokered by the host shell); NAP spec now defines **agent identity
  in SOUL.md** and agent-authored interoperable contracts.
- Stack releases since Oct: nsyte v0.29.0 (NIP-77 negentropy sync), iroh
  v1.4.0–1.5.0 (19 Nov), Mesh-LLM v0.78–v0.80.0 (16 Nov; commits through 21
  Nov). **The public mesh is live**: public.meshllm.cloud, snapshot 16
  nodes / 285.4 GB pooled / 34 models on v0.80.0.
- **Watch 14 Dec:** NIP-82 is on `nostr-protocol/nips` master. Commit
  `8efedb1263` (13 Dec 02:58 UTC, "Zapstore spec") added `82.md` and the
  README line. Status on the file: `draft` `optional`. Kinds: `32267`
  application, `30063` release, `3063` asset. A later commit the same day
  (`adf7c72659`, 23:45 UTC) removed the README kinds table and pointed at
  a registry. Numeric `[NIP-nn:` entries: 83, including 82. npack release
  is still **v0.14.0**. No agent adoption found in the tracked repos.
  Relay publication of kind `32267` was not queried. ngit GitHub path 404
  again.
- **Watch 17 Dec:** nips master tip `6de9d24154` (16 Dec 19:09 UTC) adds
  `scruple` to NIP-A3 payto types. NIP-82 at that commit is still
  `draft` `optional`. npack `pushed_at` still 6 Dec (release was
  v0.14.0). ngit GitHub path 404 again.
- **Watch 11 Dec:** iroh **v1.7.0** (10 Dec 19:55 UTC) turns post-quantum
  key exchange on by default. Mesh-LLM stable tag **v0.81.0** (11 Dec
  00:50 UTC). Notes include a micropayments guide and the 2 Dec CommitLLM
  audit, not a new payments rail. NIP-82 still absent: 82
  `[NIP-nn:` entries. No nips commits since 2 Dec 15:21 UTC. npack still
  v0.14.0. ngit GitHub path 404 again.
- **Watch 9 Dec:** nsyte **v0.29.2** (8 Dec 18:59 UTC; also v0.29.1 the same
  day). A relay that cannot return a full page is now a warning, and the
  events already received are kept. Dependency bumps only besides that.
  Release was v0.29.0. NIP-82 still absent: 82 `[NIP-nn:` entries, no nips
  commits since 2 Dec 15:21 UTC. ngit GitHub path 404 again.
- **Watch 7 Dec:** npack **v0.14.0** (6 Dec 21:07 UTC). Commit message says
  "NIP-82 Flatpak/AppImage, NIP-5A nsites, and NixOS support." Release notes
  empty. NIP-82 still absent from nostr-protocol/nips (82 `[NIP-nn:` entries,
  same set, no commits since 6 Dec 02:00 UTC). Not a registration and not an
  agent adoption. ngit GitHub path 404 again. nsyte `main` moved (6 Dec
  08:51 UTC, secrets-scan grouping, #171); release still v0.29.0.
- **Watch 6 Dec:** npack **v0.13.3** (5 Dec 22:48 UTC; also v0.13.2, v0.13.1,
  v0.13.0 the same evening). Release notes empty. Commits are opt-in
  post-install scripts, then "always allow" them from trusted publishers.
  Not a wire-format change and not an agent adoption. NIP-82 still absent:
  82 `[NIP-nn:` entries, same set. No nips commits since 5 Dec 02:00 UTC.
  ngit GitHub path 404 again.
- **Watch 5 Dec:** npack **v0.12.1** (4 Dec 23:20 UTC) and v0.12.0 (20:32 UTC).
  Release notes empty. Commits are GUI, platform-aware resolve, and an ngit
  forge-mirror pull from GitHub. Not a wire-format change and not an agent
  adoption. NIP-82 still absent: 82 `[NIP-nn:` entries, same set. No nips
  commits since 4 Dec 02:00 UTC. ngit GitHub path 404 again.
- **Watch 3 Dec:** iroh **v1.6.0** (2 Dec 23:54 UTC) binds the relay handshake
  to the relay URL. NIP-82 still absent: 82 two-digit `[NIP-nn:` entries, same
  set. README commits that day are NIP-42 authentication timing and NIP-51
  mute-set kinds `30029` / `10026`, not a new NIP. NIP-90 still unrecommended.
  ngit GitHub path 404 again.
- **Watch 1 Dec:** npack release still **v0.11.6**. A 30 Nov commit adds a
  read-only nsite catalogue (kind 9900 releases, kind 9901 revocations) at
  the repo root. Not a NIP, and not an agent adoption. NIP-82 still absent
  (82 `[NIP-nn:` entries, same set; README `pushed_at` still 16 Nov).
- **Watch 30 Nov:** npack **v0.11.6** (released 29 Nov 05:17Z; was v0.11.4
  on 21 Nov). The 0.11.5 and 0.11.6 commits are GUI (icons, progress, fewer
  relay re-queries), not a wire-format change. NIP-82 still absent from
  nostr-protocol/nips.
- Caution: **FROSTR bifrost 2.0.2** has a disclosed nonce-reuse issue (8
  Nov); the in-repo deprecation warning was added and then reverted the same
  day — verify before using FROST-over-Nostr with it.
- NIP-90 confirmed **unrecommended** upstream; new NIP-CD "Slash Commands"
  added 21 Oct (kinds 31992/10992).
