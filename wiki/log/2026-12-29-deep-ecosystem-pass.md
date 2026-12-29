# 2026-12-29 — Deep Ecosystem Research Pass

## Scope
Exhaustive 2026 ecosystem research pass across GitHub, arXiv, X, and developer ecosystems covering sovereign/local-first agent harnesses, microVM & OS sandboxing, TEE/confidential runtimes, agent identity (Pubky, did:nostr, FROSTR, ERC-8004), payment rails (L402, Cashu, x402, NWC, ContextVM), and an audit of all 97 GitHub repositories cited across existing wiki pages.

## New atomic pages added (8)
- `wiki/pages/contextvm.md` — ContextVM (MCP over Nostr), CEP drafts, `ContextVM/sdk`, `Anthonyushie/contextvm-go` (v0.1.0), `Origami74/soapstone`, and `deadhop/server` (v0.4.0).
- `wiki/pages/pubky.md` — Pubky per-public-key homeservers over Mainline DHT / Pkarr (`pubky/pubky-homeserver` v0.20.0, `pubky/pubky-ring` v2.1).
- `wiki/pages/did-nostr.md` — `nostrcg/did-nostr` W3C DID method draft and self-sovereign agent identity proposals.
- `wiki/pages/confidential-containers.md` — CNCF Confidential Containers (CoCo v0.24.0) with Kata Containers (v4.5.0) for OCI workloads in TDX/SEV-SNP/SGX.
- `wiki/pages/agent-sandboxes.md` — 2026 microVM, user-space kernel, OS jail, and Wasm isolation runtimes (Firecracker v1.19.0, gVisor, Kata v4.5.0, Hyperlight v0.20.0, Apple Container v1.8.0, microsandbox v0.8.7, smolvm v1.46.2, BoxLite v0.18.0, Gondolin v0.15.0, ArcBox v0.11.3, Microsoft NVX, Shuru v0.13.0, Brig v0.7.5, boxd-sh/self-host, Wasmtime v52.0.1, Extism v1.42.0, Bubblewrap v0.13.1, Landlock).
- `wiki/pages/local-first-agent-harnesses.md` — 2026 self-hosted local-first agent runtimes (OpenClaw v2026.12.22, Hermes Agent v1.1.2, Pi v1.12.0, goose/oi-kit v1.64.0, ZeroClaw v0.9.1, STUAIM).
- `wiki/pages/agent-sandbox-research-2026.md` — Dec 2026 arXiv papers: Sandswap (2612.29884), AgentBridged Sandbox (2612.38059), ROCK (2612.38219), and multi-vendor edge TEE resilience (2612.34087).
- `wiki/pages/agent-commerce-security-2026.md` — Eight 2026 arXiv empirical security studies of x402 and ERC-8004 (2605.30998, 2606.26028, 2607.12575, 2612.03456, 2612.15892, 2612.17937, 2612.34920, 2612.36511).

## Existing pages updated & outdated entries flagged (14)
- `wiki/pages/frostr.md` — Corrected outdated Nov 2026 status: `@frostr/bifrost` 2.0.2 is explicitly **Deprecated** with a critical multi-hash nonce-reuse warning in `FROSTR-ORG/bifrost`; updated `bifrost-rs` (v0.3.0) and `igloo-server` (v1.2.0) live status.
- `wiki/pages/x402.md` — Added `x402-foundation/x402`, `solana-foundation/pay` (CLI + MCP), and cross-linked 2026 empirical studies.
- `wiki/pages/l402.md` — Added `lightninglabs/L402sdk`, Aperture v0.6.4, `ngx-l402/ngx-l402` v1.4.1, `SatGate-io/satgate`, `Traviseric/cashu-l402`, and `EricRHadley/l402-toolkit`.
- `wiki/pages/cashu.md` — Added CDK v0.18.9, Nutshell 0.22.1, `cashubtc/cashu-skill`, `waffledog-bot/cashu-wallet`, and `Traviseric/cashu-l402`.
- `wiki/pages/nostr-wallet-connect.md` — Added `getAlby/mcp` v1.1.2, `getAlby/hub` v1.24.11, and cross-linked ContextVM.
- `wiki/pages/erc-8004.md` — Added Dec 2026 13-chain census (arXiv 2612.15892: 20.4% responding, 18.4% agent-like) and live SDKs (`erc-8004/erc-8004-contracts`, `qntx/erc8004` v0.5.1, `daydreamsai/lucid-agents`, `AgentlyHQ/aixyz`).
- `wiki/pages/nip-90-dvms.md` — Cross-linked ContextVM.
- `wiki/pages/flashbots.md` — Added `flashbots/flashbots-images` (`flashbox-l1-v0.0.8`, 17 Dec 2026) and `flashbots/flashtestations`.
- `wiki/pages/coinjoin.md` — Flagged `JoinMarket-Org/joinmarket-clientserver` as archived (last pushed 4 Nov 2026).
- `wiki/pages/indistinguishability-obfuscation.md` — Flagged `MachinaIO/diamond-io` as archived (last pushed 1 Jun 2026).
- `wiki/pages/live-migration.md` — Flagged `sandbox0-ai/sandbox0` as archived (last pushed 16 Oct 2026) and cross-linked new sandbox pages.
- `wiki/pages/anti-twin-quorum.md` — Flagged `pw0rld/narrator` as archived (last pushed 26 Jun 2023).
- `wiki/pages/tee-hee-he.md` — Flagged `tee-he-he/err_err_ttyl` as returning HTTP 403 on GitHub API as of 29 Dec 2026.
- `wiki/pages/spore-fun.md` — Flagged `Phala-Network/spore-fun-docs` as archived (last pushed 9 Jan 2025).

## Verification
- All new GitHub repositories, release tags, licenses, and READMEs verified live via GitHub REST API on 29 Dec 2026.
- All 12 arXiv papers verified directly via `export.arxiv.org` API on 29 Dec 2026.
- Regenerated `wiki/INDEX.md` (`scripts/gen_index.py`) and `wiki/sources.md` (`scripts/wiki_lint.py --sources`); `wiki_lint.py` and `gitleaks detect` passed cleanly.
