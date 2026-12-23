---
title: "Dead ends"
status: stable
sources: [docs/state-of-the-art.md, docs/research-notes.md]
updated: 2026-12-23
---

# Dead ends (ruled out, with reasons)

From [state-of-the-art.md](../../docs/state-of-the-art.md) and
[research-notes.md](../../docs/research-notes.md).

- **Trusting a single TEE vendor** — TEE.fail / WireTap / Battering RAM /
  SGX.fail break each vendor's root; a leaked attestation key lets an attacker
  join a quorum with fake members.
- **iO / witness encryption as a key vault today** — the measured Diamond
  iO run hides a key in a public circuit, not the circuit. The
  hidden-circuit estimate is at least 10^36 hours on one GPU
  ([indistinguishability-obfuscation](indistinguishability-obfuscation.md)).
  A Nov 2026 witness-encryption preprint is 7.88 GiB and still not a vault
  ([witness-encryption](witness-encryption.md)).
- **zkML at 70B** — no published 70B zk proof; zkLLM 13B <15 min is the
  frontier.
- **Proof of deletion as anti-cloning** — impossible to prove; use a
  quorum/ledger that refuses a second live key holder.
- **One code repo, one reseller, one cloud, one relay** — every observed
  kill-vector [organisms](organisms.md).
- **Public on-chain survival balances** — shows predators how close it is to
  death.
- **Treating attestation as proof a host is safe** — it proves a measurement,
  not the host.
- **Rejected framings** — "accountable custody", owner-held halt keys,
  "sovereign ≠ unstoppable" ([record of rejection](../../docs/adversarial-review.md)).

