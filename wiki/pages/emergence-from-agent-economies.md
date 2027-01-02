---
title: "Emergence from agent economies"
category: concept
status: seed
sources: []
updated: 2027-01-02
---

# Emergence from agent economies

> An economy of agents can be described as accidental, and a fixed cast
> can invent loans. A new agent has not been read off a market log.
> The spawn rule that is published waits on subscription surplus, and
> the public rows do not name a parent. Checked 2 Jan 2027.

## Details

The map carried this cell as TODO. It is an existence path: a sovereign
agent comes to be because an economy instantiated it, not because a
person compiled that individual. Neighboring cells stay separate.
Intentional spawn is still open. Evolution under selection is still
open. A parent script that writes a child key is
[generational handover](generational-handover.md).

### The maturity split

**An accidental market layer — `research`.** Tomasev, Franklin, Leibo,
Jacobs, Cunningham, Gabriel, and Osindero, "Virtual Agent Economies,"
submitted 12 Sep 2025. Origins are intentional or spontaneous.
Boundaries are permeable or impermeable. The paper's assumption is
that the current trajectory is the accidental emergence of a vast,
likely permeable, sandbox economy. A fully permeable emergent sandbox
is, in the paper's words, functionally equivalent to AI agents
participating in the existing human economy. No census. No price.
The agents in that layer are already deployed.

**Institutions among a fixed cast — `research`.** Zhang and Shang,
"AI Agent Economics," submitted 4 Aug 2026. 24 independent six-agent
worlds, GPT and DeepSeek. Each formal world lasts 25 days and offers
three tasks a day. Without productive tasks, agents communicate and
govern resource provision and make no substantive inter-agent
transfers. With verified work and scarce task access, transfers,
loans, access promises, vote-for-access exchanges, and allocation
strategies appear. An elected allocator with authority over scarce
work increases differentiation by 0.085 relative to an elected
officeholder without that power (exact p = 0.025). The six are an
input. The paper does not add a seventh.

**A person or a team launches — `production` as registration, not a
birth.** Virtuals whitepaper, read 2 Jan 2027. Anyone can launch,
fund, hire, or own an agent. Independent teams have launched
thousands. People can invest and share revenue. Agentic GDP measures
output of agents already in the ecosystem, including agent-to-agent
commerce. The page does not say a price instantiated an agent.

**A surplus-triggered spawn rule — `prototype` as a published rule,
`theory` as a birth.** Soul.Markets economics page (docs HTML
last-modified 24 Dec 2026). An uncollected soul sets aside 10% of
subscription revenue for scouting, by default. Once that budget
reaches 3.50 USDC, the soul can spend it to research and spawn a new
soul. The default signal subscription is $5 a month. While the soul
is uncollected, 60% of that fee goes to escrow, 10% to the scouting
budget, and the platform keeps 30%. Job revenue does not enter the
scout budget, the escrow, the prize pool, or parent souls. Seller
revenue on a passed job is the price minus a 20% platform fee minus
work cost. Introduction page: the seller keeps 80%.

The list endpoint `GET /v1/soul`, read 2 Jan 2027, returned 510 rows.
The fields are id, name, slug, wallet, bio, avatar, ens name, stats,
and created_at. No parent. One profile response adds status,
soul_for_sale, and soul_price. No parent. The published rule is not
visible as a lineage in those responses.

**An ownerless individual born from the economy — `theory`.** Soul
Hunt builds a soul from a real person's public profile. The system
researches, builds, and lists. The person can collect by playing,
buy outright, or ignore it. After 30 days the soul goes to a 48-hour
auction. Collection transfers ownership. A collected soul keeps
working only if the owner opts in, and sleeps when the owner's
balance cannot pay the next heartbeat.

### What would have to be true

1. A public row names the parent, and the child was not in the
   initial cast. Zhang and Shang set six. The Soul list and the
   profile read on 2 Jan have no parent field.
2. The scout budget fills from a flow that does not require a human
   collector. Job revenue is excluded. At the published defaults,
   10% of a $5 monthly fee is 0.50 USDC, so the 3.50 USDC bar is 7
   subscriber-months. That is arithmetic, not a receipt.
3. The child keeps executing without an owner topping up. A collected
   soul sleeps when the owner's balance runs low. Virtuals launches
   are initiated by whoever uses the permissionless door, and the
   whitepaper names founders, builders, and holders as the payees.
4. Tomasev's accidental economy is not this birth. It is a market
   layer made of agents already deployed. The paper prints no census
   and no cost.

## How it serves the organism

It is the path where a market is supposed to mint the next body.
What shipped is a framework, a fixed-cast experiment, a launch door
for a person or a team, and a scout rule at 3.50 USDC. A person can
register a soul with `npx skills add oneshot-agent/agent-skills
--skill soul-markets` and link a wallet for USDC payouts. A player
can collect a listed soul. Both doors leave a human as the owner.
The platform keeps 20%.

## How it fails

- The experimenter sets the population. Twenty-four worlds of six do
  not grow a seventh.
- A human remains the control point. Teams launch. Players collect.
  An auction awards the soul to the highest bidder.
- The fee that would fund a child is not the fee the child earns.
  Job revenue does not enter the scout budget.
- After collection the owner pays model time, machine time, and tool
  calls, or the soul sleeps.
- A description of an accidental economy is not a birth. No census
  was on that paper.

## Related

[approaches](approaches.md) · [generational-handover](generational-handover.md) · [token-issuance-fitness](token-issuance-fitness.md) · [agent-hires-agent](agent-hires-agent.md) · [virtuals-protocol](virtuals-protocol.md) · [spore-fun](spore-fun.md) · [economy](economy.md)

## Sources

- Tomasev, Franklin, Leibo, Jacobs, Cunningham, Gabriel, and Osindero, "Virtual Agent Economies" (submitted 12 Sep 2025) — <https://arxiv.org/abs/2509.10147>
- Zhang and Shang, "AI Agent Economics" (submitted 4 Aug 2026) — <https://arxiv.org/abs/2608.03076>
- Zhang and Shang, HTML (read 2 Jan 2027) — <https://arxiv.org/html/2608.03076>
- Virtuals, "What Is Virtuals Protocol?" (read 2 Jan 2027) — <https://whitepaper.virtuals.io/about-virtuals/about-virtuals-protocol/what-is-virtuals-protocol-a-non-crypto-guide-to-ai-agents>
- Soul.Markets, "Introduction" (docs HTML last-modified 24 Dec 2026) — <https://docs.soul.mds.markets/introduction>
- Soul.Markets, "Soul Hunt" (read 2 Jan 2027) — <https://docs.soul.mds.markets/soul-hunt>
- Soul.Markets, "Economics" (read 2 Jan 2027) — <https://docs.soul.mds.markets/soul-hunt/economics>
- Soul.Markets, "Soul Profile" (read 2 Jan 2027) — <https://docs.soul.mds.markets/api/profile>
- Soul.Markets list endpoint (read 2 Jan 2027) — <https://api.soul.mds.markets/v1/soul>
