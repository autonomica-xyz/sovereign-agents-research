---
title: "Stable onion address"
category: concept
status: seed
sources: []
updated: 2026-12-16
---

# Stable onion address

> A .onion that stays findable is a production name. The circuit that
> keeps it findable is still 18–24 hours, and that duration is a measured
> location leak. Constantinides and Rahimi (arXiv 2609.33831, submitted
> 27 Sep 2026) reconstructed the introduction path in 9 of 9 runs on a
> service they operated, with the path pinned to relays they operate. The
> abstract's 2.2 h is their model with free visibility, not a timed
> seizure of a third-party host. The proposed fix — rebuild the internal
> path about every 10 minutes and keep the introduction point — is not in
> C-Tor main. Checked 16 Dec 2026.

## Details

The [approaches map](approaches.md) had no row for this. [Location
hiding](location-hiding.md) already pointed at onion services.
[Tor onion services](tor-onion-services.md) already named traffic
fingerprinting as a failure. The 10 Dec covert pass left this paper
uncelled. The cell is the cost of keeping one address.

### The maturity split

**The name — `production`.** An onion service is a running Tor feature.
[Onionbalance](https://onionservices.torproject.org/apps/base/onionbalance/)
load-balances one address across backend instances and says it protects
the identity key. Its overview does not describe a short internal-path
rebuild. Copyright line on that page: 2025.

**The lifetime — `production` as a parameter, and the live network is
not overriding it.** The Tor parameter spec still lists
`hs_intro_min_lifetime` and `hs_intro_max_lifetime` as the seconds a
service should keep an introduction point, actual value picked at random
between them, defaults 18 hours and 24 hours. C-Tor `main`, file
`src/core/or/or.h`, compiles the same bounds:
`INTRO_POINT_LIFETIME_MIN_SECONDS (18*60*60)` and
`INTRO_POINT_LIFETIME_MAX_SECONDS (24*60*60)`. `hs_service.c` sets
`time_to_expire` to a random draw between the consensus values of those
parameters, and expires the introduction point on that clock or on
INTRODUCE2 count. The 15 Dec 2026 22:00 UTC consensus `params` line does
not set either lifetime parameter. The only `hs_` token on that line is
`hs_service_max_rdv_failures=1`. Absent a consensus override, the
compiled defaults apply.

**The leak — `research`, on a path the authors pinned.** The paper's
adversary knows the onion address, sends ordinary introduction requests,
and observes one relay at a time. Introduction circuits stay fixed for
18–24 h, so repeated observations of a path that does not change can
walk the four hops back to the host. Across nine end-to-end runs on the
live network, against a self-operated service carrying other users'
traffic, every run reconstructed the path. All 36 stages converged. A
complete reconstruction took a median of 260 iterations, range 101–770.

The time is a model, not a stopwatch against a stranger's path. The
authors pinned the introduction circuit to four public relays they
operate, active 69–126 days, and say that stand-in substitutes for
visibility an adversary would otherwise need from a relay's ISP or from
compromising the relay. The experiments give no measured visibility
time. With that time set to zero, the median reconstruction is 2.24 h
and the slowest is 6.63 h. The abstract's 2.2 h is that zero-visibility
figure, rounded. The median run still finishes inside 18 h if each hop's
visibility takes up to 3.94 h. Across runs that break-even is 2.84–4.28 h
per relay. At 4 h per relay, five of the nine runs exceed 18 h. For the
median run, obtaining visibility is about 64% of the modeled time at 1 h
per relay and about 88% at 4 h. The authors do not establish how
convergence behaves at the highest relay weights. The paper prints no
dollar price.

**The mitigation — proposed, not in the tree checked.** Keep the
introduction point. Rebuild only the internal path about every 10
minutes. The descriptor names the introduction point, not the relays
behind it, so the address does not have to change. The paper states,
rather than establishes, that a path used for about 10 minutes does not
give enough time to reconstruct it, and says the mitigation protects the
service only if rendezvous circuits of that length resist the same class
of intersection. C-Tor `main`'s `hs_service.c` has no 10-minute
introduction-circuit rebuild. The word "rebuild" in that file is a
descriptor rebuild. The Tor blog index fetched 16 Dec 2026 does not list
an Arti release after 2.8.0 (3 Nov 2026), and that post does not mention
introduction-circuit lifetime. Arti's source was not read.

**As a body that cannot be found — `theory`.** The name that ships uses
the lifetime the paper attacks. Nothing fetched this run ships the
10-minute internal rebuild.

## How it serves the organism

A stable address lets clients find the body after a host moves, without
publishing an IP. Onionbalance is the production form of one name across
several backends. That is availability of the name, not secrecy of the
place.

## How it fails

Duration is the failure, not a second password and not a cover file. The
introduction circuit that makes the address stable is the path an
observer walks. The unmeasured step is getting a seat at each hop. The
paper's 2.24 h does not apply until that seat is free. A service whose
path the attacker did not pin has no published reconstruction here. The
address itself is public. Hiding the IP does not hide the name, and a
client that must keep finding the same address is the reason the circuit
is left up.

What would have to be true: either sequential packet-header visibility
at each hop is obtained inside the remaining 18–24 h, against a path the
attacker did not choose — not shown, and at 4 h per relay five of nine
modeled runs miss the 18 h floor — or the service rebuilds the internal
path on a ~10 minute cycle while keeping the introduction point, and a
path of that length resists the same intersection. The second is a
proposal. It is not in C-Tor `main` as of 16 Dec 2026.

## Related

[location-hiding](location-hiding.md) · [tor-onion-services](tor-onion-services.md) · [approaches-covert](approaches-covert.md) · [nym](nym.md)

## Sources

- Nicolas Constantinides and Mahdi Rahimi, "The Cost of Stability: Deanonymizing Onion Services Long-Lived Introduction Circuits" (submitted 27 Sep 2026) — <https://arxiv.org/abs/2609.33831>
- HTML of the same paper — <https://arxiv.org/html/2609.33831v1>
- Tor parameter spec, `hs_intro_min_lifetime` / `hs_intro_max_lifetime` — <https://spec.torproject.org/param-spec.html>
- C-Tor `main` `src/core/or/or.h` (compiled 18 h / 24 h bounds) — <https://gitlab.torproject.org/api/v4/projects/tpo%2Fcore%2Ftor/repository/files/src%2Fcore%2For%2For.h/raw?ref=main>
- C-Tor `main` `src/feature/hs/hs_service.c` (expiry clock; no 10-minute rebuild) — <https://gitlab.torproject.org/api/v4/projects/tpo%2Fcore%2Ftor/repository/files/src%2Ffeature%2Fhs%2Fhs_service.c/raw?ref=main>
- Consensus `params`, 15 Dec 2026 22:00 UTC (lifetime parameters unset) — <https://collector.torproject.org/recent/relay-descriptors/consensuses/2026-12-15-22-00-00-consensus>
- Onionbalance overview — <https://onionservices.torproject.org/apps/base/onionbalance/>
- Arti 2.8.0 release (3 Nov 2026) — <https://blog.torproject.org/arti_2_8_0_released/>
