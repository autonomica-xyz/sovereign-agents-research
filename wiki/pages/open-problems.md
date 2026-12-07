---
title: "The 5 hard open problems"
status: stable
sources: [docs/adversarial-review.md, docs/research-notes.md]
updated: 2026-12-07
---

# Hard open problems

From [adversarial-review.md](../../docs/adversarial-review.md) (steelmanned,
fact-checked) and [research-notes.md](../../docs/research-notes.md).

1. **Backdoor-free key continuity.** Deployable threshold/MPC signing across
   heterogeneous TEEs (SEV-SNP, TDX, ARM CCA/Nitro) where the long-term key
   survives permanent loss of any one vendor, host or custodian minority;
   recovery by attested-enclave quorum only, no human quorum; policy changes
   only through that quorum. What breaks under a TEE.fail-class physical
   compromise of one vendor?
2. **Identity across upgrades.** Verify build N+1 is the legitimate successor
   of N (same identity and keys) without trusting the developer's signing key
   — reproducible builds, measurement transparency log, timelocked on-chain
   upgrade policy. How do emergency patches fit without becoming a bypass?
3. **Proving there is no hidden control path.** Can the organism prove,
   to itself and to counterparties, that no out-of-band path exists that can
   read, steer, stop or move its funds (no debug port, operator API, recovery
   flow or upgrade key), and keep that true across migration? See
   [recovery-path-takeover](recovery-path-takeover.md) and
   [op-self-authorized-succession](op-self-authorized-succession.md).
4. **Attestation without trusting chip vendors or physical security.** What
   combination of multi-vendor attestation, ZK proofs of inference, or
   optimistic re-execution verifies execution when any vendor's attestation key
   may be extracted? Overhead today for 7B–70B inference; why 0/13
   confidential-inference providers pass end-to-end checks?
5. **Fork-free migration of sealed state.** Move sealed memory and keys across
   vendors/operators with an attested handoff no operator or human can read in
   transit and provable destruction of the source, so the agent can't be
   cloned.


## Status notes 2026-11-22 (research pass 1)

- **#1**: closest deployed analogs — NEAR MPC (TDX-only, presignature-free,
  attested migration), Lit Chipotle (SGX+AMD attestation, 21 Nov), Signal
  SVR3 (cross-vendor recovery, backup keys). Freysa *specs* human-free
  cross-TEE recovery but hasn't shipped it. Still open.
- **#2**: ERC-733 draft v4 formalizes Stage 0–3 (prototype → dev-proof →
  decentralized TEE network → trustless); dstack-tutorial documents
  timelock-exit + on-chain upgrade authorization; IETF
  draft-reddy-seat-cc-workload-identity (Oct 2026) on binding attestable
  identity to rotating keys. No agent-authorized succession yet.
- **#4**: confidentialinference.net on 7 Dec 2026 lists 12 providers and
  92 models (was 89 on 6 Dec). Attestation page: 9/105 end-to-end
  verified, 90/105 hardware+TCB. Confidential AI is still cluster-verified
  and 0/1 catalog models explicitly checked. Chutes still flags models
  confidential — supply is not the same as a model-level independent check.
