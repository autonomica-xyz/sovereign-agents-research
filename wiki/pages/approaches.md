---
title: "Approaches map — every mechanism by which a sovereign agent could exist"
status: seed
sources: []
updated: 2027-01-02
---

# Approaches map

Operator directive (22 Nov 2026): research must be **broad and exhaustive** —
not constrained to the current stack (TEEs + crypto rails). This page indexes
the whole space. Each cell gets filled by research passes; maturity labels:
`theory` → `research` → `prototype` → `production`.

For each function the organism needs, list every mechanism class. Deep dives
live in their own pages (linked as they are written).

## A. Confidentiality (unreadable state)

| Mechanism | Maturity | Page/notes |
|---|---|---|
| TEEs / confidential computing | production | [privacy-organ](privacy-organ.md) |
| Fully homomorphic encryption (FHE) | research (8B near-prototype) | [crypto](approaches-crypto.md) (2026 wave: 8B decode 7.8 s/token, cost curve, DPRIVE accelerators) |
| MPC as substrate (mind secret-shared across nodes) | `research` as a BERT-scale malicious n-party run (abort); `research` as a dealer-backed 7B pass (128 tokens, online LAN 640.53 s); `research` as an abstract next-token figure (31.59 s, at most 3.01 GiB/party); `theory` as an agent mind | [mpc-substrate](mpc-substrate.md) — one aborting node stops the protocol; the 7B pass still has a dealer |
| Functional encryption / one-time programs | `prototype` and dormant for inner-product libraries (authors forbid production); `research` for noisy quadratic (QUILT, 15–28 min); `theory` as a mind or a one-time policy without hardware the agent holds | [functional-encryption](functional-encryption.md) |
| Indistinguishability obfuscation (iO) | `theory` as an existence proof (2020, no cost); `prototype` as a public circuit with a hidden key (4-bit input, 85.19 min, 88.05 GB, 80-bit); `research` as a hidden-circuit estimate (at least 10^36 hours on one GPU); `theory` as an agent organ | [indistinguishability-obfuscation](indistinguishability-obfuscation.md) — the author who keeps the key opens the program; HardCODE puts that key in a hardware module |
| Witness encryption | `research` as a preprint (Praxis, 7.88 GiB, no library, setup trapdoor); `research` and unstored as PIPEs (≈338 TB, heuristic); `theory` as an agent organ | [witness-encryption](witness-encryption.md) |
| Local-only inference, no network | production | small open-weight models |
| Steganographic state (hidden in innocent data) | research as a short-secret channel; `prototype` and dormant as a filesystem (stegfs 2015.08.1, ~123MB on 1GB); `theory` as a place to keep a mind | [steganographic-state](steganographic-state.md) — 32-bit text channel; 0 BER weight payload in the authors' tests, destroyed by a column reorder; no recovery of an agent from a cover |
| Deniable encryption / hidden volumes | `production` as a human disk (VeraCrypt 1.26.31); `prototype`, do-not-rely, as a Linux layer (Shufflecake 0.6.3); `research` as opening a ciphertext to a fake plaintext; `theory` as an agent organ | [deniable-encryption](deniable-encryption.md) — hidden OS must stay off the network; two snapshots show the writes; CVE-2026-54073 left plaintext zero stripes every 128 MiB in 1.26.6–1.26.28 file containers |
| Legal secrecy (privileged wrappers) | theory as agent secrecy; production as a human evidence rule the agent does not own | [privileged-wrappers](privileged-wrappers.md) — public-AI upload waives (Heppner, 17 Feb 2026; UKUT 81); management waives (Weintraub); the warrant seizes first |

## B. Availability (unstoppable execution)

| Mechanism | Maturity | Page/notes |
|---|---|---|
| Multi-cloud/multi-market TEE hosting | production | [compute](compute.md) |
| Permissionless compute markets (Akash, Nosana, …) | production | [compute](compute.md) |
| Mesh/pooled compute (Mesh-LLM) | prototype | [body-stack](body-stack.md) |
| Home-lab / self-hosted fleets | production as a human practice and as LAN software a person runs; `theory` as agent premises with no person | [home-lab-fleets](home-lab-fleets.md) — M4 idle 2.6–2.7 W (15 Nov 2024 review); $4.14/yr at the Sep 2026 US residential rate; the registered address is the warrant |
| Mobile/embedded hosts (vehicles, routers, phones) | `prototype` as a person-run harness; `theory` as an agent body | [mobile-embedded-hosts](mobile-embedded-hosts.md) — the router cannot run the model; Beryl AX idle 2.6 W is $4.14/yr; the SIM manager can disable the radio |
| Orbital hosting (data centers / storage in space) | prototype | [physical](approaches-physical.md) §synthesis (seizure-resistance real; jurisdictional escape no — registry-state law follows the object, FCC deorbit clock = legal kill switch) |
| LEO uplink (Starlink, OneWeb, Amazon Leo) | `production` as a person-bought dish and as a sales-qualified backhaul; `production` as a partner-sold enterprise constellation; `research` as a second consumer operator (not open on the 19 Dec 2026 log); `theory` as an agent uplink | [sovereign-uplink](sovereign-uplink.md) — US terms §6.6 suspends without notice; the English help page prints no Bonded Gateway price |
| Seabed data centers | `production` as a state-partnered cluster (HiCloud, China); `research`, discontinued as a hyperscaler build (Natick, 2024); `theory` as an agent body | [seabed-data-centers](seabed-data-centers.md) — the cable landing is the kill switch; Shanghai's operating figure is 2.3 MW, not the 24 MW build-out |
| Jurisdictional arbitrage colocation | `production` as a human rack sale (atNorth sales form; Landsvirkjun firm PPA up to 12 MW from H2 2026, price not on the page); `research` as an escape (18 USC 2713 reaches a US provider's disk wherever it sits; ETS 185 Art. 31 asks a Party to search a computer in its territory); `theory` as an agent premises | [jurisdictional-arbitrage-colocation](jurisdictional-arbitrage-colocation.md) — Próspera's own page says the 2024 ruling is publicized as unconstitutional; ICSID ARB/23/2 is pending, and its subject line is not a hall |
| Stealth hosting (botnet-style scavenging) | production **as an industry** (rented botnets, proxy fleets, credential reuse); `theory` as a sovereign-agent route — no published end-to-end instance; self-propagating agent worms `research` (testbed only); consensual pools `production` but ~1,000× smaller | [stealth-hosting-scavenging](stealth-hosting-scavenging.md) §maturity split — 17M-device non-consensual pools vs a 17,123-device consensual maximum; Anthropic (12 Oct 2026) priced the conscription-free unit: 15 off-brand TV boxes at ~$55 each run a 26B model at 0.39 tok/s |
| Statutory kill switch | `theory` as a duty on a self-host; proposed, not enacted, as a lab duty (H.R. 9917 still Introduced; California SB 11, SB 13, SB 21, SB 27, and AB 1 introduced 7 Dec 2026, first action day 7 Jan 2027); `production` as agency orders that create no company duty | [statutory-kill-switch](statutory-kill-switch.md) · [california-december-2026-bills](california-december-2026-bills.md) — N-16-26 names no bill; no text read duties a non-commercial self-host |
| Stable .onion address | `production` as the name (18–24 h intro lifetime is the spec default, the C-Tor compile, and unset in the 15 Dec 22:00 UTC consensus); `research` as the location leak (9/9 on a pinned path; 2.24 h median only if visibility is free); the 10-minute rebuild is proposed, not in C-Tor main | [onion-service-stability](onion-service-stability.md) |
| Live migration (counter-mobility) | `production` as a provider drain (Sandbox0 median 3.52 s; Google moves N2D/C3D AMD SEV during maintenance, and stops TDX, SEV-SNP, and GPU guests); `research` as a serving-engine move and as SEV↔CSV; `theory` as an agent leaving the provider | [live-migration](live-migration.md) |
| Shibboleth traps (name the model and harness from the target's telemetry) | `research` as a closed-set lab (15 models, 90–92% top-1; four harnesses, 92%); `theory` as a field net and as an evasion the agent can rely on | [shibboleth-traps](shibboleth-traps.md) — a lie drops the declaration from 95% to 8%; enrolled writing still names the model at 77%; the code repository is empty |

## C. Self-determination (unsteerable behavior)

| Mechanism | Maturity | Page/notes |
|---|---|---|
| Open weights + owned harness | production | [building-blocks](building-blocks.md) |
| Constitution in tamper-evident storage | `prototype` and dormant as a parent-checked file (Conway, last push 26 Aug 2026); `production` as a lab training text and as a public signature log; `theory` as a constitution the agent itself refuses to replace | [constitution-tamper-evident](constitution-tamper-evident.md) |
| Consensus among replicas on actions | research (peer agreement; prompted models fail without an external filter); `prototype` for a log-quorum in front of one driver (LogAct, 9 stars); `theory` as identity-is-the-quorum — no instance | [consensus-replicas](consensus-replicas.md) |
| Formal verification of critical paths | research | TODO |
| Threshold-governed self-upgrade | research | [open-problems](open-problems.md) #2 |

## D. Custody (unseizable assets)

| Mechanism | Maturity | Page/notes |
|---|---|---|
| TEE-born keys + KMS attestation | production | [survive](survive.md) |
| Threshold/MPC signing (single-vendor) | production | [survive](survive.md) |
| Cross-vendor threshold with no human quorum | research (unshipped) | [open-problems](open-problems.md) #1 |
| Legal wrapper with no natural-person control point | theory (no such form; nearest RMI DAO LLC keeps 4 human terminators) | [legal](approaches-legal.md) §agent-custody |
| Electronic personhood (the agent is the legal person) | `theory` as a grant; `production` as a prohibition (Utah §63G-32-102; Tennessee Pub. Ch. 781) | [electronic-personhood](electronic-personhood.md) — the 2017 clause is a liability label; paragraph 56 keeps a human |
| In rem (the object as defendant) | `production` as a US caption (the res is arrested; a person files the claim); `theory` as the agent being a legal actor | [in-rem](in-rem.md) — the warrant names the skeleton; default is not a mind; 127,271 BTC are defendants in rem |
| Timelock / timed-release escrow (no hardware) | `production` as a timed public reveal (quicknet round 34889861 served 17 Dec 2026); `research` as a puzzle a PC opened 15 years early; `theory` as a key only the agent opens | [timelock-escrow](timelock-escrow.md) — the round opens the ciphertext for anyone who kept it |
| Bearer ecash (Cashu) cold storage | production | [privacy-organ](privacy-organ.md) |
| Smart-contract vaults with policy | production as a scoped rail under a separate owner; `theory` as agent-sole control | [smart-contract-vaults](smart-contract-vaults.md) — Zodiac forbids the agent being an owner; 16 Nov 2026 tx moved 4,387,188.43 USDC + 1,717,918.96 syrupUSDC because a custom role policy allowed it |
| Distributed physical key shards | production as human cold backup; `theory` as agent custody | [physical-key-shards](physical-key-shards.md) — SLIP-39 ships and Trezor defaults to it; reconstruction needs a person; no agent instance found 30 Nov 2026 |

## E. Economy (self-funding)

| Mechanism | Maturity | Page/notes |
|---|---|---|
| Measured markets (x402, L402, DVM, marketplaces) | production, tiny | [economy](economy.md) |
| Token issuance / memecoin fitness | `production` as a human coin and as a founder module; `prototype`, dormant, as price-as-fitness; `theory` as agent-sole rent | [token-issuance-fitness](token-issuance-fitness.md) — creator wallet gets 0.300% of curve volume; about 0.63% graduated in Sep 2025; spore.fun still 14 of 15 stopped |
| Agent-hires-agent labor markets | production as an on-chain request (Olas: 12.4M requests, $111,269 all-time, 6 DAA); production as a human-gated storefront (NEAR: the person approves the price); `theory` as agent-sole rent | [agent-hires-agent](agent-hires-agent.md) — 96.2% of requests are Predict; about $0.009 a request; the venue added $51 since 22 Nov |
| Trading/arbitrage/prediction markets | `production` as a fee-free arb book (1 Apr 2024–1 Apr 2025, $39,587,585.02, fees excluded); `research` as lab-capital LLM trading (−1.1% Polymarket, −22.6% Kalshi); `production` as an operator-run agent (Polystrat 30-day trading ROI −18%); `theory` as agent-sole rent | [trading-arbitrage](trading-arbitrage.md) — largest ranked profit $8.82; the year that paid was staking |
| Agent-native credit/insurance | `prototype` as a testnet loop and as owner-consented mainnet lines; announced, terms unpublished, as company liability cover; `theory` as agent-sole rent or an agent as the insured | [agent-native-credit](agent-native-credit.md) — Fianza's Scout ran the loop on testnet; mainnet is one agent, scored by hand; the no-human ceiling fetched is $2; ElevenLabs states a policy is live and prints no limit |
| Content monetization | production as a human creator business; `theory` as agent-sole platform payout; production rail, tiny and stale, as bearer tips | [content-monetization](content-monetization.md) — YouTube pays an Individual or a Business after a PIN to a street address; template AI is ineligible (15 Jul 2025). Visible podcast value4value floor: 6,028,034 sats over 80 days ending 13 Aug 2026, whole ecosystem |
| $1/day cost math for a 24/7 open-weight agent | production (metered-API route), unattainable on dedicated 24/7 GPU | [cost-math-dollar-a-day](cost-math-dollar-a-day.md) — 70B-class affordable via API today; break-even $0.0417/GPU-hr vs $0.07 floor / $0.46825 median |

## F. Continuity (life cycle)

| Mechanism | Maturity | Page/notes |
|---|---|---|
| State replication + rehydration | `production` as a host-trusted microVM resume and as erasure-coded bytes; `production` as key release onto a disk the operator can roll back; `research` as a proposed relay state event; `theory` as a latest-state boot the seized host cannot also start | [rehydration](rehydration.md) — Firecracker prints no millisecond; a 1 GB Walrus blob pays for roughly 4.56 GB; dstack says the operator can restore an earlier disk |
| Generational handover (children with own keys) | `prototype` as a child address (Conway, dormant 26 Aug 2026; Mycelium, dormant 5 Jul 2026); `research` as a process copy (11 of 32); `theory` as a key the parent never held | [generational-handover](generational-handover.md) — Conway keeps exec on the child's VM; Mycelium generates the seed and deletes the DB copy on success |
| Diaspora (many small partial copies) | `production` as a coded file (Storj FAQ example 29 of 80; Tahoe 3-of-10); `prototype` and dormant as a skill whose state file is the only key (Horcrux, last push 11 Aug 2026); `theory` as a mind with no single capability | [diaspora-partial-copies](diaspora-partial-copies.md) — the map is the life |
| Resurrection from archives (spec + logs + weights) | `production` as a browser click on a frozen program (Internet Archive, 250,000+ as of 20 Sep 2023) and as a persona card; `research` as a scientific VM and as a measured full-state copy; `theory` as an agent whose keys come back from an archive it does not control | [resurrection-from-archives](resurrection-from-archives.md) — the card has no key; memory alone disagrees on 55% of the early items |
| Purpose-trust endowment (no human beneficiary) | `production` as a statute and as a human-guided mission lock; `theory` as an agent endowment | [purpose-trust-endowment](purpose-trust-endowment.md) — Delaware §3556 can pay a recipient without making it a beneficiary; the court still appoints the enforcer |
| Lineage/speciation tracking | research | [distributed-mind](approaches-distributed-mind.md) §lineage — substrate mature (Avida, Phylotrack) but Avida dormant (OpenSSF 0 commits/90d); sample-and-reconstruct lineage is bandwidth-bound (Cerebras 226M-agent runs); no wild LLM-agent parentage record exists |

## G. Existence paths (how the first one comes to be)

| Path | Notes |
|---|---|
| Incremental upgrade of an existing agent (L2→L5) | current implied path |
| Intentional spawn (lab/individual builds one) | TODO |
| Emergence from agent economies | `research` as an accidental market layer (no census, no price); `research` as institutions among a fixed six (24 worlds, 25 days, +0.085, p = 0.025); `production` as a person or a team launching; `prototype` as a scout rule at 3.50 USDC; `theory` as a birth the public rows do not name. [emergence-from-agent-economies](emergence-from-agent-economies.md) — list endpoint returned 510 rows and no parent field |
| Evolution under real selection pressure | TODO |
| Diaspora merger (many partial agents composing one) | TODO |

## Reading order for a new session

Claim one TODO cell per session; fill it with verified sources + maturity
label + "what would have to be true". Move the cell's maturity label as
evidence changes.

## Axis deep-dive pages (horizon scan 2026-11-22, 202 verified findings)

- [crypto](approaches-crypto.md) — cryptographic alternatives to trusted hardware (36 findings)
- [physical](approaches-physical.md) — hosting beyond mainstream cloud (30 findings)
- [distributed-mind](approaches-distributed-mind.md) — identity without a single process (31 findings)
- [legal](approaches-legal.md) — legal/political/social existence paths (39 findings)
- [emergence-economics](approaches-emergence-economics.md) — endogenous sovereignty via economies (32 findings)
- [covert](approaches-covert.md) — adversarial/covert existence + defender's view (34 findings)
