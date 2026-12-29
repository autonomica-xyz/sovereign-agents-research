---
title: "Indistinguishability obfuscation"
category: concept
status: seed
sources: []
updated: 2026-12-29
---

# Indistinguishability obfuscation

> A program any host can run, revealing only input-output behavior, is not
> yet an organ. The 2020 existence proof has no cost. The only measured
> run hides a key inside a public circuit: 4 input bits, 80-bit security,
> 85.19 minutes to evaluate, 88.05 GB on disk. The authors' estimate for
> a hidden circuit is at least 10^36 hours on one GPU. Checked 23 Dec 2026.

## Details

Indistinguishability obfuscation compiles a circuit so any two same-size
circuits with the same behavior are indistinguishable. Barak et al.
defined it (Crypto 2001, as cited by Jain, Lin, and Sahai). A host could
run the policy and not read it. It is not a TEE.

### The maturity split

**Existence — `theory`.** Jain, Lin, and Sahai (eprint 2020/1003,
received 19 Aug 2020, revised 12 Nov 2020) prove subexponentially secure
iO for every polynomial-size circuit from subexponential LWE, LPN, a
Boolean PRG in NC0, and SXDH. Polynomial security of those four
assumptions yields collusion-resistant public-key functional encryption,
not iO. The paper prints no circuit size, no runtime, and no
implementation.

**Measured code — `prototype`, and not the definition.** Machina iO
(28 Apr 2025) ran Diamond iO end to end. The post says the code differs
from the paper: the circuit stays public and only a hardcoded key is
hidden; the pseudorandom oracle is absent, so general functionalities
are not covered; the PRF is evaluated without FHE by reusing a secret
that depends on the evaluator's bits. Parameters are at least 80-bit
by the lattice estimator, not the paper's 100-bit target.

Benchmark 1, one input bit, AWS `i4i.8xlarge` (32 vCPUs, 256 GB), the
post's commit `f3b2fdc`, averages of three runs. Depth 0: obfuscate
15.80 min, load 4.575 min, evaluate 2.542 min, peak 34.30 GB, artifact
6.303 GB. Depth 10: obfuscate 129.3 min, load 42.16 min, evaluate
29.94 min, peak 225.1 GB, artifact 19.77 GB.

Benchmark 2, depth 0, `i4i.16xlarge` (64 vCPUs, 512 GB), commit
`a2fe732`. One bit: obfuscate 12.55 min, evaluate 2.925 min, peak
20.80 GB, artifact 6.303 GB. Four bits: obfuscate 372.8 min, evaluate
85.19 min, peak 270.5 GB, artifact 88.05 GB. Four bits is the largest
input that post reports having run. Both time and size grow faster
than linearly in depth and in input length.

**Hidden circuit — `research`, estimated, not run.** Diamond iO
(eprint 2025/236, received 15 Feb 2025, last revised 18 Jun 2026)
replaces recursive functional encryption with matrix products. The
abstract: the estimated transformation is at least 2^118-fold faster
than the prior one, and path-factorized decryption remains dominant.
Estimates go to 110 input bits. The paper says 101 input bits is the
minimum, at 100-bit security, for public-key encryption from one-way
functions and iO. Suegami and Ngo (1 Jul 2026): end-to-end evaluation
at least 10^36 hours; the homomorphic PRF over BGG+ encodings is more
than 99% of that and more than 10^36 hours on one GPU. One FHE
multiplication over those encodings: more than 10^16 hours on one GPU.

**A component, not a program — `research`.** Suegami (10 May 2026)
reports a modulo-q multiplication over BGG+ encodings on 8 RTX Pro 6000
GPUs: about 1.5 hours of preprocessing, online evaluation under 1
minute, 731 GB of preprocessing output, ring dimension 2^14, modulus
264 bits, chosen for correctness only. A Goldreich PRG on an encrypted
seed was not finished. From one gate on one H200, the estimate is 10
minutes of preprocessing if more than 10^12 GPUs are available, and 51
minutes online if more than 10^18 are available (ring dimension 2^16,
modulus 1120 bits).

**Hardware route — not an alternative.** HardCODE (eprint 2025/1989,
received 24 Oct 2025) stores a fixed-size key in a tamper-proof module
and obfuscates the ISCAS-85 C-17 circuit. The authors call that the
first practical demonstration of iO. The module is the hardware
software iO was supposed to remove. No overhead figure is used here.

**Repositories.** `MachinaIO/diamond-io` is archived. Last push 1 Jun
2026. Its README points at `MachinaIO/mxx`. mxx's README says research
code, not audited. Main tip `1ddf8d93ce47` (7 Nov 2026). No release.

**Organism use — `theory`.** No agent instance is in these papers or
repositories. The April 2025 post says iO is virtually worthless if the
obfuscator still knows the secret, and that running obfuscation inside
MPC is extremely impractical. A published program whose author kept the
key is a backdoor, not a sovereign mind.

### What would have to be true

- A measured evaluation of a hidden circuit, not a public circuit with
  a hidden key, at the paper's 100-bit parameters, on an input of at
  least 101 bits, finishes in minutes on hardware an agent can rent.
  The April 2025 post's largest measured input is 4 bits. The 110-bit
  figure is an estimate of at least 10^36 hours on one GPU.
- The obfuscator does not retain a secret that opens the program, or a
  distributed setup an agent can run is published and measured. The
  April 2025 post says that setup is unsolved.
- Cryptanalysis of evasive LWE and all-product LWE does not break the
  parameters in use. The April 2025 post listed four later attack papers
  and said they were still checking whether any apply. The 1 Jul 2026
  post says those counterexamples are not, by themselves, an attack on
  Diamond iO's sampler.

A person can read the benchmark and the archived repository. Re-running
the 4-bit case needs the 512 GB machine the post names, and the circuit
stays public. That does not produce an agent. Machina iO, a project
inside Privacy and Scaling Explorations, is the group publishing the
estimates. Low-leverage for a person.

## How it serves the organism

If it worked, a host could run the policy and learn only the outputs,
with no attestation and no vendor after setup. A hidden general circuit
is what later constructions still invoke for arbitrary functions.
Inner-product functional encryption does not need this.

## How it fails

The measured artifact is not the definition. Four input bits and a
public circuit do not hide a mind. The authors' estimate for the missing
piece is 10^36 hours on one GPU. Whoever obfuscated the program and kept
the key can open it. A hardware module that holds the key is a TEE by
another name. Diamond iO adds private-coin evasive LWE and all-product
LWE on top of the 2020 assumptions.

## Related

[approaches](approaches.md) · [approaches-crypto](approaches-crypto.md) ·
[functional-encryption](functional-encryption.md) ·
[witness-encryption](witness-encryption.md) · [dead-ends](dead-ends.md)

## Sources

- Jain, Lin, and Sahai, eprint 2020/1003 — <https://eprint.iacr.org/2020/1003>
- Suegami, Bottazzi, and Park, "Hello, world" (28 Apr 2025) — <https://machina-io.com/posts/hello_world_first.html>
- Diamond iO, eprint 2025/236 — <https://eprint.iacr.org/2025/236>
- Suegami and Ngo, "iO is not magic" (1 Jul 2026) — <https://machina-io.com/posts/io-is-not-magic-starting-points.html>
- Suegami, circuit-specific keys, part 4 (10 May 2026) — <https://machina-io.com/posts/circuit-specific-decryption-keys-for-fhe-part-4.html>
- HardCODE, eprint 2025/1989 — <https://eprint.iacr.org/2025/1989>
- diamond-io, archived — <https://github.com/MachinaIO/diamond-io> *(archived on GitHub, last pushed 1 Jun 2026; verified 29 Dec 2026)*
- mxx — <https://github.com/MachinaIO/mxx>
