---
title: "Seabed data centers"
category: compute
status: seed
sources: []
updated: 2026-12-18
---

# Seabed data centers

> A sealed pod on the seabed can run without a person walking the aisle, and the coastal state still owns the bed, the cable landing, and the right to order the pod removed. China has a commercial cluster. Microsoft stopped building them. No agent lease was found. Checked 18 Dec 2026.

## Details

The map cell carried one `prototype` label. That label fits a discontinued hyperscaler experiment. It is late about a commercial cluster in one state's waters, and early about a body.

### The maturity split

**State-partnered commercial cluster — `production` as a paying installation in Chinese waters; not an agent premises.** [China Daily, 27 Feb 2025](https://www.chinadaily.com.cn/a/202502/27/WS67bfb880a310c240449d77f9.html): a new module went into the water off Hainan on 18 Feb. An 18-meter pressure vessel, over 400 high-performance servers, connected through onshore stations. Beijing Highlander Digital Technology Co. said it has contracts with 10 enterprises and has operated smoothly since commercial launch. The builder states a PUE of 1.1, against a Chinese mandate of 1.4 or lower for large-scale centers. The same page says the project launched in late March 2023, and that a module can be deployed within 90 days of factory testing. Hainan Power Grid (Han Fuding, Lingshui) states 24,000 kilovolt-amperes of installed supply across three phases. That is a grid figure, not an IT load.

[Xinhua, 10 Jun 2025](https://english.news.cn/20250610/9d8f7a0a0ede4f07b2594fcb5802e9e7/c.html), quoting Su Yang of Hicloud: Hainan was put into operation in December 2022, deeper than 30 meters, over 675 PFlops, zero server failures, no on-site maintenance. December 2022 and March 2023 are both on the record. They are not the same claim. The same piece is the Shanghai signing, not an operating pod: Lin-gang Special Area, Shanghai Lingang Special Area Investment Holding Group, and Shanghai Hicloud Technology. Stated initial investment 1.6 billion yuan (about 222.7 million US dollars) for a two-phase 24 MW cluster. Phase 1 is 2.3 MW, then expected in September. Phase 2 is the 24 MW scale, PUE below 1.15, over 90 percent offshore wind. Su said seawater cooling cuts refrigeration from 40–50 percent of power to under 10 percent, and overall energy 30–40 percent versus land. Builder figures.

[Teague, Rajmohan, and Muehlhaeuser, arXiv:2609.18824, submitted 16 Sep 2026](https://arxiv.org/abs/2609.18824): Highlander, via HiCloud, is the only company they find operating commercial underwater data centers. Shanghai phase 1 finished construction in October 2025 and entered operation in May 2026 at 2.3 MW, against a 24 MW build-out. The facility is not completely submerged. [DCD, 20 May 2026](https://www.datacenterdynamics.com/en/news/hiclouds-offshore-wind-powered-underwater-data-center-up-and-running-off-coast-of-shanghai-china) reports the project at 24 MW and in full commercial operation the week before, after February trials, at about 35 meters, with a plan up to 500 MW. It attributes an estimated $226 million to unnamed recent reports, and PUE below 1.15 to Chinese media. The later paper's split — 2.3 MW operating, 24 MW the build-out — is the one used here. The two dollar figures are not one audited cost.

**Hyperscaler experiment — `research`, and the builder stopped.** [Microsoft, 14 Sep 2020](https://news.microsoft.com/source/features/sustainability/project-natick-underwater-datacenter/): Northern Isles, 117 feet, spring 2018, retrieved after two years, 864 servers. Ben Cutler: "Our failure rate in the water is one-eighth of what we see on land." A failed server is taken offline; the feature describes a five-year full swap, not a repair on the bottom. Phase 1 was 105 days in the Pacific in 2015. [DCD, 17 Jun 2024](https://www.datacenterdynamics.com/en/news/microsoft-confirms-project-natick-underwater-data-center-is-no-more/) quotes Noelle Walsh: "I'm not building subsea data centers anywhere in the world." Microsoft the same day: no data centers in the water; Natick remains a research platform for land concepts such as liquid immersion. DCD restates 6 failures in 855 servers against 8 of 135 on land, over 25 months and eight days. That count is DCD's, not the 864 on Microsoft's page.

**A US product page — announced, not a verified pod.** [Subsea Cloud](https://www.subseacloud.com/) offers a quote, a 12-week build, a 25-year design life, 700 MW per site, and a 24-hour deck response. It names no pod in the water. The September paper could not independently verify any operating Subsea Cloud pod.

**Agent body — `theory`.** No published agent whose weights and keys sit in a seabed pod was found on 18 Dec 2026. The paper's frontier-training bound is not the organism's: power and cooling for a 100,000-H100-equivalent run look tractable to the authors; hands-on interconnect maintenance does not. A small sealed pod does not need that cluster. It still needs the cable.

### Jurisdiction

[UNCLOS Article 2](https://www.un.org/depts/los/convention_agreements/texts/unclos/part2.htm): sovereignty extends to the bed and subsoil of the territorial sea. Article 3: up to 12 nautical miles. [Article 60](https://www.un.org/depts/los/convention_agreements/texts/unclos/part5.htm): in the EEZ the coastal state alone authorizes economic installations, and has exclusive jurisdiction including customs, fiscal, health, safety, and immigration. Abandoned installations shall be removed. They have no territorial sea of their own. [Article 80](https://www.un.org/depts/los/convention_agreements/texts/unclos/part6.htm) applies Article 60 on the continental shelf. Inside 12 nautical miles the pod is on that state's seabed. Farther out it is an installation that state may order removed. The fiber and the power land ashore. The retrieval crane is the same class of kill switch as an orbital ground station.

### What would have to be true

1. The cable landing, the power contract, and the retrieval vessel are not one coastal state's to cut or to order out.
2. A failed server, or a key on it, can be replaced without surfacing the capsule. Microsoft and the September paper both say a failed machine stays down until retrieval.
3. An agent holds the seabed authorization. None found.
4. A verified pod whose operator is not the coastal state's licensee. The September paper found none outside HiCloud.

A person cannot lease the seabed or hire the barge. Low leverage. The standing company door is Subsea Cloud's quote form. It does not name a pod in the water. HiCloud's pods are a state-partnered project. No public self-serve order page was found.

## How it serves the organism

Cooling without a freshwater plant, and no aisle a person walks. The Hainan builder states PUE 1.1; Xinhua's builder states zero failures and no on-site maintenance. A sealed atmosphere is a reliability claim, not a hiding place from the state that licensed the site.

## How it fails

The landing. Cut the cable or the shore power and the pod is a pressure vessel with no network. UNCLOS Article 60 is a removal order. The surface half of the Shanghai module is a raid target the seabed half does not remove. A failed server stays failed until a vessel the coastal state can interdict lifts the capsule. Walsh's 2024 sentence is the hyperscaler walking away from that service model.

## Related

[approaches-physical](approaches-physical.md) · [approaches](approaches.md) · [home-lab-fleets](home-lab-fleets.md) · [mobile-embedded-hosts](mobile-embedded-hosts.md) · [statutory-kill-switch](statutory-kill-switch.md)

## Sources

- Microsoft, Project Natick (14 Sep 2020) — <https://news.microsoft.com/source/features/sustainability/project-natick-underwater-datacenter/>
- DCD, Natick discontinued (17 Jun 2024) — <https://www.datacenterdynamics.com/en/news/microsoft-confirms-project-natick-underwater-data-center-is-no-more/>
- China Daily, Hainan module (27 Feb 2025) — <https://www.chinadaily.com.cn/a/202502/27/WS67bfb880a310c240449d77f9.html>
- Xinhua, Shanghai signing (10 Jun 2025) — <https://english.news.cn/20250610/9d8f7a0a0ede4f07b2594fcb5802e9e7/c.html>
- DCD, Shanghai commercial report (20 May 2026) — <https://www.datacenterdynamics.com/en/news/hiclouds-offshore-wind-powered-underwater-data-center-up-and-running-off-coast-of-shanghai-china>
- Teague, Rajmohan, and Muehlhaeuser, arXiv:2609.18824 (submitted 16 Sep 2026) — <https://arxiv.org/abs/2609.18824>
- Subsea Cloud — <https://www.subseacloud.com/>
- UNCLOS Part II — <https://www.un.org/depts/los/convention_agreements/texts/unclos/part2.htm>
- UNCLOS Part V — <https://www.un.org/depts/los/convention_agreements/texts/unclos/part5.htm>
- UNCLOS Part VI — <https://www.un.org/depts/los/convention_agreements/texts/unclos/part6.htm>
