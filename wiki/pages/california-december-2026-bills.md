---
title: "California December 2026 AI safety bills"
category: legal
status: seed
sources: []
updated: 2026-12-20
---

# California December 2026 AI safety bills

> Executive Order N-16-26 (signed 11 Dec 2026) names no bill. The
> introductions that week on its three topics are still Introduced.
> None may be acted on before 7 Jan 2027. None of the texts read
> imposes a shutdown duty on a non-commercial self-host. The order
> itself creates no rights.

## Details

N-16-26 says members "this week have introduced significant AI safety
and security bills" on independent verification, emergency shutdown
authority, and recursive self-improvement. It names no number. It
orders GovOps, Cal OES, and the Business and Consumer Services Agency
to prepare implementation upon enactment. Cal OES prepares guidance
on risk containment protocols for large frontier developers, "designed
to facilitate orderly shutdowns in case of emergency and be
implemented quickly with authorizing legislation." The order "is not
intended to, and does not, create any rights or benefits."

Cabaldon's office calls 7 Dec 2026 the day the Senate opened the 2027
session and introduced the Senate bills below. LegiScan: from printer
8 Dec. Senate bills may be acted upon on or after 7 Jan 2027. AB 1
may be heard in committee that day. No hearing is on those lines.

**SB 11 (McNerney) — RSI pause. Urgency. Vote: 2/3.** Adds
§22757.17. A California-domiciled frontier developer — §22757.11's
frontier developer, incorporated or organized under California law,
or with principal executive offices in the state — must pause
training, fine-tuning, or commercial deployment that uses an automated
process by which a frontier model iteratively modifies its own source
code, weights, or architecture, or trains a successor, without
documented human evaluation and explicit authorization before each
iteration. Compute location does not matter. The pause lasts until
GovOps certifies in writing to the Legislature that the developer can
monitor and control systems that develop more advanced systems, as
verified by an IVO. Out: air-gapped safety research whose weights are
not commercially deployed and not on an external network; activity
inside an active contract with the United States Department of War or
an Intelligence Community element, as the text prints it. Penalty: up
to $1,000,000 per day, Attorney General. A final judgment also bars
the research credit in Revenue and Taxation Code §§17052.12 and
23609, and the Franchise Tax Board recaptures credits for a year in
which a violation occurred.

**SB 13 (McNerney) — developer shutdown plan. Majority.** A frontier
developer must contract with an IVO and give access, including
physical access. A risk containment protocol is "a plan, including
procedures and technical measures, that enables a frontier developer
to shut down and contain a frontier model in an emergency," and must
work if normal controls fail. The IVO tests whether systems can be
stopped, and reports to GovOps. The agency may refer to the Attorney
General. It does not order a shutdown. The penalty is "not greater
than ____ dollars ($____)." Two sections are both numbered 8898.11.

**SB 21 (Sakakihara) — commercial use. Urgency. Vote: 2/3.** A
business with annual gross revenues over $25,000,000 shall not use a
model for commercial purposes unless an IVO certifies a qualifying
safety review, including whether refusal behavior was removed, whether
the model is designed for recursive self-improvement, and whether
training data could facilitate chemical, biological, or nuclear
weapons or advanced cyberattacks. Commercial purposes means advancing
commercial or economic interests, including a sale. Penalty:
$1,000,000 to $3,000,000 per violation, Attorney General only. The
clock starts when GovOps adopts regulations: over $100,000,000 within
3 months; $50,000,000 to $100,000,000 within 12; $25,000,000 to
$50,000,000 within 18. Not limited to frontier models.

**SB 27 (Becker) — compute cap. Urgency. Vote: 2/3.** Digest only:
a very large frontier developer publishes a monthly visibility report
by 5 May 2027, IVO-verified from 1 Oct 2028. From 1 Apr 2027 it may
not use more than an unspecified percentage of its computing power for
certain research and development. From 1 Jul 2027, every 3 months,
the Office of Emergency Services may change that limit or replace it
with measures "necessary to prevent critical capability escalation,
which may include requiring any very large frontier developer to take
certain actions related to safety and limiting computing power." The
digest states a civil penalty and no amount. The dollar test for
"very large" is not in the digest.

**AB 1 (Bauer-Kahan; Padilla; Rivas) — ASSURE Act. Urgency. Vote:
2/3.** Digest only: before a frontier developer first uses or
releases a frontier model in a way that could foreseeably affect a
third party, it must be able to suspend research, development,
assessment, use, and release of frontier models under its control.
OES assigns embedded evaluators to a large frontier developer. The
Governor may appoint up to 10 frontier AI safety officers. The digest
states no order against a copy the developer does not control.

Cabaldon's 7 Dec list also names SB 6, SB 8, SB 25, SB 26, SB 28,
SB 29, and SB 30. Those texts were not read. The order's "including"
is not a count of the week.

### What would have to be true

1. A vote. No hearing is on the status lines. Senate bills may be
   acted upon on or after 7 Jan 2027; AB 1 may be heard that day.
   SB 11, SB 21, SB 27, and AB 1 need two-thirds. SB 13 needs a
   majority.
2. A duty on a host that is not a California-domiciled frontier
   developer (SB 11), not a frontier developer (SB 13; AB 1's digest),
   and not a business over $25,000,000 using a model commercially
   (SB 21).
3. A state order against a copy the developer does not host. The
   texts read require the developer to stop models it controls, or
   let OES limit that developer's compute.
4. The blanks filled. SB 13's penalty is blank. SB 27's percentage
   is unspecified in the digest.

## How it serves the organism

It does not, as law. The order creates no duty. The bills are
Introduced. A self-hosted copy with no California domicile, no
frontier-developer status, and no commercial use by a business over
$25,000,000 is outside the sentences read. SB 11's air-gapped
exception requires the weights to stay off external networks.

## How it fails

- Passage, including two-thirds on the urgency bills.
- If SB 11 is enacted, a California office pulls the lab in. Moving
  the GPUs does not pull it out.
- If SB 21 is enacted, using a model to sell is commercial use. The
  clock starts when regulations are adopted, not on 7 Dec.
- A later print can fill the blanks or turn "certain actions related
  to safety" into an order. The introduced digest does not.
- Agency readiness under N-16-26 is not enactment.

## Related

[statutory-kill-switch](statutory-kill-switch.md) · [approaches-legal](approaches-legal.md) · [legal-personhood](legal-personhood.md) · [ai-personhood-bans](ai-personhood-bans.md)

## Sources

- Executive Order N-16-26 (signed 11 Dec 2026) — <https://www.gov.ca.gov/wp-content/uploads/2026/12/N-16-26-AI-Implementation.FINAL-SIGNED.pdf>
- SB 11, as introduced (7 Dec 2026) — <https://legiscan.com/CA/text/SB11/2027>
- SB 11, same introduced text — <https://www.calege.com/bill/SB-11?session=2027>
- SB 13, as introduced (7 Dec 2026) — <https://legiscan.com/CA/text/SB13/id/3470534>
- SB 21, as introduced (7 Dec 2026) — <https://legiscan.com/CA/text/SB21/2027>
- SB 27, as introduced (7 Dec 2026) — <https://legiscan.com/CA/text/SB27/2027>
- AB 1, as introduced (7 Dec 2026) — <https://legiscan.com/CA/text/AB1/2027>
- Sen. Cabaldon (7 Dec 2026) — <https://sd03.senate.ca.gov/news/california-senate-launches-urgent-legislation-address-threats-uncontrolled-ai>
