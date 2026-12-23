---
title: "Functional encryption and one-time programs"
category: concept
status: seed
sources: []
updated: 2026-12-23
---

# Functional encryption and one-time programs

> A key that reveals only a function of hidden state, or a program that runs
> once, does not yet give an agent a mind without a TEE. The libraries that
> exist compute an inner product or a quadratic, and their authors say not to
> use them in production. A 2026 logistic-regression experiment is faster than
> the previous paper and still takes 15 to 28 minutes. Classical one-time
> programs are impossible in software; the 2022 construction needs a counter
> lockbox, which is trusted hardware. Checked 5 Dec 2026.

## Details

The map cell is two primitives that were supposed to replace an enclave.
Functional encryption (FE) lets a key holder learn f(x) from an encryption of
x and nothing else. A one-time program runs on one input and cannot be run
on a second. Neither is a place to keep a mind.

### The maturity split

**Inner-product and quadratic FE — `prototype`, dormant.** FENTEC (Horizon
2020 grant agreement 780108; period-2 reporting ran 1 Jul 2019 to 28 Feb
2021) published CiFEr and GoFE. CiFEr's README says the API is not stable
and the library "should not be used in production." Last commit on master:
19 Feb 2021. 93 stars. No release. GoFE's README says the same. Master last
commit 29 Aug 2022 (`ccc7482`). 196 stars. No release. The other branches
are dependabot module bumps, not scheme work. The function class is an
inner product or a quadratic polynomial, plus attribute-based encryption.
Not a policy. Not a forward pass.

**Noisy quadratic multi-client FE — `research`.** QUILT (eprint 2026/1033,
AsiaCCS 2026) trains a private logistic regression. Table 3: 189 records
and 9 attributes in 15 minutes, against 72 minutes for the prior scheme
ZSHA; 380 records and 8 attributes in 21 minutes (ZSHA 144); 575 records
and 8 attributes in 28 minutes (ZSHA 186). That is the paper's 4.8× to
6.8×. Table 2's machine is a VM with 425 GB of DDR-5 and 22 CPU threads.
The older AGT setup exceeds 10 hours even for a small number of clients
and a short plaintext. QUILT allows one ciphertext per slot unless the
label changes. Discrete-log time is not in the figures. The paper says
schemes for arbitrary functions "are still far from being applicable in
practice."

**General FE — `theory`.** Cini, Ramacher, Slamanig, Striecks and Tairi
(Journal of Cryptology, 15 Dec 2023): constructions for general
functionalities rely on indistinguishability obfuscation, or on a severe
limit on the number of keys, and are "beyond practical interest." For
inner products, n decryption keys on a dimension-n vector recover the
plaintext. Handing out a key per query hands out the state.

**Classical one-time programs — `research`, and it is hardware.** Eldridge,
Goel, Green, Jain and Zinkus (eprint 2022/1257, TCC 2022): impossible
purely in software in the standard model. Their construction needs O(1)
counter lockboxes per input bit, assuming one-way functions, or O(λ)
lockboxes in total if malicious-receiver laconic oblivious transfer
exists. A lockbox is a password-attempt counter in a secure element or a
cloud HSM. They name Apple's SEP, Google's Titan M2, and the HSMs behind
consumer backup vaults, and they say those products are configured to
protect a key even from the manufacturer or the cloud provider. The same
paper says that if an enclave is already trusted, it is easier to run the
program inside the enclave. The paper does not point at a compiler. Goyal
and Goyal's blockchain route is cited there and was not re-read this run.

**Quantum one-time programs — `theory`.** eprint 2026/300: under LWE, a
plain-model one-time program exists for pseudorandom functionalities, not
for general programs; the general randomized class still needs
indistinguishability obfuscation. eprint 2026/413 (received 28 Feb 2026,
revised 5 Oct 2026, preprint): a generic best-possible one-time compiler
cannot exist even for classical randomized functionalities, assuming SZK
is not contained in BQP. eprint 2026/2498 still uses stateless trusted
hardware. In their noise example a signature token is 39,801 BB84 qubits.

**The organism use — `theory`.** No source fetched this run shows an agent
whose spend, migrate, or refuse rule is an FE key or a one-time program,
on a host that holds neither the master key nor the lockbox.

### What would have to be true

1. A published FE evaluation of an agent policy, in seconds, with a
   ciphertext that fits a message, where issuing more than n keys does not
   recover the state.
2. A one-time compiler a classical host can run, whose one-time state that
   host cannot reset, and that does not reduce to trusting an enclave or a
   phone secure element the agent does not hold.
3. One published agent that uses either, with the host holding neither the
   master key nor the lockbox.

A person can clone GoFE and compute an inner product. That does not produce
an agent. A consortium already spent a Horizon 2020 grant on the libraries,
and the libraries forbid production use. The euro amount was not on the
CORDIS pages fetched this run. Another grant does not change the function
class. Low-leverage for a person.

## How it serves the organism

If the agent holds the master key and a hostile disk holds only Enc(state),
a function key reveals a weighted sum and not the state. That is a narrow
query, and n keys undo it. A one-time program would let a host run a policy
once without keeping a copy it can re-run. The constructions that exist put
the one-time state in hardware the agent does not hold, or in an enclave it
would be easier to just trust. That is not an exit from TEEs.

## How it fails

The function class is the failure. An inner product is not a mind and not a
policy. n keys recover the vector. QUILT's one-ciphertext rule and a
15-minute training on 189 rows do not evaluate a transformer. The lockbox
is a vendor product (a phone element, a consumer backup HSM), not a VPS the
agent boots. Eldridge records that the easier path, once an enclave is
trusted, is to run the program there. Quantum plain-model results cover
pseudorandom functions, and the October 2026 impossibility says a generic
best-possible compiler does not exist under a standard assumption. No price
was found this run.

## Related

[approaches-crypto](approaches-crypto.md) · [approaches](approaches.md) ·
[fhe-inference](fhe-inference.md) · [dead-ends](dead-ends.md) ·
[witness-encryption](witness-encryption.md) ·
[indistinguishability-obfuscation](indistinguishability-obfuscation.md) ·
[signal-svr3](signal-svr3.md)

## Sources

- CiFEr — <https://github.com/fentec-project/CiFEr>
- GoFE — <https://github.com/fentec-project/gofe>
- FENTEC, grant 780108 — <https://cordis.europa.eu/project/id/780108>
- FENTEC period-2 reporting — <https://cordis.europa.eu/project/id/780108/reporting>
- QUILT, eprint 2026/1033 — <https://eprint.iacr.org/2026/1033>
- Cini et al., Journal of Cryptology, 15 Dec 2023 — <https://doi.org/10.1007/s00145-023-09486-y>
- Eldridge et al., eprint 2022/1257 — <https://eprint.iacr.org/2022/1257>
- eprint 2026/300 — <https://eprint.iacr.org/2026/300>
- eprint 2026/413 — <https://eprint.iacr.org/2026/413>
- eprint 2026/2498 — <https://eprint.iacr.org/2026/2498>
