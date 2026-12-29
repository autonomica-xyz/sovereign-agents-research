---
title: "2026 research on agent sandboxes and edge TEE resilience"
category: research
status: seed
sources: []
updated: 2026-12-29
---

# 2026 agent sandbox and edge isolation research

> Four December 2026 arXiv papers quantify the real bottlenecks of running
> isolated agents at scale: microVM resume latency versus millisecond tool
> execution (*Sandswap*), cross-agent secret exfiltration (*AgentBridged
> Sandbox*), production cluster failure modes (*ROCK*), and multi-vendor TEE
> fault tolerance at the edge.

## Details

- **Sandswap (Huang & Luo, arXiv 2612.29884, 18 Dec 2026):** profiles an
  agentic coding trace (54.31 s LLM wait, 0.30 s tool execution, 1.1–1.3 ms per
  Python file read/write) against stateful microVM resume latencies (~570 ms on
  E2B, <500 ms on Agent Substrate), showing over 99% of active sandbox compute
  can be spent swapping VM state. Proposes compute-disk decoupled "tinyVM"
  pooling to cut restore latency to milliseconds.
- **AgentBridged Sandbox (de Castro, Guo, Karthikeyan & Polychroniadou, arXiv
  2612.38059, 22 Dec 2026):** shows containerization alone fails when an agent
  legitimately holds both secrets and network access. Splits execution into a
  kernel-isolated *private agent* (access to confidential files/keys, zero
  external network) and a *public agent* (external internet/MCP/model access,
  zero secret access), exchanging only screened structured templates.
- **Agentic Sandboxes in the Wild (Gao, Chen, Cao & Zhao, arXiv 2612.38219,
  23 Dec 2026):** empirical study of ROCK, Alibaba's production agent sandbox
  platform across tens of clusters over more than a year — measuring stateful
  multi-turn workloads, fan-out warm-pool scaling, resource decoupling from OCI
  images, and operational failure modes.
- **Private and Verifiable Execution at the Edge (Mazzeo, Cristiano, Habib &
  Mehrban, arXiv 2612.34087, 21 Dec 2026):** proposes a defense-in-depth edge
  architecture combining multi-vendor TEE diversity with rotating primary
  executors so single-vendor hardware or firmware flaws do not collapse
  confidentiality or liveness.

## How it serves the organism

- *AgentBridged* gives a concrete blueprint for keeping wallet keys and
  identity secrets inside an air-gapped signing compartment while an exposed
  planner talks to untrusted relays, MCP servers, and APIs
  ([prompt-injection-drain](prompt-injection-drain.md)).
- *Sandswap* and *ROCK* guide how an organism manages ephemeral tool bodies
  without burning its compute budget on VM cold starts.
- Multi-vendor TEE rotation directly informs cross-vendor survival
  ([op-cross-vendor-key-recovery](op-cross-vendor-key-recovery.md),
  [tee-landscape](tee-landscape.md)).

## How it fails

- Template-screened bridges (*AgentBridged*) still leak information through
  steganographic or covert fields if the private agent itself is steered by
  poisoned inputs ([memory-poisoning](memory-poisoning.md)).
- Multi-vendor TEE rotation adds coordination and state-sync complexity across
  heterogeneous attestation formats.

## Related

[agent-sandboxes](agent-sandboxes.md) · [live-migration](live-migration.md) · [tee-landscape](tee-landscape.md) · [prompt-injection-drain](prompt-injection-drain.md) · [op-cross-vendor-key-recovery](op-cross-vendor-key-recovery.md)

## Sources

- Sandswap, arXiv 2612.29884 (18 Dec 2026) — <https://arxiv.org/abs/2612.29884>
- AgentBridged Sandbox, arXiv 2612.38059 (22 Dec 2026) — <https://arxiv.org/abs/2612.38059>
- Agentic Sandboxes in the Wild (ROCK), arXiv 2612.38219 (23 Dec 2026) — <https://arxiv.org/abs/2612.38219>
- Private and Verifiable Execution at the Edge, arXiv 2612.34087 (21 Dec 2026) — <https://arxiv.org/abs/2612.34087>
