---
title: "SporeStack (and Slow Servers)"
category: compute
status: stable
sources: [docs/state-of-the-art.md]
updated: 2026-12-11
---

# SporeStack

> The archetypal machine-buyable VPS: fund a token with XMR, BTC or BCH and
> drive servers through an API reachable over Tor and I2P, with no account.
> EternalSeedBox was built on it. New-token issuance is **open**. As of
> 11 Dec 2026 the impatient floor is $500, not $5,000: codes are sometimes
> activated for a $10 minimum, $500 creates a token immediately, and a
> sub-$500 token (as little as $10) is allowed once per 24 hours. The
> 7 Nov 2026 maintenance post said "no more new signups"; `POST /token`
> still contradicts that. As of 6 Dec 2026 unused tokens are also deleted;
> the 90-day never-used rule is stated as not yet in effect.

## Details

- Resold DigitalOcean and Vultr capacity, so it never offered confidential
  execution.
- Token model: a 32–64 char secret is the account. `$5` minimum top-up on an
  existing token (homepage, 1 Dec 2026). **New tokens:** "Codes will sometimes
  be activated to offer a $10 minimum deposit. $5,000 will let you create a
  token if you are impatient. Sub-$5,000 (as little as $10) tokens are allowed
  once per 24 hours." The standing "$10 if you have a code" sentence from
  27 Nov is gone. `POST /token` is still in
  `api.sporestack.com/openapi.json` (summary "Token New"). The site-root
  `/openapi.json` is 404; the API host is the one that answers.
- **11 Dec 2026:** homepage 25,600 bytes (was 25,564 on 6–10 Dec). The
  impatient sentence is now "$500 will let you create a token if you are
  impatient. Sub-$500 (as little as $10) tokens are allowed once per 24
  hours." `$5` on an existing token, the sometimes-activated `$10` code
  window, and the deletion rules (including "not in effect yet" on the
  90-day never-used rule) are unchanged.
- **6 Dec 2026:** homepage 25,564 bytes (was 24,827 on 2–5 Dec). Deposit
  copy unchanged from 1 Dec ($5,000 impatient floor). New: "We delete tokens that meet the following criteria"
  — banned 90+ days; never used and 90+ days old ("a new policy and not in
  effect yet"); unused a whole year with less than $1; unused 3 years with
  any balance. "Not used" means no active servers or paid invoices.
- Same operator runs **Slow Servers** (SSH-based signup, Tor; committed to run
  to ≥2030). The 7 Nov post also says the operator is open to selling
  SporeStack for $100k–$1M.
- API changelog: **2026-11-18 "Affiliate is no more."**; earlier breaking
  changes require an explicit `provider` and `region` on every launch.
- Acceptable-use policy can forfeit a token's balance. Abuse (250 masscan
  servers on a $1,000 token) is what drove the 7 Nov restrictions.

## How it serves the organism

Showed the right interface: an API a program can pay and use anonymously.

## How it fails

It is the clearest [supplier-shutdown](supplier-shutdown.md) case: one
reseller's abuse response ended reproduction for an entire lineage
([eternalseedbox](eternalseedbox.md)).

## Related

[eqvps](eqvps.md) · [supplier-shutdown](supplier-shutdown.md) · [bitlaunch](bitlaunch.md) · [op-anonymous-confidential-compute](op-anonymous-confidential-compute.md)

## Sources

- SporeStack changelog — <https://api.sporestack.com/changelog>
- Maintenance-mode post (7 Nov 2026) — <https://sporestack.com/blog/posts/2026-11-07-maintenance-mode.html>
- Slow Servers — <https://slowservers.net/>
