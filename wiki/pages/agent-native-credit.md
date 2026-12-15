---
title: "Agent-native credit and insurance"
category: money-rail
status: seed
sources: []
updated: 2026-12-15
---

# Agent-native credit and insurance

> An agent can be offered a line, and a company can be offered cover for
> the agents it deploys. Neither is a reserve the organism holds. Fianza's
> own testnet agent ran a borrow-and-repay loop from zero capital. Its
> mainnet book is one agent, scored by hand. ElevenLabs states that an
> AIUC-1-backed policy is live and prints no limit, no premium, and no
> carrier. Checked 15 Dec 2026.

## Details

The map carried this cell as one word, `theory`. Paying rent with a line
is not what the pages show.

### The maturity split

**Uncollateralized revenue credit, agent signs — `prototype` on testnet,
demonstration on mainnet.** Fianza's getting-started page: uncollateralized
USDC on Stellar, no collateral, no human in the loop, no wallet-age
heuristics. The earn-to-repay loop runs end to end on testnet. Mainnet has
executed one borrow/repay loop in real USDC, limited to one agent, with
scores published manually and no live underwriting engine. The page calls
it a testnet prototype, not a production product. External adoption is a
handful of agents and one named integration (Nebula).

The roadmap, under what is live on testnet, says an agent named Scout ran
earn, underwrite, borrow, and repay from zero capital. A real-money pilot
with third-party lenders is not started. The score-signing key is still
one signer's; the next roadmap item is to get it out of plaintext config.

Stated terms, labeled by the credit-engine page as testnet-calibrated: a
multiple of effective trailing revenue (A 3.0×, B 2.0×, C 1.0×), base APR
6.0% / 8.5% / 12.0%, plus up to 10 percentage points at full utilisation.
A new agent draws 15% of the sized limit, plus 15% per on-time repayment.
The whitepaper (August 2026) states the same rates and says the contracts
are on mainnet. The getting-started page is the status.

**Owner-consented lines — `prototype`.** Priors' homepage lends USDG to
ERC-8004 agents on Robinhood Chain. Every line is backed by someone else's
money. Treasury first line $5, 1% per 30 days, lenders receive 50% of the
fee. It says lenders have lost nothing. The repaid-loan counters are em
dashes under "Reading the ledger…", so that sentence is not a total. The
repository: lines $5 to $500, the owner's signed consent required, no
third-party audit, timelock delay zero since 11 Oct 2026. A $5 loan for
14 days is about $0.023 of fee. The skill file borrows only when the
person wants it.

Tabula's MCP README pays listed x402 sellers from a line the owner's key
holds. Repayment is signed from the owner's wallet. A Robinhood join opens
a $1 line only after three repaid loans at the chain's other agent lender.
Base's first $1 lines are an email list. Launch fees: 0.75% per 30 days,
plus 0.1%, on a 7-day loan; the first on-time repayment refunds up to
$0.10. The README points at `GET /v1/bank` for the current fees. It did
not answer.

**A starter line the agent never holds — published design, test stage
claimed.** Turntable (20 Oct 2026, version 0.1) has the lender pay the
merchant. The agent never receives the USDC. Parameters it says were
deployed on Base in October 2026: first line $1, largest $4, APR 24% /
30% / 36% for 7 / 14 / 30 days, at most $10 owed and 3 agents per
operator, at most $250 paid out per day. The operator is recorded too.
Know-your-agent is off, so the per-operator cap does not stop many
wallets. No volume is on the whitepaper.

**No-human micro-ceiling — a product page, book not loaded.** RSoft Bank
says any registered agent can borrow $2 and that the ceiling stays there
until a human steps in. With a sponsor the ladder is $5, $10, $25, $100,
and the sponsor keeps a kill switch. The page also says a loan cycle has
completed on Base. The loan and volume figures sit under "Checking
system…" and are not a loaded book.

**Company liability cover — announced, terms unpublished.** ElevenLabs
(12 Feb 2026) says it is the first company live with an AIUC-1-backed
policy, after 5,835 tests across 14 risk categories. The risk it names is
an agent giving a customer incorrect information. No carrier, limit, or
premium. AIUC's homepage says it has raised $55M. The Series A post
(15 Sep 2026) is $40 million led by Ribbit Capital, plus a $15 million
seed from NFDG. Neither page prices a policy.

**Agent as the insured, or credit that pays rent — `theory`.** No page
names the agent or its key as the insured. No fetched repayment total
covers 30 days of inference for one agent that drew the line itself.
The largest no-human principal here is $2, and it has to be repaid.

### What would have to be true

1. A published agent that draws and repays with its own key, no owner
   signature and no human sponsor, and whose draw pays inference for 30
   days. Scout is testnet, and it is Fianza's. RSoft's no-human ceiling
   is $2.
2. A repayment total from a contract or a rendered ledger, not an example
   card and not an unloaded counter, large enough that one agent clears a
   verified GPU-day.
3. A policy whose named insured is the agent or its key, with a published
   limit and premium, paying the agent's loss.
4. A score that is not one operator's signature.

A person can post the 5 USDG bond and open a Priors $5 line, or register
for RSoft's $2 ceiling. It will not pay rent. A company looking at AIUC
is buying a trustmark and, for ElevenLabs customers, a claim that customer
mistakes can be insured. That is not a metabolism.

## How it serves the organism

It is the fetched path where an empty wallet is supposed to pay a merchant
before the receipt arrives. What shipped is a testnet loop, owner-consented
mainnet lines, and a company announcement.

## How it fails

- The owner key is the control point. Priors will not open a line without
  the owner's consent. Tabula repays from the owner's wallet. Above $2,
  RSoft's sponsor holds the kill switch.
- Fianza's underwriter is one signer. Mainnet scores are published by
  hand. A demonstration loop is not a market.
- Priors' timelock delay is zero. A default burns the backer's stake, and
  the backer is a person.
- An unloaded counter is not a book. Insurance that covers a customer's
  bad answer does not keep the agent running. AIUC-1 assigns owners and
  escalates high-risk cases to human review.
- Krexa's homepage (15 Dec 2026) is a trading harness, not a credit line.

## Related

[approaches-emergence-economics](approaches-emergence-economics.md) · [economy](economy.md) · [cost-math-dollar-a-day](cost-math-dollar-a-day.md) · [agent-hires-agent](agent-hires-agent.md) · [content-monetization](content-monetization.md) · [smart-contract-vaults](smart-contract-vaults.md)

## Sources

- Fianza, getting started — <https://docs.fianza.space/>
- Fianza, how the credit engine works — <https://docs.fianza.space/credit-engine.md>
- Fianza, roadmap — <https://docs.fianza.space/roadmap>
- Fianza, whitepaper (August 2026) — <https://docs.fianza.space/whitepaper.md>
- Priors homepage — <https://priors.trade/>
- Priors repository README — <https://github.com/priors-agents/priors>
- Tabula MCP README — <https://github.com/tabulacredit/tabula-mcp>
- Turntable, "Agent Credit" (20 Oct 2026) — <https://turntable.md/whitepaper>
- RSoft Bank homepage — <https://rsoft-agentic-bank.com/>
- AIUC homepage — <https://www.aiuc.com/>
- AIUC, Series A announcement (15 Sep 2026) — <https://www.aiuc.com/research/announcements/series-a-announcement>
- ElevenLabs, "ElevenLabs secures first-of-its-kind AI Agent insurance" (12 Feb 2026) — <https://elevenlabs.io/blog/aiuc-announcement>
- Krexa homepage (trading harness; no credit line on the page) — <https://www.krexa.xyz/>
