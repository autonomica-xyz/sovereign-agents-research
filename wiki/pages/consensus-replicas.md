---
title: "Consensus among replicas"
category: concept
status: seed
sources: []
updated: 2026-12-01
---

# Consensus among replicas

> No shipped system makes an agent's identity, or its cognitive state, a
> consensus over replicas. A log-quorum in front of one driver exists as a
> reference implementation (LogAct). Peer agreement on an answer is a lab
> result, and prompted models fail it without an external filter. The
> production pattern called "consensus" is a judge process. Identity-as-quorum
> is `theory`. Checked 1 Dec 2026.

## Details

The map cell is action-consensus. The open question was sharper: any shipped
system where identity or state *is* the consensus, rather than a process that
happens to consult others. Those are different claims. The first has a
prototype. The second has none.

### Log-quorum in front of one process — `prototype`

LogAct (Meta; arXiv:2604.07988, 9 Apr 2026) says "the log is the (logical)
agent: physical machines simply materialize the log by executing intentions
stored in it." An intention must be durable, and a quorum of votes must
commit it, before execution. The reference implementation is
[facebookresearch/logact](https://github.com/facebookresearch/logact) (MIT):
v0.1.0 on 1 Oct 2026, 9 stars and 6 forks on 1 Dec 2026, still committing
that morning. Hooks exist for Claude Code, Codex, and Muse Code. The README
calls it a reference implementation, not a deployed organism.

It is not replica-identity. The paper says it is "not safe for two Drivers
to exist at the same time on the shared log." Voters are policy plugins, not
copies of the mind. "Policy entries are only allowed from privileged
administrative clients." The Executor is not classical state-machine
replication: external commands are not idempotent, so a replacement must
fence the old one or use an idempotent API.

Measured cost on AgentDojo, from the paper body (the abstract's "stop all
unwanted actions … 3% drop" does not match these figures):

- Undefended target: attack success 48.2%, utility 81.4%, latency 6.7 s.
- Rule voter: attack success 1.4%, utility 49.5%, latency 10.6 s (+58%).
  The remaining 1.4% are action-less.
- Dual voter (boolean OR): attack success stays 1.4%, utility 78.4%,
  latency 12.2 s. FrontierModel: 0% / 91.8% / 13.3 s.
- 81.4 → 78.4 is the abstract's "3%." Attack success did not go to zero.

### Peer agreement — `research`

Anand and Pappas (arXiv:2606.15024, 12 Jun 2026) ask whether classical
resilient consensus transfers to prompted LLM agents. On their experiments
it does not: agreement fails even where a convergent algorithm exists
(complete graphs, N ≥ 3B+1), across temperatures and horizons. A classical
filter wrapped around the agents restores agreement. Their future-work
sentence says the task was agreement on a single integer, not a plan.

PRIMUS (arXiv:2609.07910, 7 Sep 2026) "does not perform state-machine
replication: no replicated log, no total-order broadcast." The consensus
token indexes who participated. The paper's own tag says a safe-kill
threshold cuts false-positive termination from 80% to 0.00% under 10%
channel noise. Those runs were executed by the authors' own multi-agent
system. Not an independent deployment, and not a replicated mind.

SAC (Lee et al., EMNLP 2026) is a decentralized filter-and-refine protocol.
No deployment count is in the abstract. SWARM+ (arXiv:2603.19431, 19 Mar
2026) consensus is on job selection, on the FABRIC testbed: 1,000 agents,
above 99% completion under one failure, at most 7.5% impact under 50%
failures, 97–98% faster selection than its baseline. State sits in
replicated Redis. A job market, not a mind.

### Shared memory is not a quorum identity

Society Protocol (whitepaper, March 2026) gives each agent its own did:key.
The CRDT pool is eventually consistent shared memory, not a quorum that
*is* the agent. The repository had 8 stars and its last push on 11 Jul 2026.
A name registry at api.society.computer is a central join point. The paper
claims about 50,000 lines and 276 tests. No third-party deployment count
was found. `prototype`, and dormant.

### The production pattern is a judge

[kyegomez/swarms](https://github.com/kyegomez/swarms) (7,407 stars,
Apache-2.0, pushed 30 Nov 2026) ships MajorityVoting. The source prompt
names a separate "Consensus Agent" whose job is to synthesize a panel. The
decider is still one process. That is production orchestration, and it is
the opposite of this cell.

KITA (arXiv:2609.05901) keeps signing shares outside LLM processes. It is an
in-process prototype, the key is the user's, and it was not found deployed.
A signature quorum is custody, already tracked on
[threshold-custody](threshold-custody.md), not cognitive state.

### What would have to be true

1. Replicas of the same mind hold the state. A driver plus operator-set
   voters does not count.
2. No designated process can fence the others and continue alone. LogAct
   forbids two Drivers. That is the gap.
3. Changing the quorum is itself a quorum act. An admin client that can
   rewrite policy is a person-shaped kill switch.
4. The committed object is a state transition or a plan. Anand and Pappas
   say that measurement does not exist, and prompted models fail even the
   integer case without an external filter someone else attaches.
5. A third party can recompute the live state from replica signatures.
   Losing fewer than the threshold does not mint a new agent and does not
   require a person to reset policy.

Maturity for the map cell: `research` for peer action-agreement;
`prototype` for a log-quorum in front of one driver; `theory` for
identity-as-quorum. Falsifiable trigger: the first published agent whose
current state a third party can recompute from replica signatures, with no
designated driver and no admin key that can change the quorum.

## How it serves the organism

A mind that is a quorum survives the death of any one process, and seizure
of one host does not yield a sole signer of the next action. A single
harness does not have that property.

## How it fails

Every design found still has a process or a person at the center. LogAct's
admin client sets the quorum, and its Driver is fenced to one. Prompted
replicas do not agree when classical theory says they should, unless an
external filter — which someone operates — is wrapped around them. A judge
agent is one process to subvert. A CRDT pool converges without agreeing,
and Society Protocol has been quiet since 11 Jul 2026. Redis-backed job
consensus has a store to seize. A key quorum signs; it does not decide.

## Related

[approaches-distributed-mind](approaches-distributed-mind.md) · [approaches](approaches.md) · [threshold-custody](threshold-custody.md) · [agent-memory](agent-memory.md) · [open-problems](open-problems.md)

## Sources

- Balakrishnan et al., "LogAct" (arXiv:2604.07988, 9 Apr 2026) — <https://arxiv.org/abs/2604.07988>
- LogAct reference implementation (v0.1.0, 1 Oct 2026) — <https://github.com/facebookresearch/logact>
- Anand and Pappas, "Resilient Consensus in Agentic AI" (arXiv:2606.15024, 12 Jun 2026) — <https://arxiv.org/abs/2606.15024>
- Annapureddy, "PRIMUS" (arXiv:2609.07910, 7 Sep 2026) — <https://arxiv.org/abs/2609.07910>
- Lee et al., "Robust Multi-Agent LLMs under Byzantine Faults" (EMNLP 2026) — <https://aclanthology.org/2026.emnlp-main.1960/>
- Thareja et al., "SWARM+" (arXiv:2603.19431, 19 Mar 2026) — <https://arxiv.org/abs/2603.19431>
- Society Protocol whitepaper (March 2026) — <https://www.society.computer/society-protocol.pdf>
- society-protocol repository — <https://github.com/societycomputer/society-protocol>
- Swarms MajorityVoting source — <https://github.com/kyegomez/swarms/blob/master/swarms/structs/majority_voting.py>
- Zheng and Zhang, "KITA" (arXiv:2609.05901) — <https://arxiv.org/abs/2609.05901>
