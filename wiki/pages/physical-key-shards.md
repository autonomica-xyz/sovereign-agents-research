---
title: "Distributed physical key shards"
category: concept
status: seed
sources: []
updated: 2026-11-30
---

# Distributed physical key shards

> Splitting a key across buildings is a production cold backup for a human,
> and it is not an agent signing organ. SLIP-39 is Final and Trezor ships it.
> Reconstruction assembles the master secret, and every shipping design needs
> a person to open the container. `production` as human cold storage; `theory`
> as agent-sole custody. No agent instance found 30 Nov 2026.

## Details

### What ships

**Shamir shares on paper or metal.** SLIP-39 (Final, created 18 Dec 2017)
splits a BIP-32 master secret so fewer than the threshold leaks nothing. It
is two-level: 1–16 groups, 1–16 members each, and mostly incompatible with
BIP-39. Trezor Model T was the first hardware wallet to ship it. As of June
2024, Shamir backup is the default for Trezor Safe Family devices: 20-word
shares (128-bit) by default, 33-word optional, 1–16 shares, and the threshold
cannot be 1. The vendor's distribution step is "trusted friends and/or secure
locations."

**Hand-computable shares.** BIP-93 / codex32 (Draft, assigned 13 Feb 2023)
encodes a BIP-32 seed, splits it into up to 31 shares with a threshold of
2–9, and is designed so checksum, split and recovery use lookup tables. It
does not support passphrases or key hardening. Blockstream published the
worksheet booklet on 7 Sep 2023. The hand path exists so recovery need not
touch a computer. An agent cannot use it.

**Multisig packets in different buildings.** Glacier v0.94 Beta (PDF created
22 Apr 2019; still the file served 30 Nov 2026) is a personal protocol for
holdings of $100,000 or more. It says outright that it does not address
"preventing access to funds by a single individual." Default is 2-of-4, all
keys self-custodied: one in a home safe, three in safe deposit boxes or
private vaults, and not more than one packet in the same building. That
document's setup cost is over $600 in equipment and about 8 hours, excluding
shopping, printing, downloads and the trip to store the keys. Those are 2019
document figures, not a 2026 quote.

**Paid geographic multisig.** Casa's pricing page (fetched 30 Nov 2026):
Standard is $250/year, a 3-key vault, and includes a Casa-held key "used for
recovery or to co-sign when your other keys are out of reach." Premium is
$2,100/year, a 5-key vault with "wider geographic distribution," and ships
hardware. Private Client is $7,500/year. If Casa shuts down, the page says
you still hold your own keys and can recover with Sparrow or Electrum.
Whether Premium still counts the Casa key as one of the five was not stated.

### What a raid gets

Glacier's own text: a safe deposit box "could be destroyed in a disaster, or
be robbed (perhaps via identity theft), or intentionally seized." One
facility is one warrant. The FBI seized the nests of 700 boxes at US Private
Vaults under a warrant that expressly did not authorize a criminal search of
the contents. The Ninth Circuit (Snitko, 23 Jan 2024) later held that
inventory unlawful and remanded for the records to be sequestered or
destroyed. The boxes had already been opened. Spreading shares across
buildings raises the warrant count. It does not make a box unseizable.

### The agent gap

Shamir recovery assembles the master secret in one place. Threshold signing
([threshold-custody](threshold-custody.md)) never does, and that cell is
still unshipped for human-free cross-vendor recovery. Collecting a physical
share needs a body that can open a box. No published agent does this.

The nearest agent-facing design is Gong Agent Identity Protocol v0.2
(published 13 Apr 2026, updated 27 Apr 2026). The root is a human operator's
hardware-bound P-256 key, Shamir 2-of-N across the operator's own devices.
Recommended layout: iPhone, Watch and iPad (Secure Enclave), a printed cold
share, and a sealed envelope with a lawyer or spouse; any 2 of 5 reconstruct.
"Gong never holds a share." Agent keys are derived subsets and "cannot
outlive its operator's key." No deployment count was on the page.

## What would have to be true

1. An agent body that opens a physical container without a person. None found.
2. Reconstruction that does not assemble the master secret on a machine an
   adversary can snapshot. codex32 hand computation is the only shipping
   design that avoids a computer, and an agent cannot do it. Online shares
   that never assemble are the threshold-signing cell, not this one.
3. A published instance of an agent paying vault rent and retrieving a share
   itself. None found 30 Nov 2026.
4. A share-holder who cannot be compelled to hand the share to a warrant
   instead of to the agent. Casa, a bank, a lawyer and a spouse all can.

## How it serves the organism

A cold backup that survives one fire, one theft or one warrant, if the other
shares sit in other buildings and the threshold was not met. Useful as a
disaster copy held by a principal who can walk. Not a live signing path.

## How it fails

The collector is a person, the control point the legal cell already found
cannot be removed ([approaches-legal](approaches-legal.md)). Glacier does not
even claim to stop a single individual who can reach the threshold. A
coordinated seizure of enough locations still reconstructs. A single
private-vault company is one nest (USPV, 700 boxes). Shamir recovery puts the
whole secret on one machine; a snapshot at that moment is the key. Glacier is
for infrequent access — an always-on agent cannot wait on a trip to three
banks. A Casa-held key is a company co-signer. A trusted-contact envelope is
a human who can be served.

## Related

[survive](survive.md) · [threshold-custody](threshold-custody.md) · [approaches-physical](approaches-physical.md) · [approaches-legal](approaches-legal.md) · [smart-contract-vaults](smart-contract-vaults.md) · [approaches](approaches.md)

## Sources

- SatoshiLabs, SLIP-0039 (Final, created 18 Dec 2017) — <https://github.com/satoshilabs/slips/blob/master/slip-0039.md>
- Trezor, "What is Shamir backup?" — <https://trezor.io/learn/advanced/standards-proposals/what-is-shamir-backup>
- BIP-93, codex32 (Draft, assigned 13 Feb 2023) — <https://github.com/bitcoin/bips/blob/master/bip-0093.mediawiki>
- Andrew Poelstra, "Codex32: A Shamir Secret Sharing Scheme" (7 Sep 2023) — <https://blog.blockstream.com/codex32-a-shamir-secret-sharing-scheme>
- Glacier protocol v0.94 Beta (PDF created 22 Apr 2019) — <https://glacierprotocol.org/assets/glacier.pdf>
- Glacier, "Multi-signature security" — <https://glacierprotocol.org/docs/overview/multi-signature-security/>
- Glacier, "Store cold storage data" — <https://glacierprotocol.org/docs/deposit/store-data/>
- Casa pricing (fetched 30 Nov 2026) — <https://casa.io/pricing>
- Snitko v. United States (9th Cir. 23 Jan 2024) — <https://law.justia.com/cases/federal/appellate-courts/ca9/22-56050/22-56050-2024-01-23.html>
- Gong, "Agent Identity Protocol v0.2" (13 Apr 2026, updated 27 Apr 2026) — <https://www.gong.com/protocol>
