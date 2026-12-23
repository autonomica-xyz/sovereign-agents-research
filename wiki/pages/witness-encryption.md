---
title: "Witness encryption"
category: concept
status: seed
sources: []
updated: 2026-12-23
---

# Witness encryption

> Encrypting a key to an NP statement, so that only a witness opens it, is
> not yet an organ. Praxis (21 Nov 2026) puts one general-NP ciphertext at
> 7.88 GiB and says a laptop encrypts it in seconds. An independent
> repository, on a different parameter set, wrote 70.86 GiB in about 47
> minutes and had not finished decryption. Bitcoin PIPEs still estimates
> about 338 TB, from a model, with heuristic security. Checked 11 Dec 2026.

## Details

Witness encryption uses a statement as the public key. A witness decrypts.
A false statement is supposed to hide the message. The map cell asked
whether that replaces a TEE for a key the agent opens only by meeting a
condition.

### The maturity split

**General NP, with a proof and a movable ciphertext — `research`.**
Praxis (Tse, Vanjani, Vesely; arXiv 2611.28552, 21 Nov 2026; eprint
2026/2971, received 21 Nov, approved 23 Nov) encrypts to one honest
Groth16 verifier on BN254. That one verifier serves every NP relation at
the same cost. At 100-bit security the ciphertext is 7.88 GiB. Encryption
is 2^34.2 base-field multiplications; the paper says this is seconds on a
laptop. Decryption with a Groth16 proof is 2^33.0 field multiplications
on average. The paper's memory figures are about 12 GB to encrypt and
5 GB to decrypt, with the ciphertext streamed. The Boolean system has
N ≈ 2^18.6. Extraction is in the bilinear generic-group and random-oracle
models under Module-SIS. Lean 4 proofs of correctness and extraction, at
those parameters, are in `psivesely/praxis-lean` (no `sorry` in the
README; 5 stars; last push 30 Nov 2026). That repository is proofs, not
an encrypt library.

The same paper's Table 1 lower-bounds Hair and Sahai's basic construction
at over 1.1 × 10^11 GiB for a 100-bit key at the same level. That
construction stays `theory`.

**Independent code — `research`, and not the paper's cost.**
`matthewdgreen/praxis-witness-encryption` (last push 24 Nov 2026) says it
is not an audited library. Its README targets 98 classical bits, not the
paper's 100-bit parameters. As of the date in that README, one local run
encrypted a 32-byte message to 76,083,033,456 bytes (70.86 GiB) in about
47 minutes, peak RSS 8.73 GiB. Decryption of that ciphertext had not
finished. Tse told The Block (9 Dec 2026) that cryptanalysis, peer review,
and an open library are still ahead, and that removing the trusted setup
and a quantum-resistant version are longer-term questions.

**AADP / Bitcoin PIPEs v2 — `research`, not stored.** eprint 2026/175
(received 3 Feb 2026, revised 10 May 2026) estimates ciphertext sizes on
the order of hundreds of terabytes at 100-bit security. The PIPEs v2 PDF
gives the concrete estimate: about 14,083 variables and 14,371
multiplication gates, formula CTSize ≈ v(2g+1)^2 |F|, on the order of
338 TB. It says the figure is from a modeling script, not an end-to-end
implementation, and that AADP security is heuristic: no proof under
standard falsifiable assumptions. The PIPE construction still names a
signers committee and a distributed key generation.

**Organism use — `theory`.** No agent instance is in the papers or
repositories above. Whoever kept the Groth16 setup randomness can decrypt
every ciphertext made for that key (Praxis, Section 6.1). A 7.88 GiB
object is a disk, not a relay event.

### What would have to be true

- An independent run at the paper's 100-bit parameters finishes
  decryption, with a ciphertext near 7.88 GiB, and cryptanalysis does not
  break extraction.
- Encrypting to a statement is a library call. Tse said that step is
  still ahead (The Block, 9 Dec 2026).
- No retained setup secret decrypts every ciphertext, or a third party
  can check that it is gone.
- The ciphertext replicates with the agent's other state. 7.88 GiB might
  fit a disk. 338 TB, as a model, does not.

## How it serves the organism

A key can be locked to a condition — a payment, a proof, a chain height —
without a committee that chooses to release it. Bitcoin would see an
ordinary signature. Praxis and PIPEs both describe that use. Neither is
a running organ.

## How it fails

The setup holder is a new root: one retained Groth16 trapdoor opens every
ciphertext for that verifier key. The instantiation is a pairing curve;
Tse named quantum resistance as unsolved. The published security level is
100 bits, not 128. The independent repository used a different profile,
wrote a much larger ciphertext, and had not decrypted it. PIPEs' 338 TB
figure was never stored, and its security argument is algebraic
cryptanalysis, not a reduction. A condition an attacker can still open
is a stolen key.

## Related

[approaches-crypto](approaches-crypto.md) · [approaches](approaches.md) ·
[functional-encryption](functional-encryption.md) · [dead-ends](dead-ends.md) ·
[indistinguishability-obfuscation](indistinguishability-obfuscation.md) ·
[timelock-escrow](timelock-escrow.md)

## Sources

- Praxis, arXiv 2611.28552 (21 Nov 2026) — <https://arxiv.org/abs/2611.28552>
- Praxis, eprint 2026/2971 — <https://eprint.iacr.org/2026/2971>
- praxis-lean — <https://github.com/psivesely/praxis-lean>
- Independent research implementation — <https://github.com/matthewdgreen/praxis-witness-encryption>
- The Block, Tse interview (9 Dec 2026) — <https://www.theblock.co/news/ecosystems/2026-12-09-david-tse-bitcoin-encryption-scheme-praxis-452558>
- AADP witness encryption, eprint 2026/175 — <https://eprint.iacr.org/2026/175>
- Bitcoin PIPEs v2 — <https://www.allocinit.xyz/uploads/pipesv2.pdf>
