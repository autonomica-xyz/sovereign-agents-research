---
title: "Diaspora — many small partial copies"
category: concept
status: seed
sources: []
updated: 2026-12-19
---

# Diaspora — many small partial copies

> A file can already live as shares, and any k of them rebuild it. The
> thing that names those shares is still one file, one grant, or one
> account. No published agent has resumed from shares after that
> capability was gone. Checked 13 Dec 2026.

## Details

The map cell carried one `research` label. That label fits a paper
about coded fragments. It does not fit a mind. Full copies are a
different cell ([rehydration](rehydration.md)).

### The maturity split

**Coded object, account attached — `production` as a file service.**
Storj's FAQ: each object is encrypted, broken into 64 MB segments, and
erasure-coded. The example on that page, and again on the repair page,
is 29 of 80 pieces. The repair page: "You only need any subset of the
total pieces to retrieve a file (e.g. 29 of the 80)." Repair workers
rebuild pieces when the count hits the repair threshold. The satellite
keeps the metadata. A link-share URL "exposes your access grant."
Pricing page, last updated 15 Jul 2026, effective 1 Jul 2026: Standard
**$7/TB/month** storage and **$7/TB** egress; 50 kB minimum object; 30-day
minimum duration; **$5** monthly floor, waived for USDC. Opt-out freezes
the account and deletes the data within 45 days. Derived from the
example, not from a constant printed on those pages: 80/29 is about
2.76× piece expansion. The pricing page bills "actual bytes stored" and
does not say that is piece-bytes, so the $7 rate is not multiplied
here. Derived: at $7/TB the $5 floor covers 714 GB; a 10 GB object is
$0.07 of usage and still $5 unless the account pays in USDC. Node
software v1.167.1 was published 25 Nov 2026.

**Friend grid — `production` as software a person runs, quiet since
late 2024.** Tahoe-LAFS about page: the client encrypts, encodes, and
spreads shares. Defaults: N = 10, H = 7, K = 3. Any 3 shares recover
the file. With those defaults, failure of 5 servers (H−K+1) makes the
data unavailable. PyPI's current release is 1.20.0, uploaded 19 Dec
2024. No dollar price on the about page. Derived expansion: 10/3, about
3.33×.

**Agent skill on that grid — `prototype`, dormant, and the cap is one
file.** [Horcrux](https://github.com/AlloySecureGroup/Horcrux) (0 stars,
created and last push 11 Aug 2026). README: a later session restores
from one state file that holds the introducer address and the root
capability. "There is no recovery if it is lost." The described
self-test is a localhost 2-of-3 grid. The README states
the expected output. No published result of that script was found.
Tahoe-LAFS 1.20.0, which matches current PyPI.

**Anonymous fragments — `production` as a network, hostile to an
unpopular mind.** [Hyphanet](hyphanet.md) docs: forward error correction
and healing; files over 1 kB become 32 kB content-hash keys; the
decryption key is part of the key, not of the piece. "Files are kept or
deleted depending on how popular they are." There is no delete
operation. Build 1507 was published 4 Sep 2026. Pieces without the key
are not the file. An agent nobody requests is evicted.

**Optional coded chunks, rent expires — `production` as a primitive.**
Swarm's erasure-coding docs: Strong is 21 parity chunks on 107 data
chunks (**19.6%** more); Paranoid is 90 on 38 (**236.8%** more). The
≥99.9999% figure is for each 128-chunk segment given the stated loss,
not for a whole file. The docs page does not print a postage price.
No dollar figure.

**Vendor architecture page — self-reported, not a measured resume.**
PaliMesh's technology page (clawchain.io): optional Reed-Solomon
RS(4+2), RS(6+3), and RS(8+4), each listed at 1.5× against 3.0× for
triple replication. The default write path is still K=3 full-block
push. `repairTick` scans up to 50 CIDs every 10 minutes. Provider
records last 24 hours. Soul recovery is "2/3 guardian social recovery."
"Today the writer stores for free." The paid market has "no dates."
The resurrection state machine is named. The page prints no repository
and no restore count.

**KV parity inside one serving job — `research`, not a diaspora.**
GhostServe (arXiv 2605.00831, MLSys 2026) stores parity shards of the
KV cache in host memory. The 8:2 coding in Figure 2 cuts host-memory
overhead 75% and checkpoint latency 73% versus full replication, on
LLaMA-3-70B. The abstract: checkpoint latency down by up to 2.7×, and
recovery latency by 2.1×, for a single batch. The parity dies with the
cluster. It is not weights, memory, and a harness in other people's
houses.

**Organism use — `theory`.** No published agent was found whose only
surviving copies were partial shares, that resumed after n−k hosts
were gone, and whose capability was not itself a single file. Horcrux
states the opposite of that last clause.

## What would have to be true

1. The capability is not one file. A Tahoe read-cap, a Storj access
   grant, a Hyphanet CHK, a Horcrux `state.json`, or a 2/3 guardian set
   is a root. Splitting the file and keeping the map in one place does
   not split the life.
2. Repair does not need an account a freeze can end. Storj deletes
   opted-out data within 45 days. Swarm postage expires. Hyphanet drops
   what nobody requests.
3. A published run loses n−k hosts and resumes, and the keys in the
   resume were not sitting in a leftover state file.
4. The shares hold weights, memory, and a harness spec. A KV-cache
   parity shard of one request does not count.

## How it serves the organism

Losing some hosts is not death, and no one host holds a readable mind.
The expansion is a few times the file, not a full copy per host.

## How it fails

The map is the life. Whoever holds the grant, the read-cap, or the
state file holds the organism, and whoever can freeze the account or
stop the repair workers can wait out the shares. Unpopular fragments
are deleted on purpose. A coded file on one company's satellite is a
bill, not a diaspora.

## Related

[approaches-distributed-mind](approaches-distributed-mind.md) ·
[approaches](approaches.md) · [rehydration](rehydration.md) ·
[resurrection-from-archives](resurrection-from-archives.md) ·
[hyphanet](hyphanet.md) · [consensus-replicas](consensus-replicas.md)

## Sources

- Storj, file repair — <https://storj.dev/learn/concepts/file-repair>
- Storj FAQ — <https://storj.dev/support/faqs>
- Storj, simplified pricing (last updated 15 Jul 2026) — <https://storj.dev/dcs/pricing/simplified>
- Storj v1.167.1 — <https://github.com/storj/storj/releases/tag/v1.167.1>
- Tahoe-LAFS, about — <https://tahoe-lafs.readthedocs.io/en/latest/about-tahoe.html>
- tahoe-lafs 1.20.0 on PyPI — <https://pypi.org/pypi/tahoe-lafs/json>
- Horcrux — <https://github.com/AlloySecureGroup/Horcrux>
- Hyphanet documentation — <https://www.hyphanet.org/pages/documentation.html>
- Hyphanet build 1507 — <https://github.com/hyphanet/fred/releases/tag/build01507>
- Swarm, erasure coding — <https://docs.ethswarm.org/docs/concepts/DISC/erasure-coding/>
- PaliMesh technology page — <https://www.clawchain.io/en/technology>
- GhostServe, arXiv 2605.00831 — <https://arxiv.org/abs/2605.00831>
