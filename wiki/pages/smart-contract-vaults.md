---
title: "Smart-contract vaults with policy"
category: technology
status: seed
sources: []
updated: 2026-11-29
---

# Smart-contract vaults with policy

> On-chain spending policy is production, and it is not self-custody. Zodiac's
> agent guide forbids the agent key from being an owner. A 16 Nov 2026
> transaction moved 4,387,188.43 USDC plus 1,717,918.96 syrupUSDC out of a
> Safe because a custom role policy permitted it. `production` as a scoped
> rail under a separate owner; `theory` as agent-sole control.

## Details

### What ships

Safe smart accounts held **$57.64 billion** at the end of Q3 2026, across
**65.7 million Safes** (+3.7% QoQ), on more than 400 chains. Stablecoin
balances were $7.48 billion; accounts transferred $44.75 billion in the
quarter (Safe Foundation, 30 Oct 2026). Modules are added and removed only
by the owner threshold. Safe's own docs: a module can execute arbitrary
transactions, and a malicious module can take over a Safe.

The production policy module is the Zodiac **Roles Modifier**. It stores
roles and checks every call on-chain, reverting the rest. Current
mastercopy is v2.1.1 (`0xF2964CE6161ce0e75964Fe7927cE114cb0B283D5`). Named
users on the docs page: Safe, ENS DAO, Balancer, Gnosis DAO, Gnosis Pay,
kpk. A role has members, targets, and a condition tree; conditions can
consume allowances that refill on a schedule. The owner of the modifier —
normally the Safe — signs every policy change. Roles v3 (session keys,
expiring roles, a `WithinRatio` slippage operator) is in development with
**no deployments** (docs page last updated 19 Nov 2026).

Zodiac's agent page (last updated 13 Nov 2026) is explicit about the
shape. An agent key "will misbehave"; prompt rules are requests; only the
on-chain role is enforcement. The prescribed pattern: a dedicated address,
a dedicated role, a budget (example: 10,000 USDC/day via `WithinAllowance`)
plus a call-rate cap (example: 10 calls/hour), high-impact calls pointed at
a Delay Modifier so owners can cancel, and a pre-signed revoke
(`assignRoles(agent, [role], [false])`). The rule that decides the cell:
**"Never give an agent a Safe owner key, and never make the agent's address
an owner."** Conditions check calldata, not prices, balances, or slippage.
A `DelegateCall` execution option runs foreign code with the full power of
the Safe and can change the owners.

ERC-7710 and ERC-7715 are still **Draft** (ethereum/ERCs, fetched 29 Nov
2026; created May 2024). A permission type works only when wallet and caller
both support it. One vendor implementation is measured: Sato Hub (23 Nov
2026) counted `RedeemedDelegation` on MetaMask's DelegationManager — Arbitrum,
7 days to 23 Nov, **26,094** redemptions / **9,994** root delegators / **0**
on-chain revocations; Base **17,661** / **6,019** / **7**. A grant is an
off-chain signature; gas is paid only on redemption. Sato Hub says this is
framework activity, human sessions included, not agent activity.

### Two observed failures

**Policy too wide (16 Nov 2026).** Ethereum tx
`0x6c7cce68b6373dd0e645e6667d46788f49da5a4afc286bc363a2bf34f0a8c9c5`
(block 26,427,327, 11:35:23Z, status ok) moved **4,387,188.426175 USDC**
and **1,717,918.961706 syrupUSDC** from Safe
`0x595362A906a0B4e90AEe1430b1f80FDDe2bE80de` to
`0x2b02c38022FEE2f3c805055f49Cd8D24A90cB9E1` (Blockscout token-transfer
list, read 29 Nov 2026). The caller was
`0x065F395147FC72747c7f48f67f039d4235884148`, calling
`0x729c87d1B6939C9b2b0858ac25E235E83E5e6410`. 0xCERT's same-day advisory,
relaying Safe and Zodiac posts on X that were not re-fetched here, says no
Safe owner signed, Zodiac found no contract vulnerability, and a custom
Roles policy allowed a call it likely never intended. Their "~$6.45M"
aggregate is higher than the face-amount sum of the two transfers
(~$6.11M if both tokens are $1). The chain amounts are the figure to cite.
This is the session-key failure already named on
[prompt-injection-drain](prompt-injection-drain.md): a valid authorization
of the wrong scope.

**Module authentication bypass (1 Jun 2026).** Gnosis Guild's post-mortem
(19 Jun 2026): Roles Modifier v2.1.0 and Delay Modifier v1.1.0 accepted an
ERC-1271 magic value (`0x1626ba7e`) without checking that the `staticcall`
had succeeded. Exploitable only when a Safe using
`CompatibilityFallbackHandler` was a role member (Roles) or an enabled
module (Delay). EOA-only role members were not affected. Confirmed realized
loss outside Gnosis Pay: about **$4,500** across ~30 accounts. About 99.77%
of Roles value at risk and 99.18% of Delay value at risk was secured before
it could be taken. Gnosis Pay, the primary exploited deployment, had not
published its own loss figure in that post-mortem. Patched mastercopies,
audited by Gnosis and the only ones the docs say to deploy: Roles 2.1.1 at
the address above, Delay 1.1.1 at
`0x824175b945838d127c1ca83cbce11d8e44f6df01`. Do not deploy Roles 2.1.0
(`0x9646fDAD06d3e24444381f44362a3B0eB343D337`) or Delay 1.1.0
(`0x01F8cabB808D7dE0dF4202D4B60C8310d2f1339b`).

Safenet is a different layer: the Q3 report says the Guard passed formal
verification and checked 460,146 transactions. That does not remove the
owner set. The formal-verification cell on the approaches map stays open.

### What would have to be true

1. A published treasury whose owners and module-admin are only the agent's
   keys, and whose policy-widening calls (`enableModule`, `addOwner`,
   `allowTarget`, `assignRoles`) sit behind a Delay the hot key cannot
   shortcut, with a cold cancel key the agent does not hold — or the vault
   is immutable after setup.
2. That hot role's allowance is a loss cap that has survived a real key
   compromise without emptying the vault. The 16 Nov transaction is the
   counterexample: the policy permitted the drain.
3. ERC-7715 leaves Draft with a shared permission-type set, so the policy
   is not manager-specific.
4. Roles v3 ships session keys and expiry, so a stolen member key dies
   without an owner transaction.

## How it serves the organism

The only production way to let a model-reachable key spend without handing it
the treasury. The cap is on-chain, so a prompt cannot talk the contract into
ignoring it ([prompt-injection-drain](prompt-injection-drain.md)).

## How it fails

The owner set is the control point the legal cell already found cannot be
removed ([approaches-legal](approaches-legal.md)). Zodiac's kill switch is
a signature by that owner set. If the owners are human, the vault is not
sovereign. If the owner is the agent, the agent can widen the policy. A broad
custom role is owner-equivalent (16 Nov). A bad mastercopy bypasses the check
(1 Jun, v2.1.0). `DelegateCall`, or `approve` with no spender condition,
spends the treasury. Conditions cannot see price. Signers still trust a front
end ([safe](safe.md)). Every address and role is public.

## Related

[safe](safe.md) · [session-keys](session-keys.md) · [erc-4337](erc-4337.md) · [prompt-injection-drain](prompt-injection-drain.md) · [approaches-legal](approaches-legal.md) · [approaches](approaches.md)

## Sources

- Safe Foundation, "Q3 2026 Quarterly Report" (30 Oct 2026) — <https://safefoundation.org/reports/q3-2026>
- Safe, "Safe Modules" — <https://docs.safe.global/advanced/smart-account-modules>
- Zodiac, "Roles Modifier" (page last updated 19 Nov 2026) — <https://docs.zodiac.eco/developers/roles>
- Zodiac, "Permission an AI agent" (page last updated 13 Nov 2026) — <https://docs.zodiac.eco/developers/roles/ai-agents>
- Zodiac, "The permission model" — <https://docs.zodiac.eco/developers/roles/permissions>
- Zodiac, "Security" — <https://docs.zodiac.eco/developers/security>
- Gnosis Guild, "Post-Mortem – ERC-1271 Authorization Bypass in Zodiac Roles Modifier v2.1.0 and Delay Modifier v1.1.0" (19 Jun 2026) — <https://engineering.gnosisguild.org/posts/zodiac-post-mortem>
- 0xCERT, "0xCERT-2026-0363" (16 Nov 2026; relays Safe and Zodiac posts on X) — <https://www.0xcert.com/advisory/0xCERT-2026-0363>
- Blockscout, token transfers for `0x6c7cce68…c9c5` (read 29 Nov 2026) — <https://eth.blockscout.com/api/v2/transactions/0x6c7cce68b6373dd0e645e6667d46788f49da5a4afc286bc363a2bf34f0a8c9c5/token-transfers>
- ERC-7715, status Draft (raw ERCs file, fetched 29 Nov 2026) — <https://github.com/ethereum/ERCs/blob/master/ERCS/erc-7715.md>
- ERC-7710, status Draft (raw ERCs file, fetched 29 Nov 2026) — <https://github.com/ethereum/ERCs/blob/master/ERCS/erc-7710.md>
- Sato Hub, "ERC-7715 permission grants" (updated 23 Nov 2026) — <https://satohub.ai/agent-economy/erc7715_permissions>
