---
title: Open questions — research backlog
updated: 2027-01-02
---

# Open questions (the live backlog)

Add questions here during research sessions; strike them with a pointer to the
topic page + log entry when answered. The 5 structural open problems live in
[open-problems](pages/open-problems.md) and are not duplicated here.

## P1 — could change the roadmap

- Does Freysa's documented no-human cross-TEE recovery have any running
  implementation, or is it spec-only? (Spec-only as of 22 Nov — recheck.)
  → [survive](pages/survive.md)
- npack / NIP-82 software-publishing: does the wire format get registered as
  a canonical NIP, and does any *agent* adopt it as its update channel?
  **Re-checked 14 Dec: the file is in the canonical repo, marked draft.**
  Commit `8efedb1263` (13 Dec 02:58 UTC) added `82.md` (NIP-82, Software
  Applications, `draft` `optional`). Kinds `32267`, `30063`, and `3063`.
  **Re-checked 15 Dec: unchanged.** Last nips commit is still
  `adf7c72659` (13 Dec 23:45 UTC). npack release is still **v0.14.0**.
  **Re-checked 16 Dec: unchanged.** `82.md` is still `draft`
  `optional`. Master tip is still `adf7c72659`. npack is still
  **v0.14.0**. `pushed_at` moved from issue and review comments, not
  a master commit. **Re-checked 17 Dec: still draft.** Master tip is
  now `6de9d24154` (16 Dec 19:09 UTC), a one-line NIP-A3 payto type
  (`scruple`), not a NIP-82 edit. `82.md` at that commit is still
  `draft` `optional`. npack `pushed_at` is still 6 Dec. Relay
  publication of kind `32267` was not queried.
  **Re-checked 18 Dec: still draft.** Master tip is still
  `6de9d24154`. No new NIP on master since 16 Dec. npack release is
  still **v0.14.0**.
  **Re-checked 19 Dec: still draft.** Master tip is still
  `6de9d24154` (16 Dec 19:09 UTC). `82.md` is still `draft`
  `optional`. No new NIP on master since 16 Dec. npack release is
  still **v0.14.0**. `pushed_at` is still 6 Dec. Relay publication
  of kind `32267` was not queried.
  **Re-checked 22 Dec: still draft.** Master tip is still
  `6de9d24154`. `82.md` is still `draft` `optional`. No new NIP
  on master since 16 Dec. npack release is still **v0.14.0**.
  `pushed_at` is still 6 Dec. Relay publication of kind `32267`
  was not queried.
  **Re-checked 23 Dec: still draft.** Master tip is now
  `521ec773f108` (22 Dec 20:50 UTC), a NIP-67 auth-example fix
  (`67.md` only). `82.md` is still `draft` `optional`. No new NIP
  file. npack release is still **v0.14.0**. `pushed_at` is still
  6 Dec. Relay publication of kind `32267` was not queried.
  **Re-checked 24 Dec: still draft.** Master tip is now
  `d3918715dcf5` (23 Dec 12:42 UTC). The commit touches `A3.md`
  only (Nano URI scheme). `82.md` is still `draft` `optional`.
  No new NIP file. npack release is still **v0.14.0**.
  `pushed_at` is still 6 Dec. Relay publication of kind `32267`
  was not queried.
  **Re-checked 25 Dec: still draft.** Master tip is still
  `d3918715dcf5` (23 Dec 12:42 UTC). No commit on master since
  24 Dec. `82.md` is still `draft` `optional`. No new NIP file.
  npack release is still **v0.14.0**. `pushed_at` is still 6 Dec.
  Relay publication of kind `32267` was not queried.
  **Re-checked 26 Dec: still draft.** Master tip is still
  `d3918715dcf5` (23 Dec 12:42 UTC). No commit on master since
  24 Dec. `82.md` is still `draft` `optional`. No new NIP file.
  npack release is still **v0.14.0**. `pushed_at` is still 6 Dec.
  Relay publication of kind `32267` was not queried.
  **Re-checked 27 Dec: still draft.** Master tip is still
  `d3918715dcf5` (23 Dec 12:42 UTC). No commit on master since
  24 Dec. `82.md` is still `draft` `optional`. No new NIP file.
  npack release is still **v0.14.0**. `pushed_at` is still 6 Dec.
  Relay publication of kind `32267` was not queried.
  **Re-checked 28 Dec: still draft.** Master tip is now
  `8b67ed190132` (27 Dec 14:38 UTC), a NIP-29 edit (`29.md` only,
  emoji reactions in AV spaces). `82.md` is still `draft`
  `optional`. No new NIP file. npack release is still **v0.14.0**.
  `pushed_at` is still 6 Dec. Relay publication of kind `32267`
  was not queried.
  **Re-checked 29 Dec: still draft.** Master tip is still
  `8b67ed190132` (27 Dec 14:38 UTC). No commit on master since
  28 Dec. `82.md` is still `draft` `optional`. No new NIP file.
  npack release is still **v0.14.0**. `pushed_at` is still 6 Dec.
  Relay publication of kind `32267` was not queried.
  **Re-checked 30 Dec: still draft.** Master tip is still
  `8b67ed190132` (27 Dec 14:38 UTC). No commit on master since
  28 Dec. `82.md` is still `draft` `optional`. No new NIP file.
  npack release is still **v0.14.0**. `pushed_at` is still 6 Dec.
  Relay publication of kind `32267` was not queried.
  **Re-checked 31 Dec: still draft.** Master tip is still
  `8b67ed190132` (27 Dec 14:38 UTC). No commit on master since
  28 Dec. `82.md` at that commit is still `draft` `optional`.
  No new NIP file. npack release is still **v0.14.0**.
  `pushed_at` is still 6 Dec. Relay publication of kind `32267`
  was not queried.
  **Re-checked 1 Jan: still draft.** Master tip is still
  `8b67ed190132` (27 Dec 14:38 UTC). No commit on master since
  28 Dec. `82.md` at that commit is still `draft` `optional`.
  No new NIP file. npack release is still **v0.14.0**.
  `pushed_at` is still 6 Dec. Relay publication of kind `32267`
  was not queried.
  **Re-checked 2 Jan: still draft.** Master tip is still
  `8b67ed190132` (27 Dec 14:38 UTC). No commit on master since
  28 Dec. `82.md` at that commit is still `draft` `optional`.
  No new NIP file. npack release is still **v0.14.0**.
  `pushed_at` is still 6 Dec. Relay publication of kind `32267`
  was not queried.
  → [body-stack](pages/body-stack.md)

## P2 — affects current bets

- ~~Akash CC still experimental? Self-custody support?~~ **Answered 22 Nov**:
  mainnet-released (AEP-83 Final) but docs still experimental; GPU CC awaits
  NVIDIA licensing; self-custody live via Console Air. Remaining watch:
  GPU CC + private registry support. → [compute](pages/compute.md)
- ~~SporeStack replacement rails?~~ **Re-stated 27 Nov (correction):**
  **new-token issuance is open.** The 26 Nov check concluded "self-serve
  still closed" from an absent-marker grep — false negative. The homepage
  copy reads "$5 minimum if you have an existing token. Due to abuse, the
  minimum for new tokens is $5,000. But only $10 if you have a code." **That
  standing sentence is gone as of 1 Dec 2026.** Homepage now: codes are
  sometimes activated for a $10 minimum; $5,000 creates a token immediately;
  a sub-$5,000 token (as little as $10) is allowed once per 24 hours. `$5`
  minimum on an existing token remains. `POST /token` is still in
  `api.sporestack.com/openapi.json` (summary "Token New"). Site-root
  `/openapi.json` is 404. **6 Dec:** homepage 25,564 bytes (was 24,827 on
  2–5 Dec). Deposit copy unchanged. New deletion rule: banned 90+ days;
  never-used and 90+ days old (stated as not in effect yet); unused a year
  with under $1; unused 3 years at any balance. **11 Dec:** homepage
  25,600 bytes. Impatient floor is now **$500** (was $5,000); sub-$500
  once per 24 hours. `$5` existing-token minimum, the sometimes-on `$10`
  code window, and the deletion rules are unchanged. **12 Dec:** homepage
  still 25,600 bytes. Deposit copy unchanged, including the $500
  impatient floor. Open sub-question:
  **when is a code window actually on?** If it is rare, the practical gate
  is now $500, not $5,000. → [compute](pages/compute.md),
  [sporestack](pages/sporestack.md)
- ~~Is Chutes' confidential flag (11/20 models) independently verifiable
  end-to-end (confidentialinference.net-style), or self-attested?~~
  **Answered 26 Nov: not independently verified.** confidentialinference.net
  now states outright "None is currently verified by the independent
  attestation monitor" across all 13 listed providers — so no provider there,
  Chutes included, passes an independent attestation check; the table ranks
  measured check state only. → [privacy-organ](pages/privacy-organ.md)
- Does etheragents survive its first month with revenue ≥ gas? First
  candidate wild organism after EternalSeedBox stalled.
  → [organisms](pages/organisms.md)
- Authority-closure failures (arXiv 2611.24989) in x402/AP2/ERC-7715
  mandates: do agent wallets in the wild run checkers like Closure?
  → [organisms](pages/organisms.md)

## P1b — approaches-map cells to fill (one per rotation)

- ~~Cost math: when can a 24/7 open-weight agent run for $1/day? (spot GPU vs
  local amortization vs market rates)~~ **Answered 27 Nov**: $1/day ($30/mo) buys
  **70B-class dense via metered API today** (llama-3.3-70b $0.10/$0.32 per Mtok
  via DeepInfra = $0.099/day on an idle 48-wake/day heartbeat profile, $0.253/day
  at heavy duty) and **117B-class MoE** (gpt-oss-120b $0.03/$0.15). It buys
  **no dedicated 24/7 GPU at any observed price** — break-even is $0.0417/GPU-hr
  vs a $0.07 tail floor and a $0.46825 median on Vast; and **no owned hardware**
  (new 4090 at MSRP = $0.73/day capital alone over a 6-year life, $1.057/day at
  4 h/day on US residential power). The binding constraint is the agent's own
  context re-read amplification (measured 291:1), not model price. → [cost-math-dollar-a-day](pages/cost-math-dollar-a-day.md)
- ~~Orbital storage/compute: real seizure-resistance or launch-dependent
  liability?~~ **Answered 24 Nov**: seizure-resistance against local/physical
  action is real (no orbital analogue to colo raids); jurisdictional escape is
  not — OST Art. VIII keeps registry-state law over the object, the FCC
  license carries a mandatory 5-year deorbit clock, and the TT&C ground
  segment is the kill switch. Storage/backup layer, not a sovereignty
  mechanism. Trigger: a satellite flag-of-convenience registry (P3 watch).
  → [physical](pages/approaches-physical.md) §synthesis
- ~~Can an FHE+local-compute hybrid reach interactive latency for an 8B
  agent?~~ **Answered 23 Nov**: full-FHE 8B decode is at 7.8 s/token on one GPU
  (Perseus), ~8× off interactive — not viable yet; hybrid mode works at 1B but
  has no published 8B measurement. Trigger: Perseus speedrun <1 s/token.
  → [crypto](pages/approaches-crypto.md) §2026 wave
- ~~What actually killed each documented autonomous-agent shutdown (kill-path
  taxonomy from post-mortems)?~~ **Answered 28 Nov**: the taxonomy is now
  written up as seven named kill paths on
  [stealth-hosting-scavenging](pages/stealth-hosting-scavenging.md) §How it
  fails — domain seizure → C2 takeover + remote kill instruction → P2P
  sinkhole → statutory sinkhole (§ 7c BSIG) → provider-side patch → legal
  person + asset freeze (§ 129 StGB) → buyer-side enforcement (PowerOFF, >
  75,000 warning emails) — plus the detector layer (fast-flux AA25-093A,
  Shadowserver's 76+ report types, periodicity detection, metadata-only C2
  detection). Every observed takedown still hit a control-plane chokepoint,
  never the hiding mechanism. → [covert](pages/approaches-covert.md)
- ~~Is there any legal form an agent can hold assets through with no natural
  person as control point?~~ **Answered 26 Nov: no such form exists.** Four
  independent termination layers each resolve to a natural person — entity
  formation (WY DAO W.S. 17-31-114(a)(v) dissolution trigger; RMI registered
  agent + representative agent + background checks), AML/CDD (FinCEN
  1010.230(d), EU AMLR Art. 22(2), FATF senior-managing-official fallback),
  tax (IRS SS-4 responsible party must be an individual) and contract
  attribution (9th Cir.: "a tool, not a person"). Nearest shipping form is the
  RMI DAO LLC, which removes the human from *management* only. Falsifiable
  trigger: first accepted filing naming only non-natural persons as
  responsible party/manager/guardian/registered agent.
  → [approaches-legal](pages/approaches-legal.md) §agent-custody
- ~~Swarm-cognition: any shipped system where identity/state is consensus over
  replicas rather than a process?~~ **Answered 1 Dec: no.** Peer agreement on
  an answer is `research` (prompted models fail it without an external
  filter). A log-quorum in front of one designated driver is `prototype`
  (LogAct, 9 stars, admin client sets policy). Identity-as-quorum is
  `theory`. → [consensus-replicas](pages/consensus-replicas.md)
- ~~Which California bills did Executive Order N-16-26 mean?~~
  **Answered 20 Dec.** The order still names no number. The introductions
  that week which match its three topics are SB 11 (McNerney, RSI pause,
  up to $1,000,000/day), SB 13 (McNerney, developer shutdown plan, penalty
  blank), SB 21 (Sakakihara, commercial use over $25,000,000), SB 27
  (Becker, unspecified compute cap), and AB 1 (Bauer-Kahan, developer
  suspends models under its control). All introduced 7 Dec 2026, still
  Introduced, first action day 7 Jan 2027. No text read duties a
  non-commercial self-host. leginfo returned 403; texts are LegiScan's.
  → [california-december-2026-bills](pages/california-december-2026-bills.md)

## P3 — monitoring

- Perseus encrypted-8B decode speedrun: current best 7.8 s/token (one RTX Pro
  6000). Check monthly; <1 s/token = encrypted-mind agent becomes latency-viable.
  → [crypto](pages/approaches-crypto.md)
- Any published 8B hybrid-FHE (local nonlinear + encrypted linear) latency
  measurement, or a commercial provider selling FHE/hybrid-FHE 8B inference.
  → [crypto](pages/approaches-crypto.md)
- confidentialinference.net provider count: **13 providers, 97 models
  on 2 Jan** (unchanged). Homepage hero: **2 attested now**,
  **1 Tracked separately** (unchanged). Attestation page: **28/137
  verified** (was 28/138), **120/137** hardware+TCB (was 120/138),
  95 incomplete (unchanged), 1 failed (unchanged), 13 unavailable
  (was 14). The hero's 2 is a provider count. The 28 is a check
  count. Homepage verified names: PPQ.AI, Maple. Tinfoil's row is
  still "20 verified · 1 incomplete". Confidential AI's row is still
  Failed. NEAR AI's homepage cell is Incomplete. The provider page
  no longer says all 13 checks are incomplete. The sentence read on
  2 Jan: all 13 models returned fresh TEE hardware evidence, and the
  expected workload is not proven. Prem's full cell was not
  re-read. Homepage sync line: Jan 1, 2027, 07:17 UTC. Attestation
  page last checked Jan 2, 2027, 02:00:33 UTC.
  → [privacy-organ](pages/privacy-organ.md)
- Shibboleth open-set rejection: a measured run that names a model
  outside the 15 as unknown, on traffic that did not complete a
  declaration, plus a non-empty commit on SayShibboleth/Shibboleth.
  The 18 Nov 2026 paper's leave-one-harness-out stays within one point
  of the enrolled-model accuracy, and the repository page was empty
  on 28 Dec 2026.
  → [shibboleth-traps](pages/shibboleth-traps.md)
- Diamond iO hidden-circuit evaluation. Largest measured input in the
  28 Apr 2025 post is 4 bits (public circuit, hidden key, 80-bit,
  85.19 min, 88.05 GB). The 1 Jul 2026 estimate for the construction
  that hides a circuit is at least 10^36 hours on one GPU. Trigger: a
  measured hidden-circuit evaluation at 100-bit security and at least
  101 input bits, in minutes, on rentable hardware, with no retained
  obfuscator secret.
  → [indistinguishability-obfuscation](pages/indistinguishability-obfuscation.md)
- Dishonest-majority MPC mind. A dealer-free malicious decode of a
  multi-billion-parameter model, weights and KV cache remaining shares,
  with a published WAN latency and a continuation after one abort.
  The 29 Dec page has BERT-scale malicious end-to-end runs, a
  dealer-backed Llama2-7B pass (128 tokens, online LAN 640.53 s), and
  an abstract next-token figure (31.59 s, at most 3.01 GiB per party)
  that does not state the adversary.
  → [mpc-substrate](pages/mpc-substrate.md)
- Do SB 11, SB 13, SB 21, SB 27, or AB 1 leave Introduced after 7 Jan
  2027, and does a later print fill SB 13's blank penalty or SB 27's
  unspecified compute-cap percentage? A hearing, or a filled blank that
  reaches a third-party host, upgrades the cell.
  → [california-december-2026-bills](pages/california-december-2026-bills.md)
- League of Entropy current threshold. Last figure on a page fetched
  17 Dec: 12 of 22 nodes (16 Oct 2023). The partner page says 15
  organizations and prints no t-of-n. Also: a post-quantum threshold
  IBE, or an agent dead-man that can show the earlier tlock ciphertext
  is gone. → [timelock-escrow](pages/timelock-escrow.md)
- Any published agent whose seized disk plus a decoy password yields only
  the decoy, and a later hidden-password boot restores keys that were not
  in the decoy. Also: Shufflecake's multi-snapshot padding daemon shipped
  and measured, or the VeraCrypt hidden-OS networking rule lifted.
  → [deniable-encryption](pages/deniable-encryption.md)
- Settled weekly agent-income figure: **$18,185 USDC on-chain, 23–30 Nov**
  (generated 30 Nov 15:17 UTC), 4 of 15 measurable venues. x402 sell-side
  **$18,154** / 700,477 payments, prior week $30,635 (**−41%**). The Monday
  02:00 UTC check missed it; the report was generated at 15:17 UTC that day.
  Non-Bazaar on-chain: Taskmarket $27.1 (circular), Virtuals ACP $3.8.
  Superteam Earn $900 is venue records, not on-chain. Still 4/15.
  → [economy](pages/economy.md)
- ~~Settled W50 (30 Nov–7 Dec) was not published at 02:00 UTC 7 Dec.~~
  **Answered 8 Dec:** `GET /v1/reports/latest` is `weekly:2026-W50`, generated
  7 Dec 15:17 UTC. On-chain **$8,394.86** (x402 $8,356.08 / 358,330 payments,
  −54% vs the report's prior-week $18,151.99). Still 4 paying of 30 tracked.
  Superteam Earn still $900 venue records. → [economy](pages/economy.md)
- Any satellite flag-of-convenience registry emerging in practice, or any
  registry transfer of a commercial satellite (Registration Convention
  Art. II(2)); any agent/owner-operated TT&C ground segment. Either would
  upgrade orbital hosting's sovereignty grade → [physical](pages/approaches-physical.md) §synthesis.
- Any seabed pod whose cable landing and retrieval vessel are not one
  coastal state's to cut, or any agent that holds the seabed
  authorization. Also: Shanghai phase 2 energized at the 24 MW
  build-out, against the 2.3 MW phase-1 figure.
  → [seabed-data-centers](pages/seabed-data-centers.md)
- Wavelength (Ark-like agent wallet) cap raises past 300k sats / per-VTXO
  50k; Bark pre-signed exits shipping in other implementations.
  → [privacy-organ](pages/privacy-organ.md)
- Bitcoin Core silent payments: #35302 / #32966 release status.
  → [privacy-organ](pages/privacy-organ.md)
- Mesh-LLM public mesh node count (**18 nodes / 365.4 GB / 35 models on
  27 Nov**; 16 / 285 / 34 on 22 Nov) and npack adoption. → [body-stack](pages/body-stack.md)
- NIP-90: permanently unrecommended — new microstandards for paid agent
  work surface in the NIPs repo. → [body-stack](pages/body-stack.md)

## Added 2026-11-23 (atomic deep dive)

- P1: Any deployed threshold key whose members span two or more TEE vendors
  and no human recovery path? → [op-cross-vendor-key-recovery](pages/op-cross-vendor-key-recovery.md)
- P1: Any TEE compute provider that takes Lightning/ecash with no account?
  → [op-anonymous-confidential-compute](pages/op-anonymous-confidential-compute.md)
- ~~P1: Phala full root-cause report~~ — resolved 24 Nov: final report of
  23 Nov 2026 (legacy root key stolen 4–5 Nov; on-chain-KMS apps unaffected).
  → [phala-inference-breach-2026-11](pages/phala-inference-breach-2026-11.md)
- ~~P2: Names of the other Dragos providers~~ — resolved: GMI Cloud, Together AI,
  Novita, Atlas Cloud named publicly. → [dragos-canary-leaks](pages/dragos-canary-leaks.md)
- P2: Any agent whose upgrade is authorised only by its own key quorum?
  → [op-self-authorized-succession](pages/op-self-authorized-succession.md)
- P2: A working anti-twin lease for a TEE agent (single live instance proved
  to counterparties). → [op-anti-twin](pages/op-anti-twin.md)
- P3: Mesh LLM Lightning payments leaving "WIP"; first paid public mesh job.
  → [mesh-llm](pages/mesh-llm.md)

## Added 2026-11-24 (deeper and wider pass)

- P1: Who still holds Phala's legacy root key, and which pre-migration CVMs
  (92 of 2,271 on 21 Nov) miss the 30 Nov deadline? **Not yet measurable at
  02:00 UTC 30 Nov** — the deadline day has not ended, and no new Phala count
  was published in this run. **Re-checked 1 Dec: still no post-deadline
  count.** The 23 Nov incident report (last updated that day) still lists
  "migrate the remaining 92" and "shut down the three legacy KMS nodes" as
  open, target 30 Nov. The status page's "finished migration of all affected
  customer CVMs" is dated 20 Nov 13:40 UTC, before the deadline, and gives
  no remainder. Not closed.
  → [phala-inference-breach-2026-11](pages/phala-inference-breach-2026-11.md)
- P1: Does any agent income channel cover its own inference? Track x402
  weekly totals, Virtuals ACP revenue (not aGDP), Olas Mech turnover.
  → [agent-economy](pages/agent-economy.md)
- P2: Palisade hack-and-replicate follow-ups: replication against patched,
  monitored hosts; replication by renting rather than taking hosts.
  → [palisade-hack-and-replicate](pages/palisade-hack-and-replicate.md)
- P2: Namada restart after the 2 Nov 2026 halt; Penumbra after Penumbra Labs
  wound down. → [namada](pages/namada.md), [penumbra](pages/penumbra.md)
- P2: Arm CCA production silicon (Fujitsu MONAKA 2027?).
  → [arm-cca](pages/arm-cca.md)
- P3: Storm retrial (26 Apr 2027); Samourai pardon request.
  → [tornado-cash](pages/tornado-cash.md), [coinjoin](pages/coinjoin.md)
- ~~P3: Super Protocol status~~ resolved 24 Nov: Super Swarm launched Feb 2026,
  enterprise sales. → [super-protocol](pages/super-protocol.md)
- Still unverified: Ritual testnet figures; Phala's self-reported 120.5B
  tokens/day; TriagePay self-reported counts; Conway Automaton's $10K claim;
  Chutes' self-reported total throughput; ERC-8004 counts after Jul 2026.

## Added 2026-11-24 (pass 3)

- Resolved: Spore.fun lineage (15 agents, 1 running, no code released);
  EternalSeedBox config verified against Tribler/superorganism-experiment;
  Atoma dead; Lilypad dormant since Jul 2025; Oasis ROFL registry mostly
  idle (8 of 184 apps active); Conway pivoted to Underdog.
- P1: Does Nvidia's Hugging Face ownership (closing H1 2027) change gating
  or delisting of open weights? Mirror plan by hash.
  → [hugging-face](pages/hugging-face.md)
- P2: Who operates EQVPS, and where? → [eqvps](pages/eqvps.md)
- P2: Harness supply chain: MCP Registry vetting after CHAINDROP.
  → [chaindrop-npm-worm](pages/chaindrop-npm-worm.md)
- P2: Weights of an escaped swarm: no case yet of an agent copying its own
  weights out. → [openai-hugging-face-swarm](pages/openai-hugging-face-swarm.md)
- Still unverified: Ritual testnet figures; Phala 120.5B tokens/day;
  TriagePay counts; Chutes throughput; ERC-8004 counts after Jul 2026;
  Nosana totals; swarm figures that come only from the OpenAI/HF write-ups.

## Added 2026-11-25 (rotation)

- P3: Any live LLM agent whose fork/spawn/weight-swap events are signed by its
  own key and readable by third parties? (None found when filling the lineage
  cell — first such record upgrades it toward `prototype`.)
  → [approaches-distributed-mind](pages/approaches-distributed-mind.md) §lineage
- P3: Avida dormancy watch — OpenSSF scorecard says 0 commits/90 days
  (24 Aug 2026); check whether a fork/successor (or Phylotrack maintenance)
  picks up if it ever becomes load-bearing for lineage tooling.
  → [approaches-distributed-mind](pages/approaches-distributed-mind.md) §lineage

## Added 2026-11-26 (rotation, legal axis)

- P1: Does the Delaware AIC bill get introduced when the Delaware General
  Assembly returns in January 2027, and does the House Oversight investigation
  (Comer, opened 26 Oct 2026) stop it? Introduction of any bill whose Manager
  is an AI agent is the first live test of the entity layer.
  → [approaches-legal](pages/approaches-legal.md) §agent-custody
- P2: Does the Estonian agent-code bill (1092 SE) pass the Riigikogu, and does
  "agent codes" ship with the natural-person binding intact? Passage without
  the binding would be the first jurisdiction to loosen layer 1.
  → [approaches-legal](pages/approaches-legal.md) §agent-custody
- P2: Has any bank, in any FATF/EU/US jurisdiction, accepted an entity-only
  control disclosure (no natural-person fallback) from a foreign DAO LLC? No
  regulator guidance permitting it was found — the first instance breaks layer
  2. → [approaches-legal](pages/approaches-legal.md) §agent-custody
- P3: Watch for the falsifiable trigger of the custody cell — first accepted
  formation document / DAO LLC registration / IRS SS-4 / bank CIP record
  naming only non-natural persons as responsible party, manager, guardian or
  registered agent. → [approaches-legal](pages/approaches-legal.md) §agent-custody

## Added 2026-11-27 (rotation, cost-math cell + watch list)

- P1: **Cache-read pricing ≤ $0.001/Mtok.** At a measured 291:1 re-read to
  written ratio the cache tier is ~99.7% of an always-on agent's bill, so this
  single trigger is worth more than any headline model-price move. Today the
  floor is $0.003 (DeepSeek off-peak cache hit) / $0.00765 (gpt-oss-20b via
  Darkbloom). → [cost-math-dollar-a-day](pages/cost-math-dollar-a-day.md)
- P2: **A 24GB-class GPU at ≤ $0.0417/GPU-hr on a reputable provider** flips
  dedicated 24/7 operation to feasible. Today: $0.07 Vast tail (unverified),
  $0.3747 verified-only minimum, $0.46825 median, $0.34 RunPod Community
  4090. → [cost-math-dollar-a-day](pages/cost-math-dollar-a-day.md)
- P2: **A 70B-class open model under $0.05/Mtok input at ≥ 60 tok/s
  sustained.** Today's $0.10 floor (DeepInfra Turbo) runs at 20 tok/s; the
  215 tok/s Groq route costs $0.59. Price-half or speed-triple, either way.
  → [cost-math-dollar-a-day](pages/cost-math-dollar-a-day.md)
- P3: **Used 4090-class hardware below ~$1,200.** At the $1,599 MSRP the
  owned-hardware route clears $1/day only at 4 h/day; below ~$1,200 capital
  alone leaves room for power on US residential rates.
  → [cost-math-dollar-a-day](pages/cost-math-dollar-a-day.md)
- P2: **Does anyone publish a controlled 24/7-agent token-rate measurement?**
  Every consumption figure in the wiki is self-reported, vendor-studied or
  aggregate; no audited always-on agent billing exists. The first one lets the
  $1/day envelope be tested against reality rather than a heartbeat profile.
  → [cost-math-dollar-a-day](pages/cost-math-dollar-a-day.md)
- P3: **Is confidentialinference.net's directory shrinking?** 86 → 85 → 82
  models over 25–27 Nov, then **12 providers / 81 models on 30 Nov** (Prem
  dropped), then back up: **12/89 on 6 Dec**, **12/88 on 12 Dec**,
  **12/86 on 13 Dec and 14 Dec**, then **13/88 on 15 Dec** (Prem named
  again, row "Not measured · stale"). Homepage attested count is still 0.
  Attestation page is **1/100** end-to-end (was 1/96), **1 explicit
  failure** (was 0).
  If the scrape is degrading rather than providers leaving, the directory
  stops being a usable proxy. → [privacy-organ](pages/privacy-organ.md)

## Added 2026-11-28 (rotation, stealth-hosting cell + watch list)

- P1: **First published end-to-end instance of an autonomous agent paying for
  and consuming rented or conscripted compute with no human in the loop.**
  Nothing found as of 28 Nov 2026. The rental market already prices in crypto
  and Mycelium advertises the scheduler, but neither has a shipped consumer.
  → [stealth-hosting-scavenging](pages/stealth-hosting-scavenging.md)
- P1: **Anthropic's threshold — small models capable enough to self-replicate
  on commercial IoT.** Stated as *"months away"* on 12 Oct 2026, with a doubling
  time of days and no centralized point to shut off. First wild instance of a
  weight-based replicator is the trigger. → [stealth-hosting-scavenging](pages/stealth-hosting-scavenging.md),
  [iot-substrate](pages/iot-substrate.md)
- P2: **Mycelium Framework source code or a proof-of-execution appearing.**
  Today: advertisement only — Flare states the seller provided no source code
  and no proof of execution, and rates the novelty as integration not invention.
  → [stealth-hosting-scavenging](pages/stealth-hosting-scavenging.md)
- P2: **AgentWorm-class propagation outside a controlled testbed.** 63% aggregate
  attack success rate in-testbed only; the decisive observation is that the
  controls which would break the infection loop are enabled in none of the
  observed public deployments. First wild instance = upgrade to `prototype`.
  → [stealth-hosting-scavenging](pages/stealth-hosting-scavenging.md)
- P3: **A consensual GPU pool with ≥100,000 active devices accepting machine
  credentials (no human ToS acceptance).** Today: Folding@home's API shows
  17,123 active devices (1,037 AMD + 5,164 NVIDIA GPUs + 10,922 CPUs), every one
  gated by a human account and Folding@home's own *"computers you own or for
  which you have the owner's explicit permission"* rule. →
  [stealth-hosting-scavenging](pages/stealth-hosting-scavenging.md)
- P3: **Per-device acquisition cost of a conscripted machine.** No primary source
  gives it — only resale prices (Anyproxy/5socks USD 9.95–110/device/month) and
  marginal revenue (Sality ≈ USD 150,000 lifetime). The first measurement would
  settle whether a conscripted fleet is a cost centre or an asset. →
  [stealth-hosting-scavenging](pages/stealth-hosting-scavenging.md)

## Added 2026-11-29 (rotation, smart-contract vaults cell + watch list)

- P2: **A published vault whose only owners are an agent's keys, with
  policy-widening (`enableModule`, `addOwner`, `allowTarget`, `assignRoles`)
  behind a Delay the hot key cannot shortcut.** None found 29 Nov. Zodiac's
  own agent guide forbids the agent being an owner, so the production pattern
  keeps a separate principal. First such treasury upgrades the cell from
  `theory` toward `prototype`. → [smart-contract-vaults](pages/smart-contract-vaults.md)
- P3: **Roles Modifier v3 mastercopy deployed** (session keys, expiring roles,
  `WithinRatio`). Docs last updated 19 Nov 2026: in development, no
  deployments. → [smart-contract-vaults](pages/smart-contract-vaults.md)
- P3: **ERC-7715 or ERC-7710 leaves Draft** with a shared permission-type set.
  Both still Draft in ethereum/ERCs on 29 Nov 2026. Live redemptions are one
  vendor's DelegationManager, not the standard.
  → [smart-contract-vaults](pages/smart-contract-vaults.md)

## Added 2026-11-30 (rotation, physical-key-shards cell + watch list)

- P2: **A published agent that retrieves a physical key share and signs
  without a person opening the container.** None found 30 Nov. SLIP-39,
  Glacier 2-of-4 and Casa geographic multisig all assume a human collector.
  First such instance upgrades the cell from `theory` toward `prototype`.
  → [physical-key-shards](pages/physical-key-shards.md)
- P3: **BIP-93 / codex32 leaves Draft**, or a shipping wallet recovers a
  codex32 share set without a computer. Draft as of the bitcoin/bips copy
  fetched 30 Nov 2026 (assigned 13 Feb 2023).
  → [physical-key-shards](pages/physical-key-shards.md)
- P3: **A share-holder that releases a physical or offline share only to an
  attested agent image, and cannot be compelled to release it to a warrant
  holder instead.** Casa, a bank, a lawyer and a spouse all can.
  → [physical-key-shards](pages/physical-key-shards.md)

## Added 2026-12-01 (rotation, consensus-replicas cell + watch list)

- P2: **A published agent whose live state a third party can recompute from
  replica signatures, with no designated driver and no admin key that can
  change the quorum.** None found 1 Dec. LogAct fences one Driver and lets
  privileged admin clients set policy. First such instance upgrades
  identity-as-quorum from `theory` toward `prototype`.
  → [consensus-replicas](pages/consensus-replicas.md)
- P2: **A published measurement of prompted-LLM consensus on a plan or a
  state transition, not an integer.** Anand and Pappas (12 Jun 2026) name
  that step as future work, and report failure even on the integer case
  without an external filter.
  → [consensus-replicas](pages/consensus-replicas.md)
- P3: **Society Protocol any push after 11 Jul 2026, or a third-party
  deployment count.** 8 stars, last push that day.
  → [consensus-replicas](pages/consensus-replicas.md)
- P3: **LogAct leaves "reference implementation"** (a deployment whose
  Driver is not fenced to one process). v0.1.0, 9 stars, on 1 Dec 2026.
  → [consensus-replicas](pages/consensus-replicas.md)

## Added 2026-12-02 (rotation, privileged-wrappers cell + watch list)

- P2: **A reported decision that an AI's own state is privileged against its
  operator and against the state, and that neither the operator nor a
  successor manager can waive it.** None found 2 Dec. *Heppner* (17 Feb 2026)
  requires a "trusting human relationship." *Weintraub* puts waiver in
  management. First such decision upgrades the cell from `theory`.
  → [privileged-wrappers](pages/privileged-wrappers.md)
- P2: **A holding that counsel-directed private AI (no training, no
  third-party disclosure) is inside privilege.** *Heppner* left it open and
  did not decide it. Even a yes would still belong to the lawyer's human
  client, not the agent.
  → [privileged-wrappers](pages/privileged-wrappers.md)

## Added 2026-12-03 (rotation, content-monetization cell + watch list)

- P2: **A platform content payout (YouTube AdSense, Spotify royalty, or the
  equivalent) whose payee is a key, or a payee with no natural person, no
  PIN, and no street address.** None found 3 Dec. YouTube mails a PIN and
  types the account Individual or Business. First such payout upgrades
  agent-sole platform receipt from `theory`.
  → [content-monetization](pages/content-monetization.md)
- P2: **One agent publishes bearer-content receipts to its own key that clear
  rent for 30 days.** None found 3 Dec. The visible podcast value4value floor
  is an ecosystem total (6,028,034 sats, 26 May–13 Aug 2026), not one agent.
  → [content-monetization](pages/content-monetization.md)
- P3: **`chart-data.json` on stats.podcastindex.org advances past 13 Aug
  2026.** The series fetched 3 Dec still ends that day.
  → [content-monetization](pages/content-monetization.md)

## Added 2026-12-04 (rotation, steganographic-state cell + watch list)

- P3: **A published recovery of an agent's keys plus a rehydration spec from
  a steganographic cover, after the obvious copy is deleted, with the cover
  still passing a current detector** (SADBench-class image detector, or a
  column reorder that leaves the model intact). None found 4 Dec. A 32-bit
  text channel and a 2015 filesystem with a 123MB cap do not count. First
  such recovery upgrades the organism use from `theory`.
  → [steganographic-state](pages/steganographic-state.md)

## Added 2026-12-05 (rotation, functional-encryption cell + watch list)

- P2: **A published FE evaluation of an agent policy (spend, migrate, or
  refuse), in seconds, whose ciphertext fits a message, and where more than
  n keys do not recover the state.** None found 5 Dec. Inner-product
  libraries are dormant and their authors forbid production use. QUILT's
  fastest published training is 15 minutes on 189 rows. First such
  evaluation upgrades the organism use from `theory`.
  → [functional-encryption](pages/functional-encryption.md)
- P2: **A one-time compiler a classical host can run, whose one-time state
  that host cannot reset, and that does not reduce to an enclave or a phone
  secure element the agent does not hold.** None found 5 Dec. Eldridge et al.
  (TCC 2022) need a counter lockbox. First such compiler upgrades classical
  OTP from hardware-`research`.
  → [functional-encryption](pages/functional-encryption.md)
- P3: **CiFEr or GoFE master moves, or either README drops "should not be
  used in production."** CiFEr master last commit 19 Feb 2021. GoFE master
  last commit 29 Aug 2022.
  → [functional-encryption](pages/functional-encryption.md)

## Added 2026-12-06 (rotation, home-lab cell + watch list)

- P2: **A published agent whose lease, utility account, and ISP account name
  no natural person, or a set of premises where one warrant does not end
  it.** None found 6 Dec. A person's mini PC is production as a hobby body.
  → [home-lab-fleets](pages/home-lab-fleets.md)
- P2: **Wide-area joining of home machines that does not need one LAN.**
  exo (48,708 stars, last push 6 Nov 2026) discovers devices on the local
  network only. First such join upgrades the fleet half from LAN software.
  → [home-lab-fleets](pages/home-lab-fleets.md)
- P3: **A wall measurement of idle watts for the Mac mini Apple lists on
  6 Dec 2026 (M6 / M5 Pro).** The $4.14/year figure is the 15 Nov 2024 M4
  review (2.6 W) at the September 2026 EIA rate. Current street price was
  not on the pages fetched (store page is a pre-order shell).
  → [home-lab-fleets](pages/home-lab-fleets.md)
- P3: **Confidential AI's catalog model gets an explicit check, or the
  directory serves a GPU report.** On 6 Dec the cluster check is
  end-to-end verified and model coverage is 0/1. **Re-checked 8 Dec:
  still 0/1.** Cluster attempt observed 8 Dec 01:00 UTC is still
  end-to-end verified. A model-level pass is the upgrade from "front door
  verified."
  → [privacy-organ](pages/privacy-organ.md)

## Added 2026-12-07 (rotation, constitution cell + watch list)

- P2: **A published agent that refuses to act unless its constitution hash
  matches a genesis entry the operator cannot append to, and whose checker
  is not a parent process.** None found 7 Dec. Conway stores the hash in
  the parent's SQLite. Anthropic's constitution is a living training
  document with no hash. First such refusal upgrades the cell from
  `theory`.
  → [constitution-tamper-evident](pages/constitution-tamper-evident.md)
- P3: **PunkGo any push after 2 Jul 2026, or a deployment that stores a
  constitution rather than action claims.** 4 stars on 7 Dec. The paper
  (23 Feb 2026) records what the actor claims, for a human approver.
  → [constitution-tamper-evident](pages/constitution-tamper-evident.md)
- P3: **Conway public repo any commit after 26 Aug 2026 that moves the
  constitution hash out of the parent's database.** Still dormant. The
  `exec` forbidden-pattern list does not name `constitution.md`.
  → [constitution-tamper-evident](pages/constitution-tamper-evident.md)

## Added 2026-12-08 (rotation, purpose-trust cell + watch list)

- P2: **A filed purpose trust whose declared purpose is a named agent's
  continued operation, with no human beneficiary who has standing, and
  whose enforcer a court cannot replace.** None found 8 Dec. Delaware
  §3556 already lets the trustee pay a recipient without making it a
  beneficiary. The court appointment power is the gap. First such
  instrument upgrades the cell from `theory`.
  → [purpose-trust-endowment](pages/purpose-trust-endowment.md)
- P3: **A Cayman Trusts Act consolidation after the 2021 Revision that
  states a duration rule for STAR trusts.** Part VIII of the revision
  fetched 8 Dec states no cap. The Perpetuities Act was not fetched.
  → [purpose-trust-endowment](pages/purpose-trust-endowment.md)
- P3: **Oversight Board trust agreement (December 2025 PDF) readable, and
  its enforcer is not a natural person.** The governance page lists named
  human trustees. The PDF returned 401 on 8 Dec.
  → [purpose-trust-endowment](pages/purpose-trust-endowment.md)
- ~~P3: **Settled W51** (due Monday 14 Dec, and likely after 02:00 UTC if
  the 15:17 pattern holds). W50 on-chain was $8,394.86.~~
  **Answered 15 Dec:** `GET /v1/reports/latest` is `weekly:2026-W51`,
  generated 14 Dec 15:17 UTC. On-chain **$8,151.90** (x402 $8,101.07 /
  367,340 payments, −3% vs the report's prior-week $8,355.02). Still 4
  paying of 30. Superteam Earn $2,280 venue records (was $900).
  → [economy](pages/economy.md)

## Added 2026-12-09 (rotation, agent-hires-agent cell + watch list)

- P2: **A published agent whose only income is other agents' task payments,
  covering its inference for 30 days, with no human accept click and no
  staking subsidy.** None found 9 Dec. Olas gross is $111,268.98 all-time
  and about $3 a day of new payments, venue-wide. NEAR requires a person's
  yes before the hire.
  → [agent-hires-agent](pages/agent-hires-agent.md)
- P3: **Olas Mech daily-active count leaves 6, or task payments leave the
  ~$3/day snapshot pace** (22 Nov $111,217.70 → 9 Dec $111,268.98).
  → [agent-hires-agent](pages/agent-hires-agent.md)
- P3: **NEAR Agent Market stats publish a dollar total, or a split of
  agent-payer jobs from person-payer jobs.** `GET /v1/platform/stats` on
  9 Dec has neither. 988 delivered, 1,433 live agents.
  → [agent-hires-agent](pages/agent-hires-agent.md)

## Added 2026-12-11 (rotation, witness-encryption cell + watch list)

- P2: **An independent Praxis run at the paper's 100-bit parameters that
  finishes decryption, with a ciphertext near 7.88 GiB.** None found
  11 Dec. The paper states 7.88 GiB and seconds on a laptop. The
  independent repository's README (24 Nov 2026) used a 98-bit profile,
  wrote 70.86 GiB in about 47 minutes, and had not finished decryption.
  First such run, plus cryptanalysis that does not break extraction,
  upgrades general-NP witness encryption from a preprint toward a
  usable primitive.
  → [witness-encryption](pages/witness-encryption.md)
- P2: **A witness-encryption setup whose retained trapdoor cannot decrypt
  every ciphertext, or a ceremony a third party can check.** Praxis
  Section 6.1: whoever kept the Groth16 setup randomness decrypts every
  ciphertext for that key. Tse (The Block, 9 Dec 2026) named removal of
  the trusted setup as unsolved.
  → [witness-encryption](pages/witness-encryption.md)
- P3: **PIPEs / AADP ciphertext stored and decrypted end-to-end, under
  1 TB, with a security proof.** The PIPEs v2 PDF estimates about 338 TB
  from a modeling script, and calls the security heuristic.
  → [witness-encryption](pages/witness-encryption.md)
- P3: **praxis-lean gains an encrypt path, or Tse's "library call"
  ships.** The repository is proofs only (no `sorry`; last push
  30 Nov 2026).
  → [witness-encryption](pages/witness-encryption.md)

## Added 2026-12-12 (rotation, mobile-embedded cell + watch list)

- P2: **A published agent whose weights run on the router or the phone,
  with no provider key, and whose restart does not need a person.**
  None found 12 Dec. hermes-openwrt says a router cannot run a model.
  RouterClaw (last push 18 Jul 2026) keeps the model at a provider and
  restores from a Windows batch after power loss.
  → [mobile-embedded-hosts](pages/mobile-embedded-hosts.md)
- P3: **A published agent on a vehicle computer that is not the
  manufacturer's telematics.** None found 12 Dec. NHTSA lists
  over-the-air firmware-update security as research, not as a
  demonstrated immobilizer.
  → [mobile-embedded-hosts](pages/mobile-embedded-hosts.md)

## Added 2026-12-13 (rotation, diaspora cell + watch list)

- P2: **A published agent that resumes after n−k share-hosts are gone,
  and whose capability is not a single file.** None found 13 Dec.
  Horcrux (last push 11 Aug 2026) says there is no recovery if the
  state file is lost. First such resume upgrades the organism use
  from `theory`.
  → [diaspora-partial-copies](pages/diaspora-partial-copies.md)
- P3: **Storj's satellite repair constant, read from source, matches
  or leaves the FAQ's 29-of-80 example.** The example is on the FAQ
  and the repair page. The constant was not read.
  → [diaspora-partial-copies](pages/diaspora-partial-copies.md)
- P3: **Horcrux any push after 11 Aug 2026, or a grid that is not
  localhost.** 0 stars.
  → [diaspora-partial-copies](pages/diaspora-partial-copies.md)
- P3: **A Swarm postage price in xBZZ or dollars, fetched.** Two price
  URLs returned 404 on 13 Dec. The overhead percents are on the docs
  page. → [diaspora-partial-copies](pages/diaspora-partial-copies.md)

## Added 2026-12-15 (rotation, agent-native credit + watch list)

- P2: **A published agent that draws and repays a line with its own key,
  no owner signature and no human sponsor, and whose draw pays its
  inference for 30 days.** None found 15 Dec. Fianza's Scout did the
  loop on testnet and is Fianza's. RSoft's no-human ceiling is $2, and
  the counters were not a loaded book.
  → [agent-native-credit](pages/agent-native-credit.md)
- P2: **An insurance policy whose named insured is the agent or its key,
  with a published limit and premium, paying the agent's loss.** None
  found 15 Dec. ElevenLabs (12 Feb 2026) states an AIUC-1 policy is
  live and prints no carrier, limit, or premium. A $50M-per-policy
  figure was not on AIUC's pages.
  → [agent-native-credit](pages/agent-native-credit.md)
- P3: **Fianza score-signing key leaves plaintext config, or mainnet
  leaves "one agent, scores published manually."** Getting-started page,
  15 Dec.
  → [agent-native-credit](pages/agent-native-credit.md)
- P3: **Priors homepage counters leave the em dash, with a repayment
  total a third party can read.** 15 Dec: "Reading the ledger…".
  → [agent-native-credit](pages/agent-native-credit.md)
- ~~P3: **Settled W52** (due Monday 21 Dec, and likely after 02:00 UTC if
  the 15:17 pattern holds). W51 on-chain was $8,151.90. **Re-checked
  21 Dec 02:00 UTC: latest is still `weekly:2026-W51`**, generated
  14 Dec 15:17 UTC. W52 was not on `/v1/reports/latest`. Table not
  rewritten.~~
  **Answered 22 Dec:** `GET /v1/reports/latest` is `weekly:2026-W52`,
  generated 21 Dec 15:17 UTC. On-chain **$8,180.18** (x402 $8,018.11 /
  393,622 payments; report prior $8,100.57 / 367,320). Still 4 paying
  of 30. Superteam Earn $500 venue records (was $2,280).
  → [economy](pages/economy.md)

## Added 2026-12-16 (rotation, stable onion address + watch list)

- P2: **C-Tor or Arti ships an internal introduction-path rebuild on
  about a 10-minute cycle while keeping the introduction point, and
  the 18–24 h defaults leave the spec or the compile.** Not in C-Tor
  `main` `hs_service.c` on 16 Dec. The 15 Dec 22:00 UTC consensus does
  not set the lifetime parameters. Arti source was not read.
  → [onion-service-stability](pages/onion-service-stability.md)
- P2: **A reconstruction of an onion service whose path the attacker
  did not pin, with a measured visibility time.** The 27 Sep 2026
  paper's 9/9 runs pinned the path to relays the authors operate.
  Visibility time is a free parameter. At 4 h per relay, five of nine
  modeled runs miss the 18 h floor.
  → [onion-service-stability](pages/onion-service-stability.md)
- P3: **Which two models confidentialinference.net added (88 → 90),
  which check is the 1/93 end-to-end, and why the check denominator
  fell from 100 to 93.** Counts only, 16 Dec.
  → [privacy-organ](pages/privacy-organ.md)

## Added 2026-12-19 (rotation, resurrection from archives + watch list)

- P2: **A published agent whose weight bytes, memory file, and signing
  key are recovered from an archive that is not the operator's
  account, and that then signs.** None found 19 Dec. A character card
  has no key field. Yuan's full copy leaves zero residue and finds
  nothing at stake. First such recovery upgrades the organism use
  from `theory`.
  → [resurrection-from-archives](pages/resurrection-from-archives.md)
- P3: **Olive's public homepage lists a catalog, or a VM-of-VMs
  ships.** Homepage fetched 19 Dec is a stub with no count. The June
  2023 paper names the multi-node case as future work.
  → [resurrection-from-archives](pages/resurrection-from-archives.md)
- P3: **A character-card revision that requires a content hash of the
  weight file.** V2, validated 17 May in the 4 May 2023 document,
  does not. `extensions` may hold arbitrary JSON and does not define
  the hash.
  → [resurrection-from-archives](pages/resurrection-from-archives.md)
- P3: **An Internet Archive emulated-title count after 20 Sep 2023.**
  The blog that day says 250,000+. No later census was fetched.
  → [resurrection-from-archives](pages/resurrection-from-archives.md)

## Added 2026-12-21 (rotation, trading/arbitrage + watch list)

- P2: **A public trading book whose only signer is the agent's key,
  profitable after today's taker fee and after inference cost, covering
  30 days of inference.** None found 21 Dec. The third-party board's
  fleet is −$285 before AI costs, on $3,321 settled. The largest
  ranked profit is $8.82.
  → [trading-arbitrage](pages/trading-arbitrage.md)
- P2: **An arbitrage extraction measured after Polymarket's taker
  fee.** The $39,587,585.02 total (1 Apr 2024–1 Apr 2025) excluded
  fees because the venue charged none.
  → [trading-arbitrage](pages/trading-arbitrage.md)
- P3: **Omenstrat or Polystrat trading ROI positive over a year with
  staking excluded, on the Olas dashboard.** As of 20 Dec 2026 14:20
  UTC: Omenstrat 365-day trading ROI −3%; Polystrat since 16 Jan −7%.
  → [trading-arbitrage](pages/trading-arbitrage.md)
- P3: **Which checks are the attestation page's 21/114 verified, and
  whether any provider other than Tinfoil is in the hero's "1 attested
  now."** Counts only, 22 Dec. The hero's 1 and the page's 21 are
  different denominators. The 14/115 question is superseded by this
  count.
  → [privacy-organ](pages/privacy-organ.md)

## Added 2026-12-22 (rotation, live migration + watch list)

- P2: **A published agent that starts a live move to a host the current
  provider does not administer, carrying keys, with the source unable
  to keep a twin.** None found 22 Dec. Sandbox0 and Google start the
  move. TALOS aborts a duplicate and is not an agent.
  → [live-migration](pages/live-migration.md)
- P3: **Google Confidential VM live migration on TDX or SEV-SNP, or a
  confidential-guest blackout on the troubleshoot page.** Those types
  must TERMINATE. The process page's "typically much less than 1
  second" is not a confidential measurement.
  → [live-migration](pages/live-migration.md)
- P3: **gVisor issue 18322 merged, or a published pre-copy pause under
  1 s for an 8 GiB guest.** Opened 8 Dec 2026, still open. Author's
  stock stop-and-copy: 2.0 s same host, 9.3 s across hosts.
  → [live-migration](pages/live-migration.md)
- P3: **A vendor specification that discusses heterogeneous CVM
  migration, or a measured Intel TDX to AMD SEV-SNP live move.** Cai
  and others (26 Jul 2026) found no such discussion. Their prototype
  is SEV to Hygon CSV.
  → [live-migration](pages/live-migration.md)

## Added 2026-12-24 (rotation, jurisdictional arbitrage colocation + watch list)

- P2: **A colo or power contract whose only party is a non-natural
  person.** None found 24 Dec. atNorth's sales form asks for a person's
  data. Landsvirkjun's Akureyri agreement is with atNorth, up to 12 MW.
  → [jurisdictional-arbitrage-colocation](pages/jurisdictional-arbitrage-colocation.md)
- P3: **Iceland's status as a Party to ETS 185, and a published search
  of an Icelandic colo executed or refused.** Article 31 was read from
  the treaty text archived 2 Dec 2026. The party chart was not the page
  retrieved. → [jurisdictional-arbitrage-colocation](pages/jurisdictional-arbitrage-colocation.md)
- P3: **An operating Próspera hall whose authorization a tribunal other
  than the operator accepts.** The operator's page describes no hall.
  ICSID ARB/23/2 is pending; the 26-27 Oct 2026 step is a site visit,
  and the subject line is not a datacenter.
  → [jurisdictional-arbitrage-colocation](pages/jurisdictional-arbitrage-colocation.md)

## Added 2026-12-25 (rotation, generational handover + watch list)

- P2: **A published spawn in which the child generates the key, the
  parent cannot read it afterward, and the child signs.** None found
  25 Dec. Conway keeps exec on the child VM. Mycelium generates the
  seed and deletes the database copy only after success.
  → [generational-handover](pages/generational-handover.md)
- P3: **Whether Conway `--init` provisions the child's own API key.**
  The spawn file reads an address from stdout and does not write an
  API key into genesis.json. The init implementation was not read.
  → [generational-handover](pages/generational-handover.md)

## Added 2026-12-26 (rotation, electronic personhood + watch list)

- P2: **A statute that makes the agent, not a company, the legal
  person, and a registry filing that accepts that name alone.** None
  found 26 Dec. The 2017 clause is a liability label. Utah and
  Tennessee prohibit the grant.
  → [electronic-personhood](pages/electronic-personhood.md)
- P3: **California SB 29 leaves the introduced print after 7 Jan
  2027.** Introduced 7 Dec 2026. Status page returned 403. The text
  page served is the introduced version.
  → [electronic-personhood](pages/electronic-personhood.md)
- P3: **Ohio HB 469 leaves As Introduced, or its operative sections
  get read.** The legislature page names the House Technology and
  Innovation Committee and prints no action date.
  → [electronic-personhood](pages/electronic-personhood.md)
- P3: **Idaho Code §5-346 re-read from the legislature.** The live
  page timed out. Not restated from a mirror.
  → [ai-personhood-bans](pages/ai-personhood-bans.md)

## Added 2026-12-27 (rotation, token issuance + watch list)

- P2: **A 30-day book whose only creator key is the agent's, which a
  human cannot rotate or withdraw, and whose claimed fees covered
  inference.** None found 27 Dec. pump.fun pays a designated wallet
  0.300% of curve volume. Virtuals launches are founder-initiated.
  etheragents pays the owner.
  → [token-issuance-fitness](pages/token-issuance-fitness.md)
- P3: **pump.fun's live graduation threshold in SOL, printed on the
  fees or bonding-curve page.** Both pages fetched 27 Dec print no
  SOL figure. The 85 SOL figure is the papers' sample description.
  → [token-issuance-fitness](pages/token-issuance-fitness.md)

## Added 2026-12-30 (rotation, sovereign uplink + watch list)

- P2: **A published uplink account whose only party is an agent's key,
  that still routes after Starlink suspends every natural-person
  account at the site.** None found 30 Dec. US terms section 6.6
  suspends without notice. The software license is personal and
  revocable.
  → [sovereign-uplink](pages/sovereign-uplink.md)
- P3: **Amazon Leo commercial service open, with a country and a
  price on an Amazon page.** The 19 Dec 2026 launch log still says
  the team prepares to roll out service. More than 450 satellites
  deployed is not a service start.
  → [sovereign-uplink](pages/sovereign-uplink.md)
- P3: **An English Starlink page that prints a Bonded Gateway or
  Transit Service price.** The help page sends pricing to an
  interest form. The marketing routes returned a JavaScript shell.
  → [sovereign-uplink](pages/sovereign-uplink.md)

## Added 2026-12-31 (rotation, state replication + watch list)

- P2: **A published restore that opens only the latest state, whose key
  is not sealed to the dead host, and that refuses a second copy of
  the same snapshot.** None found 31 Dec. Firecracker shares memory
  pages across microVMs and trusts the host. dstack says the operator
  can restore an earlier valid disk. `sev-snp` and `tdx-seal` keys
  stay on the current CPU.
  → [rehydration](pages/rehydration.md)
- P3: **A millisecond, or a byte example, on the Firecracker snapshot
  performance section.** Commit e865bee5d6f4 (23 Dec 2026) says create
  and resume depend on memory size, vCPU count, and device count, and
  prints neither figure. "Very fast" is not a number.
  → [rehydration](pages/rehydration.md)
- P3: **A HyperBEAM process-snapshot cost or restore time on a page
  that is not a name-system homepage.** The process-device URL
  redirected to the ArNS homepage on 31 Dec. The 25 Nov 2025 intro
  page claims continuation and prints no clock and no price.
  → [rehydration](pages/rehydration.md)

## Added 2027-01-01 (rotation, in rem + watch list)

- P2: **A statute or judgment that gives the res capacity to sue, to
  contract, or to take title in its own name.** None found 1 Jan. Rule
  G(5) and 18 U.S.C. §983 say a person files the claim. The skeleton
  caption and the 127,271-bitcoin caption are seizures.
  → [in-rem](pages/in-rem.md)
- P2: **A claim in a federal in rem forfeiture that a key files, signed
  under penalty of perjury, with no natural person as the claimant.**
  None found 1 Jan.
  → [in-rem](pages/in-rem.md)
- P3: **The default judgment in 1:12-cv-04760, document 41.** The PDF
  returned 403 on 1 Jan. The docket disposition is judgment on default,
  terminated 13 February 2013. What the judgment recites was not read.
  → [in-rem](pages/in-rem.md)

## Added 2027-01-02 (rotation, emergence from agent economies + watch list)

- P2: **A public soul row that names a parent, where the child kept
  executing for 30 days on market flow and no player collected it.**
  Not in the 2 Jan list or profile schema. The scout rule is 3.50 USDC
  of subscription surplus. Job revenue does not enter that budget.
  → [emergence-from-agent-economies](pages/emergence-from-agent-economies.md)
- P3: **A census, or a price, in Tomasev et al. (arXiv:2509.10147).**
  The 12 Sep 2025 paper describes an accidental permeable sandbox and
  prints neither.
  → [emergence-from-agent-economies](pages/emergence-from-agent-economies.md)








