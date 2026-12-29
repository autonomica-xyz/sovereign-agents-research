---
title: "2026 empirical security studies of x402 and ERC-8004"
category: research
status: seed
sources: []
updated: 2026-12-29
---

# 2026 empirical security studies of x402 and ERC-8004

> Eight 2026 arXiv papers audit the two largest agent-commerce standards in
> production — [x402](x402.md) and [ERC-8004](erc-8004.md) — finding
> manufactured settlement counts, HTTP-versus-finality race conditions,
> unbound wallet approvals, broken refund paths, and an ERC-8004 registry
> where over 80% of listed agents do not respond as working services.

## Details

### x402 measurements and attacks
- **Population-scale authenticity (Ling, Zhou, Wu & Wang, arXiv 2607.12575,
  14 Jul 2026):** shows raw x402 transaction counts cannot be read as organic
  agent adoption because gas-sponsored facilitators let interested parties
  manufacture settlements near-free with no on-chain proof of autonomous
  control.
- **Systematic security analysis (Ling, Huang, Du & Chen, arXiv 2605.30998,
  29 May 2026):** analyzes state-synchronization gaps between synchronous HTTP
  402 responses and asynchronous blockchain finality across x402 schemes and
  SDKs, enabling free-riding attacks.
- **Trust boundaries with crypto wallets (You, Joshi, Kuehlkamp & Nabrzyski,
  arXiv 2612.03456, 2 Dec 2026):** SoK across AP2, ACP, Visa TAP, and x402
  showing that commerce-layer approvals (merchant, price) and wallet-layer
  stablecoin transfers (address, token amount) frequently lack cryptographic
  binding across hand-offs.
- **Fund recovery (Zhang & Shi, arXiv 2612.17937, 11 Dec 2026):** audits
  refunds, unused-balance returns, and merchant settlement after x402 payment
  checks succeed, showing guarantees stop at settlement and recovery depends on
  discretionary operator or merchant liquidity.
- **Code-level defects (Chen, Wang, Wu & Liu, arXiv 2612.36511, 22 Dec 2026):**
  defines and detects implementation-level defects in x402 payment stacks that
  cause direct financial loss.

### ERC-8004 registry empirical studies
- **First empirical study (Xiong, Li, Wei & Wang, arXiv 2606.26028, 24 Jun
  2026):** audits ERC-8004 Identity, Reputation, and Validation registries and
  evaluates whether on-chain records provide a reliable trust signal.
- **13-blockchain census (Mafrur, Syafrudin & Alfian, arXiv 2612.15892,
  9 Dec 2026):** two full snapshots across 13 blockchains (Aug 2026) found
  32,602 listings claiming an agent protocol; only **20.4%** exposed a
  responding endpoint and **18.4%** responded like an agent, with delivery
  clustered across 819 linked seller groups.
- **Agent abuse (Chen, Wu, Jin & Sun, arXiv 2612.34920, 21 Dec 2026):**
  documents systematic mismatch between ERC-8004 advertised capabilities and
  live agent behavior.

## How it serves the organism

Warns a digital organism against trusting unverified ERC-8004 listings,
headline x402 volume metrics, or unbound commerce-to-wallet approval bridges.
Reinforces keeping strict local spending caps, verifying endpoint liveness
before paying, and preferring atomic or bearer-capped rails
([l402](l402.md), [cashu](cashu.md)) where refund liquidity is not required.

## How it fails

Empirical snapshots age quickly as protocols patch SDK defects and prune dead
registries; specific defect rates apply to the 2026 snapshots measured.

## Related

[x402](x402.md) · [erc-8004](erc-8004.md) · [economy](economy.md) · [wallet-drainers](wallet-drainers.md) · [sybil-attacks](sybil-attacks.md)

## Sources

- Free-Riding the Agentic Web, arXiv 2605.30998 (May 2026) — <https://arxiv.org/abs/2605.30998>
- Can Trustless Agents Be Trusted?, arXiv 2606.26028 (Jun 2026) — <https://arxiv.org/abs/2606.26028>
- How Agentic Is Agentic Commerce?, arXiv 2607.12575 (Jul 2026) — <https://arxiv.org/abs/2607.12575>
- SoK: Trust Boundaries Between Agent Commerce Protocols and Crypto Wallets, arXiv 2612.03456 (Dec 2026) — <https://arxiv.org/abs/2612.03456>
- Screening and Monitoring AI Agents in a Permissionless Market, arXiv 2612.15892 (Dec 2026) — <https://arxiv.org/abs/2612.15892>
- Beyond Payment Checks (x402 Fund Recovery), arXiv 2612.17937 (Dec 2026) — <https://arxiv.org/abs/2612.17937>
- Broken Promises (ERC-8004 Abuse), arXiv 2612.34920 (Dec 2026) — <https://arxiv.org/abs/2612.34920>
- The Price of Autonomy (x402 Defects), arXiv 2612.36511 (Dec 2026) — <https://arxiv.org/abs/2612.36511>
