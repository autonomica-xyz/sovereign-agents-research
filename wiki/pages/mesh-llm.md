---
title: "Mesh LLM"
category: technology
status: stable
sources: [docs/nostr-blossom-iroh.md]
updated: 2026-12-11
---

# Mesh LLM

> Open-source Rust project that pools GPUs on many machines into one
> OpenAI-compatible endpoint over iroh, with Nostr discovery. A public mesh is
> live. Lightning payments are being added by Spiral, so machines could buy and
> sell inference from each other with no accounts.

## Details

- Runs a model locally if it fits, routes to a peer, or splits layers across
  peers (pipeline stages).
- Releases v0.78–v0.80.0 (16 Nov 2026); public mesh snapshot: **18 nodes,
  365.4 GB pooled, 35 models, 18 links** (public.meshllm.cloud, read
  27 Nov 2026; 16 nodes / 285.4 GB / 34 models on 22 Nov).
- Payments: `pay-lightning` plugin v0.1.2 plus Lexe and NWC wallet plugins are
  documented, but the `ln-payments-plugin` repo still says "WIP, do not use"
  (Nov 2026). Spiral presented the plan publicly (Oct 2026).
- A third-party project with a token ("meshllmcloud", contract posted on X)
  appeared on 25 Oct 2026; it is not the upstream project.
- **2 Dec 2026:** commit `144de3d011` (PR #2981) adds CommitLLM receipts.
  A client can check that a peer ran the model it claims, not a cheaper
  quantization. It audits about one turn in ten on its own CPU, without a
  copy of the model, by reading a few weight rows from Hugging Face. A peer
  that fails a provable check is blocked for seven days. Experimental; every
  setting is off by default, so both the serving node and the client opt in.
  Stable tag was v0.80.0 on 2 Dec. Prerelease v0.81.0-rc.1 published
  3 Dec 2026 23:44 UTC. Prerelease v0.81.0-rc.2 published 5 Dec 2026 01:00 UTC
  (CI, docs, CLI; not a protocol change). A 4 Dec README commit (`1f0d1d6`)
  drops the project's own "experimental software" sentence. That is a
  self-description edit, not a change to CommitLLM, which stays experimental
  and off by default.
- **11 Dec 2026:** stable tag **v0.81.0** (published 11 Dec 00:50 UTC;
  was prerelease v0.81.0-rc.2). The notes include a micropayments earnings
  guide (docs, #2999) and the CommitLLM receipt audit already recorded on
  2 Dec (#2981). Not a new payments rail.

## How it serves the organism

The organism can pool scavenged or rented GPUs into its own mind, and later
sell spare capacity for sats ([earn-buy-redeploy-loop](earn-buy-redeploy-loop.md)).

## How it fails

- Prompts travel in the clear to peers unless the mesh is private; peers see
  the organism's thoughts ([op-inference-confidentiality](op-inference-confidentiality.md)).
- No confidential execution on peers; a malicious peer can return wrong output.
  CommitLLM receipts (2 Dec 2026) can block a peer after a provable mismatch
  on about one audited turn in ten, but they are experimental and off by
  default.
- Payment plugin not production-ready.

## Related

[iroh](iroh.md) · [spiral](spiral.md) · [lightning](lightning.md) · [compute](compute.md)

## Sources

- Mesh-LLM repository — <https://github.com/Mesh-LLM/mesh-llm>
- CommitLLM receipts, commit `144de3d011` (2 Dec 2026) — <https://github.com/Mesh-LLM/mesh-llm/commit/144de3d011>
- Mesh LLM plugins docs — <https://meshllm.cloud/docs/pages/plugins/>
- ln-payments-plugin — <https://github.com/Mesh-LLM/ln-payments-plugin>
- Spiral on Mesh LLM payments (Presidio Bitcoin, X, 7 Oct 2026) — <https://x.com/PresidioPod/status/2107905600432845130>
