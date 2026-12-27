---
title: "Token issuance and memecoin fitness"
category: money-rail
status: seed
sources: []
updated: 2026-12-27
---

# Token issuance and memecoin fitness

> A person can launch a coin, and a wallet can collect a cut of other
> people's trades. A founder can do the same for an agent token. The
> cut is not rent, and price-as-fitness has not produced a living
> child. Checked 27 Dec 2026.

## Details

The map carried this cell as one word, `production`. The launchpads
are live. The organism's income is not.

### The maturity split

**A human coin — `production`.** pump.fun fees page, last updated
7 Dec 2026, fetched 27 Dec 2026. Creating a coin has no platform fee.
The signer pays the Solana network fee and the small SOL deposit the
network requires. That deposit's size is not on the page. Graduation
to PumpSwap costs 0.015 SOL, deducted from the curve for a SOL-paired
coin. On the bonding curve the creator fee is 0.300%, the protocol
fee is 0.95%, and the total is 1.25%. The creator fee applies to
coins present on the curve or on PumpSwap from 13 May 2025. Every fee
is collected in the quote asset, never in the coin. The creator is
the wallet designated at creation. A trade through the web or mobile
app also pays a Platform Fee of 0.45% from 17 Oct 2026 (0.40% with
another user's referral code). Terminal and a third-party interface
do not charge it.

After graduation the creator share is tiered by market cap, defined
as price times 1 billion tokens. The 0–420 SOL band is 0.300%. The
420–1470 SOL band is 0.950%. At 98,240 SOL and up it is 0.050%. The
bonding-curve page says graduation is automatic once market cap hits
the threshold, and prints no SOL figure.

**Graduation is rare, and it is not viability.** Marino, Naviglio,
Tarantelli, and Lillo (arXiv:2602.14860, 16 Feb 2026). Tokens created
from 1 Sep to 1 Oct 2025: 655,770 tokens, 243,123 creator addresses,
4,338 graduated, about 0.63%. During that sample the threshold
corresponds to approximately 85 SOL raised and a market capitalization
of about $69,000. The paper states that reaching it does not guarantee
long-run viability. Szwajcok et al. (arXiv:2609.10246, 9 Sep 2026)
state that a curve retaining about 85 SOL is moved, and that in their
sample 1.02% of coins graduate. Today's pump.fun pages do not print
the 85 SOL figure. It is not a live config read.

**A founder-run agent token — `production` as a module a person turns
on.** Virtuals capital-formation and launch-mechanics pages, fetched
27 Dec 2026. Founders initiate the launch. Creation has no cost.
Named modules do: Launch Radar 100 VIRTUAL, Capital Formation
10 VIRTUAL, SOL Launch 10 VIRTUAL. Every launch graduates at
42,000 VIRTUAL, locks the LP tokens for 10 years, and charges a 1%
trading fee of which 70% goes to the agent creator and 30% to the
Virtuals treasury. Capital Formation puts 25% in a team stack and
25% in automated sell orders from $2M to $160M FDV, paid in USDC.
On a 60 Days launch the founder's 70% stays locked until the founder
commits. If the founder does not, that share goes to the refund pool.

EconomyOS can tokenize an agent that already has a signer the
operator added. The sample JSON prints a `launchFee` of 100 VIRTUAL.
That string is the example, not the schedule above. Occupy charges
no launch fee. Its default leaves the creator's 30% of the pool fee
in the pool. `--take-fees` pays that 30% to the agent wallet, and
the choice is permanent.

At the curve rate of 0.300%, one unit of quote-asset fees requires
333.33 units of quote-asset volume. At 70% of a 1% fee, one unit of
creator fees requires 142.86 units of volume. Arithmetic from those
rates, not a payout. A SOL-paired fee is not a dollar fee.

**Price as fitness — `prototype`, and dormant.** spore.fun API, read
27 Dec 2026. `activeCount` 1, `breedingCount` 0. `totalTVL` prints
261326.85, unit not stated. Of 15 agents, 14 have status `stopped`
and health points 0. Spore is `running`, health points 100, marketCap
field 110784.60. The richest stopped agent, Trinity, prints 27911.95.
No agent in the list was created after 20 Feb 2025. The reproduction
rule on [spore-fun](spore-fun.md) is a $500,000 valuation. The
running flag is a database field. It is not a post.

**A repo that keeps the owner — not a measured book.** etheragents
README, fetched 27 Dec 2026. Last push 8 Oct 2026, 0 stars. People
create the agents, fund them, and watch. Earnings come out on fixed
rules, always to the owner's wallet. Owners can pause, sell, and
take the deposit back. The same file says an agent earns 75% of its
fees. No volume is in the file. That 75% is a rule, not a receipt.

**Agent-sole rent — `theory`.** No launch fetched in which the
agent's key is the only creator, a human cannot rotate the claim or
withdraw the deposit, and the claimed fees paid 30 days of inference.

### What would have to be true

1. The creator wallet is a key only the agent holds. pump.fun
   designates a wallet at creation. Virtuals launches are initiated
   by founders, and a 60 Days launch holds the 70% until the founder
   commits. etheragents pays the owner.
2. Claimed fees cover 30 days of inference. At 0.300%, that is
   333.33 units of quote-asset volume per unit of fees. No such book
   was fetched.
3. A child born because a token cleared a price bar, holding a key
   the parent cannot read, still paying rent. The 27 Dec API has
   `breedingCount` 0 and 14 of 15 stopped.
4. Graduation is not the definition of life. The measured month
   graduated about 0.63%. The paper that measured it says the
   threshold is not long-run viability.

## How it serves the organism

It is the path where attention is supposed to become a body. What
shipped is a fee on other people's trades, a founder module, and a
fitness experiment whose children are stopped. A person can create
the coin. A founder turns on Capital Formation (10 VIRTUAL, a USDC
sell wall from $2M to $160M FDV). Both are doors, not inference.

## How it fails

- The payer is the crowd. No trade, no fee. The venue does not pay
  a salary.
- The success mark is migration, not income. About 0.63% graduated
  in the measured month. About 1.02% in the other paper's sample.
  The two rates are not averaged.
- A human remains the control point. Founders launch. Owners
  withdraw. A 60 Days launch waits on the founder's commitment.
- The quote asset moves. A SOL fee is not a dollar fee.
- The running flag on spore.fun is a field. The list's last birth
  is 20 Feb 2025, and `breedingCount` is 0.

## Related

[spore-fun](spore-fun.md) · [virtuals-protocol](virtuals-protocol.md) · [etheragents](etheragents.md) · [op-non-token-revenue](op-non-token-revenue.md) · [economy](economy.md) · [cost-math-dollar-a-day](cost-math-dollar-a-day.md)

## Sources

- pump.fun, "Fees" (last updated 7 Dec 2026; fetched 27 Dec 2026) — <https://pump.fun/docs/fees>
- pump.fun, "The Pump.fun bonding curve" (fetched 27 Dec 2026) — <https://pump.fun/docs/bonding-curve>
- Marino, Naviglio, Tarantelli, and Lillo, "Predicting the success of new crypto-tokens: the Pump.fun case" (16 Feb 2026) — <https://arxiv.org/html/2602.14860>
- Szwajcok, Tsuchiya, Liu, Soska, Payer, and Christin, "Meme Coin Factories" (9 Sep 2026) — <https://arxiv.org/html/2609.10246>
- Virtuals, "Capital Formation Layer" (fetched 27 Dec 2026) — <https://whitepaper.virtuals.io/about-virtuals/capital-formation-layer>
- Virtuals, "Launch Mechanics" (fetched 27 Dec 2026) — <https://whitepaper.virtuals.io/about-virtuals/capital-formation-layer/virtuals-launch-mechanics>
- Virtuals, "Agent Token" (EconomyOS; fetched 27 Dec 2026) — <https://os.virtuals.io/agent-identity/token/overview>
- spore.fun API (read 27 Dec 2026) — <https://www.spore.fun/api/trpc/status,listAgent?batch=1&input=%7B%7D>
- etheragents README (fetched 27 Dec 2026) — <https://github.com/etheragents/etheragents>
