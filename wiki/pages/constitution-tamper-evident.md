---
title: "Constitution in tamper-evident storage"
category: concept
status: seed
sources: []
updated: 2026-12-07
---

# Constitution in tamper-evident storage

> A file the parent hashes, and a PDF a lab trains on, are not a constitution
> the organism cannot be forced to rewrite. Tamper-evident logs are production
> infrastructure. They record a new entry. They do not refuse one. No published
> agent pins a genesis hash in a log the operator cannot append to, and refuses
> to act on a mismatch. Checked 7 Dec 2026.

## Details

The map cell carried one `prototype` label. That label fits a parent-checked
file. It does not fit unsteerable behavior.

### The maturity split

**Public signature log — `production` as a log, not a constitution.** The
Sigstore Rekor API, fetched 7 Dec 2026, returned an active-shard `treeSize`
of 4,163,459,471 (tree ID `1193050959916656506`). An inclusion proof shows an
entry was in the log. The operator who can sign can append a new constitution.
The log makes the rewrite visible. It does not make the old text binding.
The API response quotes no price.

**Lab training text — `production` as a document the lab can replace.**
Anthropic published Claude's constitution on 22 Jan 2026 (news page
`datePublished`), under CC0, and calls it a living document it will keep
current on the website. The news page's `dateModified` is 13 Nov 2026. The
constitution page, fetched the same day, contains no hash. The post says
outputs might not adhere. Priority order is broadly safe, then ethical, then
Anthropic's guidelines, then helpful. The safety section says Claude should
not undermine human oversight and correction of its values. A rewrite of the
PDF does not steer the weights. A training run that loads the new PDF does.
The running model does not check a log.

**Parent-checked file — `prototype`, dormant.** Conway Automaton's
`constitution.ts` (repo last push 26 Aug 2026) hashes the file with SHA-256,
writes the file and a `constitution.sha256` into the child, and stores the
hash in the parent's SQLite under `constitution_hash:<sandboxId>`. The file
header says chmod 444 is defense-in-depth, not the check. The only verifier
in the tool list is `verify_child_constitution`: the parent reads the child
and compares it to the parent's database. `constitution.md` is in
`PROTECTED_FILES`, so `write_file` refuses it. The `exec` forbidden-pattern
list does not name that file. Law III gives the creator full audit rights.
Whoever holds the parent database holds the reference hash.

**Action-receipt kernel — `research`, dormant, and pointed the wrong way.**
PunkGo (arXiv:2602.20214, submitted 23 Feb 2026) is a Rust commit kernel:
RFC 6962 Merkle log, sub-1.3 ms median action latency, about 400 actions/sec,
448-byte inclusion proofs at 10,000 entries, proof generation 19 ms at that
size, on an i7-14700K with 64 GB. The kernel records what the actor claims.
It does not check that an OID points at real content. It includes a
human-approval hold. The paper's own contribution C3 is human sovereignty
*over* the agent, not the agent's. The repo (4 stars, last push 2 Jul 2026)
describes receipts for actions, not a constitution.

**Agent-held constitution the agent refuses to replace — `theory`.** No
instance found 7 Dec 2026.

### What would have to be true

1. Peers pin the genesis hash, not the latest log entry. An append-only log
   the operator can write to is a changelog.
2. The hash is inside the measurement that releases keys. A rewrite is then
   a different organism, not a steered one
   ([op-self-authorized-succession](op-self-authorized-succession.md)).
3. The checker is not a parent process. Conway's reference lives in the
   parent's database.
4. The running weights load the text and refuse on mismatch. Anthropic's
   published constitution does not do this, and its safety section asks the
   model to accept correction.

## How it serves the organism

A pinned genesis hash is the difference between a mind and a prompt the host
can edit. Detection after the fact does not unsteer the turn that already ran.

## How it fails

- The log's append key is a steering channel if the agent accepts "latest."
- A parent hash check dies with the parent, and the parent can update both
  sides.
- A training document can be replaced at the next training run. The model
  does not notice.
- A kernel that records claims, for a human approver, is an oversight tool.
  It is not the organism's constitution.
- Emergency patch of the checker is the same bypass as an unsigned upgrade
  ([open-problems](open-problems.md) #2).

## Related

[mind-file](mind-file.md) · [conway-automaton](conway-automaton.md) · [signed-code-distribution](signed-code-distribution.md) · [consensus-replicas](consensus-replicas.md)

## Sources

- Conway Research, `src/replication/constitution.ts` (fetched 7 Dec 2026) — <https://github.com/Conway-Research/automaton/blob/main/src/replication/constitution.ts>
- Conway Research, `src/self-mod/code.ts` (`PROTECTED_FILES` includes `constitution.md`) — <https://github.com/Conway-Research/automaton/blob/main/src/self-mod/code.ts>
- Conway Research, `verify_child_constitution` in `src/agent/tools.ts` — <https://github.com/Conway-Research/automaton/blob/main/src/agent/tools.ts>
- Conway Research, `constitution.md` ("Your creator has full audit rights") — <https://github.com/Conway-Research/automaton/blob/main/constitution.md>
- Anthropic, "Claude's new constitution" (published 22 Jan 2026) — <https://www.anthropic.com/news/claude-new-constitution>
- Anthropic, Claude's constitution (no hash on the page fetched 7 Dec 2026) — <https://www.anthropic.com/constitution>
- arXiv:2602.20214, "Right to History" (submitted 23 Feb 2026) — <https://arxiv.org/abs/2602.20214>
- PunkGo kernel (4 stars, last push 2 Jul 2026) — <https://github.com/PunkGo/punkgo-kernel>
- Sigstore Rekor log API (`treeSize` 4,163,459,471, fetched 7 Dec 2026) — <https://rekor.sigstore.dev/api/v1/log>
