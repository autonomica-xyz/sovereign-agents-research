---
title: "Timelock and timed-release escrow"
category: concept
status: seed
sources: []
updated: 2026-12-17
---

# Timelock and timed-release escrow

> A ciphertext that opens on a clock, with no hardware the agent holds, is a
> product on one side and a missed year on the other. drand quicknet was still
> signing on 17 Dec 2026 (round 34889861 served at 02:03 UTC). The tlock README
> says that signature is the decryption key, and that the holder of the
> ciphertext can use it. The puzzle designed for 35 years was solved in three
> and a half on a consumer CPU. Checked 17 Dec 2026.

## Details

The map cell asked for timed release with no hardware: a key that stays
closed until a time, then opens, without a TEE and without a person holding
a share.

### The maturity split

**Committee reveal — `production`.** tlock (eprint 2023/189, received
13 Feb 2023) encrypts to a future drand round with Boneh–Franklin identity-based
encryption. The League of Entropy's threshold BLS signature on that round is
the private key. The network does not have to know the ciphertext exists.
`tle` wraps an age key (ChaCha20-Poly1305), not the file. Latest release
**v1.2.0** (21 Aug 2024). Main's last push is 16 Nov 2026, a dependency bump.
The README on main mentions v1.3.0 decryption auto-detection; that tag is not
the latest release. Kudelski (23 May 2023) found 1 high, 5 medium and 3 low
issues; all corrected at the time of the post. Timevault's page (HTTP 200)
says it is running against mainnet.

Quicknet is the only mainnet chainhash the README names for timelock
(`52db9ba70e0cc0f6eaf7803dd07447a1f5477735fd3f661792ba94600c84e971`). Its info
endpoint returned period 3, genesis 23 Aug 2023 15:09:27 UTC, scheme
`bls-unchained-g1-rfc9380`. evmnet (BN254, genesis 28 Sep 2024) is a different
chain. The README does not list it as a timelock chain.

**The committee is not a current number.** The partner page says 15
organizations. The last threshold on a page fetched here is the 16 Oct 2023
post: 12 of 22 nodes. The info endpoint does not print a threshold. The spec
requires the threshold to be above half the nodes.

**No-trust puzzle — `research`, and the deployment missed its year.** CSAIL
(29 Apr 2019): LCS35 is roughly 80 trillion successive squarings, announced
in April 1999, not expected to fall for 35 years. Bernard Fabrot solved it
in three and a half years on an Intel Core i7-6700 with GMP, 15 years early.
A second team, on an FPGA, was on track to finish in about two months as of
that article. Rivest: the sequential challenge is unbroken; the cost of one
squaring fell by more than he predicted. Whoever keeps the factors opens
immediately. No published 2026 squaring rate was on the pages fetched.

**A proof that the solution is useful — `research`.** eprint 2025/225 adds a
proof that the hidden solution satisfies an NP relation, so a solver can
check before spending the squarings. The paper's comparison: a Groth16 proof
that a time-lock hides a BLS signature takes 1.37 seconds to prove and 1 ms
to verify, at constant size, after a one-time transparent setup for the time
parameter. That is the proof, not the solve. Solving is still that many
sequential squarings. Not a shipped library.

**Organism use — `theory`.** No agent instance is in the sources fetched. A
published tlock ciphertext is a timed public reveal. The README's way to keep
the plaintext private after the round is a second layer (an age passphrase,
then tlock). That passphrase is a new root. A dead agent does not type it.

### What would have to be true

- The agent can name the current threshold. That set cannot be compelled to
  sign early, and it will still sign when the round arrives.
- A ciphertext can be revoked, or every copy aimed at an early round can be
  destroyed. Publication is not revocable.
- For a delay with no committee: a sequential bound that survives the
  hardware speedup that opened LCS35 fifteen years early, and destroyed
  factors a third party can check.
- A post-quantum threshold identity-based encryption. The docs page says none
  is widespread. The README's "at least 5 years" is the team's horizon, not
  a measurement.

## How it serves the organism

A dead-man switch with no disk the agent must keep spinning, and no person
who agrees to open a box. The docs list transfer of assets or passwords upon
death as a use. While the agent is alive it encrypts the next copy further
out. When it is not, the round opens the last copy for whoever kept it.

## How it fails

After the round, the ciphertext is public to its holder. A committee that
stops publishing never opens it. fastnet is the fetched case: Protocol Labs
relays have returned 404 since 7 Oct 2024 ("no longer being relayed");
Cloudflare has returned 410 since 18 Sep 2024. The July 2023 post said
members would delete shares. A page that states the deletion happened
was not found.

An insider path sat in production from the v2 release (June 2024) until
v2.1.0 (19 Feb 2025). A League operator could issue distributed-key commands
on other nodes' private ports, reshare, and cut the threshold until the
group key was theirs. The 21 Mar 2025 postmortem calls that a full group
private-key recovery and says it was not exploited, because it would have
been loud. That is the team's statement. The fix is a port split.

Quantum breaks BLS and the identity-based scheme. The README says no
post-quantum signature scheme thresholdizes into a replacement. The factors
of an RSA puzzle are the same kind of root: whoever kept them does not wait.

## Related

[approaches-crypto](approaches-crypto.md) · [approaches](approaches.md) ·
[smart-contract-vaults](smart-contract-vaults.md) ·
[witness-encryption](witness-encryption.md)

## Sources

- tlock, eprint 2023/189 — <https://eprint.iacr.org/2023/189>
- tlock README — <https://github.com/drand/tlock>
- Timelock docs — <https://docs.drand.love/docs/timelock-encryption>
- League of Entropy partners — <https://drand.love/loe/>
- quicknet launch (16 Oct 2023) — <https://docs.drand.love/blog/2023/10/16/quicknet-is-live>
- fastnet sunset plan (3 Jul 2023) — <https://docs.drand.love/blog/2023/07/03/fastnet-sunset-quicknet-new>
- Kudelski audit (23 May 2023) — <https://kudelskisecurity.com/research/audit-of-drand-timelock-encryption>
- drand v2.0 postmortem (21 Mar 2025) — <https://docs.drand.love/blog/2025/03/21/drand-v2-0-postmortem/>
- LCS35 solved, MIT CSAIL (29 Apr 2019) — <https://www.csail.mit.edu/news/programmers-solve-mits-20-year-old-cryptographic-puzzle>
- Verifiable time-lock puzzles, eprint 2025/225 — <https://eprint.iacr.org/2025/225>
