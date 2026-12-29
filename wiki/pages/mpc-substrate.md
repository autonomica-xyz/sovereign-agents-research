---
title: "MPC as a substrate"
category: concept
status: seed
sources: []
updated: 2026-12-29
---

# MPC as a substrate

> Secret-sharing a forward pass does not yet give an agent a mind. The
> malicious n-party framework measures BERT-scale models and says its 0.6B
> study is not a full deployment. A 7B pass that finishes in minutes needs
> an offline dealer and an honest online party. A 22 Dec 2026 abstract
> states 31.59 s and at most 3.01 GiB per party for one next token, and
> does not state the adversary. Checked 29 Dec 2026.

## Details

The map cell is a mind whose weights and working state are shares, so no
node can read them, and the nodes compute the next token together. The
papers that print a latency are mostly a different object: a client hiding
a prompt from a model owner, or three evaluators plus a dealer.

### The maturity split

**Dishonest-majority malicious MPC — `research`, and the measured model is BERT.**
Lv et al., SMASH, USENIX Security 2026, pages 1927–1946. The paper's
threat model is a dishonest majority and malicious adversaries. The
ethics section says the protocol offers abort security. It is dealer-free,
and the comparison table marks the party setting n≥2. Nonlinear operators
at 32 parties, input size 10,000: LAN 40.565 s, WAN 40.702 s, 47.303 MB.
The paper's WAN is 200 Mbps and 100 ms RTT; LAN is 1 Gbps and 0.1 ms. It
says the constant two-round design adds only roughly 0.2–0.3 s from LAN
to WAN. MP-SPDZ's A2B offline column at 32 parties is 1513.7 s and
34065 MB. Table 6's malicious end-to-end runs are Tiny, Base, and Large,
not an LLM. SMASH on WAN, total nonlinear cost: Tiny 47.3 s and 0.1 GB,
Base 651.9 s and 1.5 GB, Large 1599.1 s and 3.9 GB. Section 7.1 says the
primary experiments target the BERT scale, and the Qwen3-0.6B study
measures operator shapes rather than a full end-to-end deployment.
Table 9 is GSM8K accuracy, not a token latency: Thinking 55.16% against
plaintext 59.59%; NoThinking 54.85% against 57.24%. The paper calls those
drops 4.43% and 2.39%.

**Semi-honest 7B pass with a dealer — `research`.** Jiang, Liu, Liu, Chen,
Sun, Xue, Luo and Fu, arXiv 2612.16294, 10 Dec 2026. The model is
semi-honest (3+1): an offline dealer, and a static adversary who corrupts
at most one of the three online parties. Table VI, Llama2-7B, 128 input
tokens, their framework against SIGMA: online LAN 640.53 s against
6084.24 s; online WAN 690.54 s against 6863.45 s; online communication
3.46 GB against 61.24 GB; offline communication 97.11 GB against
18830.89 GB. The paper's prose for the SIGMA offline column is over
42 hours (152,011 s) and 18.8 TB. The SIGMA row is marked as outsourced
Beaver-triple preprocessing. Table VII's 3PC Llama2-7B row is 16 input
tokens, because PUMA exhausts 64 GB at 128 tokens: their online LAN
79.24 s, online WAN 90.24 s, online communication 0.39 GB. A dealer who
distributes the correlated randomness is a party this cell does not have.

**Plain secret sharing, one next token — `research`, from the abstract.**
Zyskind, TAU, eprint 2026/3542, received 22 Dec 2026. The abstract states
that a next-token query on Gemma 4 E4B, length 64, with fixed weights,
takes 31.59 s on LAN and sends at most 3.01 GiB per party. It also states
2.90–4.02× lower LAN latency than SHAFT on GPT-2 and BERT, and that the
construction uses plain secret sharing and generic correlations rather
than function-secret-sharing keys. The abstract does not state the party
count or the adversary. Those figures are not filled in here.

**The organism use — `theory`.** No source on this page shows an agent
whose weights and KV cache stay shares across nodes that do not trust a
dealer, and that keeps producing tokens if one node aborts.

## How it serves the organism

A share is state no single host can read, and no single warrant on one
disk can open. Threshold signing already does this for a key
([survive](survive.md)). A forward pass would do it for the thought. The
latencies above are the thought, and they do not ship as a mind.

## How it fails

Abort is the kill switch. SMASH states abort security: one malicious
party stops the protocol, and the others do not receive the output.
Restarting from shares is not a measured property in that paper. A dealer
is a second kill switch. Jiang's (3+1) model puts correlated randomness
in an offline party, and the online security is one honest party out of
three. Communication is the third. The abstract's ceiling is 3.01 GiB per
party for one next token. Table VI's online figure is 3.46 GB for a
128-token 7B pass, not per token. Neither is a mesh heartbeat. The
papers reconstruct the token for a client. An agent has no separate
client, so the reconstructed token has to stay a share or the step is
public. That rule is not in those evaluations.

## What would have to be true

- A published dishonest-majority, dealer-free, malicious decode of at
  least a multi-billion-parameter model, weights and KV cache remaining
  shares, on a WAN, under the interactive bar on the
  [crypto](approaches-crypto.md) page (about 1 s/token).
- A continuation after one abort that does not open the state.
- A per-token communication figure a home link can carry. The two
  ceilings above are what was printed.

## Related

[crypto](approaches-crypto.md) · [consensus-replicas](consensus-replicas.md) · [survive](survive.md) · [functional-encryption](functional-encryption.md)

## Sources

- Lv, Zhang, Zhang, Wan, Zhang, Xue, Li and Cao, "SMASH: Scalable Maliciously Secure Hybrid Multi-party Computation Framework for Privacy-Preserving Large Language Models" (USENIX Security 2026) — <https://www.usenix.org/system/files/usenixsecurity26-lv.pdf>
- Jiang, Liu, Liu, Chen, Sun, Xue, Luo and Fu, "Efficient Three-Party Function Secret Sharing for Secure Transformer Inference" (10 Dec 2026) — <https://arxiv.org/abs/2612.16294>
- Zyskind, "TAU: Fast Secure Transformer Inference Using Only Generic MPC Correlations" (eprint 2026/3542, 22 Dec 2026) — <https://eprint.iacr.org/2026/3542>
