# Orchestration and cloud services: Roadmap

<sub>Layer 12 · Orchestration and cloud services · ~11 min read · Last verified: 2026-12-23</sub>

## ⚡ The Executive Take

- **NVIDIA's software roadmap is now open by default:** Mission Control (2025), [DSX OS](../../glossary.md#dsx-os) (GTC Taipei, 2026), [Dynamo](../../glossary.md#dynamo) 1.0 (March 2026) and an Apache-licensed Run:ai (October 2026) [[S12005]](../../sources/bibliography.md#s12005)[[S12513]](../../sources/bibliography.md#s12513)[[S90066]](../../sources/bibliography.md#s90066)[[S12510]](../../sources/bibliography.md#s12510).
- **The demand roadmap is set by [hyperscaler](../../glossary.md#hyperscaler) capex.** Alphabet, Amazon and Meta raised 2026 guides from ~$505B to ~$560B (midpoints; Meta narrowed to $135–145B in October); Microsoft adds ~$170–175B 🟡 [[S460]](../../sources/bibliography.md#s460)[[S461]](../../sources/bibliography.md#s461)[[S462]](../../sources/bibliography.md#s462)[[S12518]](../../sources/bibliography.md#s12518)[[S12519]](../../sources/bibliography.md#s12519)[[S91094]](../../sources/bibliography.md#s91094). Amazon expects to spend "meaningfully more" in 2027 [[S91104]](../../sources/bibliography.md#s91104), but TrendForce cut its 2027 AI-server growth forecast from 36% to 28–29% on 2026-12-23 🟡 [[S92234]](../../sources/bibliography.md#s92234).
- **[Neoclouds](../../glossary.md#neocloud) are building ahead of revenue:** CoreWeave targets >1.85 GW live by end-2026 against ~4.2 GW contracted. Nebius expects ~5 GW contracted by end-2026, with 0.8–1 GW connected [[S12500]](../../sources/bibliography.md#s12500)[[S12010]](../../sources/bibliography.md#s12010)[[S12503]](../../sources/bibliography.md#s12503).
- **Backlog is the bridge:** CoreWeave's [revenue backlog](../../glossary.md#revenue-backlog) rose 4.4× in 15 months to $132.5B (September 2026), about 10× its 2026 revenue guide [[S92252]](../../sources/bibliography.md#s92252)[[S92250]](../../sources/bibliography.md#s92250).
- **Capital is the next product:** NVIDIA's August 2026 financing platforms with Apollo, BlackRock, Blackstone, Brookfield, Goldman Sachs and KKR aim to mobilize >$500B of third-party capital, but they are MOUs subject to final agreements 🟡 [[S12528]](../../sources/bibliography.md#s12528). **Ownership is the one after:** since 2026-12-10, regional clouds can only rent Vera Rubin, on systems NVIDIA keeps owning [[S92017]](../../sources/bibliography.md#s92017).
- **[Q7 · Roadmap & what changes the picture]** Three things would change the picture: a hyperscaler capex pause, a renewed GPU-rental price collapse, or credit stress at leveraged neoclouds. CoreWeave's guided Q3 2026 interest is ~25% of the $3.66B revenue it reported [[S12502]](../../sources/bibliography.md#s12502)[[S92252]](../../sources/bibliography.md#s92252).

![Line chart of 2026 capex guidance midpoints: Alphabet rose from $180B (Feb 2026) to $185B (Apr) and $200B (Jul); Amazon from about $200B to about $220B; Meta from $125B (Jan) to about $137.5B (Jul); Microsoft's calendar-2026 figure was about $175B in July and about $170B in October. Combined, the big three rose from about $505B to $560B and the big four total about $730B; other tallies on different bases reach $803-828B.](../../assets/charts/12-hyperscaler-capex-guidance-drift.svg)

## The 2024–2028 roadmap

```mermaid
gantt
    title Orchestration and cloud roadmap 2024-2028 (🟢 confirmed · 🟡 reported · 🔴 speculative)
    dateFormat YYYY-MM
    axisFormat %Y
    tickInterval 12month
    section NVIDIA software
    Run:ai acquired and integrated 🟢      :2024-04, 2025-03
    Mission Control 🟢                     :2025-03, 2028-12
    KAI Scheduler open source 🟢           :2025-04, 2028-12
    DGX Cloud Lepton marketplace 🟢        :2025-05, 2028-12
    Slurm under NVIDIA (SchedMD) 🟢        :2025-12, 2028-12
    Dynamo 1.0 🟢                          :2026-03, 2028-12
    DSX OS 🟢                              :2026-06, 2028-12
    Run:ai fully open source 🟢            :2026-10, 2028-12
    section NVIDIA capital
    CoreWeave backstop to 2032 🟢          :2025-09, 2028-12
    Financing platforms (MOU) 🟡           :2026-08, 2028-12
    Vera Rubin rentals, regional clouds 🟢 :2026-12, 2028-12
    section Neoclouds
    CoreWeave to 1.85 GW live 🟢           :2026-01, 2026-12
    CoreWeave above 5 GW by 2030 🟡        :2026-01, 2028-12
    Nebius 5 GW contracted 🟡              :2026-06, 2028-12
    Crusoe 4.9 GW contracted 🟡            :2026-01, 2028-12
    Fluidstack sites for Anthropic 🟡      :2026-01, 2028-06
    section Hyperscalers
    Trainium3 UltraServers 🟢              :2025-12, 2027-12
    Trainium4 with NVLink Fusion 🟢        :2027-07, 2028-12
    Ironwood TPU and external TPU sales 🟡 :2025-11, 2028-06
    Maia 200 🟢                            :2026-01, 2027-06
    Maia 300 multi-GW 🟡                   :2027-01, 2028-12
```

<sub>Bars show availability or build windows; open-ended items run to the chart edge. AWS now targets Trainium4 for H2 2027 [[S91077]](../../sources/bibliography.md#s91077). Sources per row in the table below; bars not in it: Run:ai [[S476]](../../sources/bibliography.md#s476), SchedMD/Slurm [[S12000]](../../sources/bibliography.md#s12000), Trainium3 UltraServers [[S90035]](../../sources/bibliography.md#s90035).</sub>

| Item | Window | Status | Confidence | Source |
|---|---|---|---|---|
| NVIDIA Mission Control (ops for AI factories) | 2025 → | shipping; v2.5 adds Run:ai-managed Kubernetes recovery | 🟢 | [[S12005]](../../sources/bibliography.md#s12005)[[S12006]](../../sources/bibliography.md#s12006) |
| DGX Cloud Lepton | 2025 → | marketplace; early-access language removed Jan 2026 | 🟢 / 🟡 | [[S598]](../../sources/bibliography.md#s598)[[S12529]](../../sources/bibliography.md#s12529) |
| DSX OS (KAI, Run:ai, NVCF, Grove, Dynamo…) | 2026 → | announced at GTC Taipei | 🟢 | [[S12513]](../../sources/bibliography.md#s12513)[[S12514]](../../sources/bibliography.md#s12514) |
| Run:ai full platform open source | 2026-10 → | released; 8 partners integrating | 🟢 | [[S12510]](../../sources/bibliography.md#s12510)[[S12512]](../../sources/bibliography.md#s12512) |
| AI compute financing platforms (>$500B target) | 2026-08 → | MOUs, subject to final agreements; a first deal (~$17B for Anthropic) is in talks | 🟡 | [[S12528]](../../sources/bibliography.md#s12528)[[S92048]](../../sources/bibliography.md#s92048) |
| Vera Rubin as NVIDIA-owned rentals for regional clouds | 2026-12-10 → | in effect; "regional" undefined, revenue split reported but not final | 🟢 / 🔴 (scope) | [[S92017]](../../sources/bibliography.md#s92017)[[S92052]](../../sources/bibliography.md#s92052)[[S92053]](../../sources/bibliography.md#s92053) |
| CoreWeave >1.85 GW active; >5 GW by 2030 | 2026 / 2030 | guidance / plan | 🟢 / 🟡 | [[S12500]](../../sources/bibliography.md#s12500)[[S472]](../../sources/bibliography.md#s472) |
| Nebius ~5 GW contracted, 0.8–1 GW connected by end-2026 | 2026 → 2029 | guidance | 🟡 | [[S12503]](../../sources/bibliography.md#s12503) |
| Crusoe ~4.9 GW contracted, ~0.2 GW energized | 2026 → | secondary data | 🟡 | [[S12013]](../../sources/bibliography.md#s12013) |
| Anthropic $50B US data centers with Fluidstack | 2026 → | announced | 🟢 | [[S12524]](../../sources/bibliography.md#s12524) |
| Trainium4 (NVLink Fusion support) | H2 2027 (AWS target, set 2026-12-01) | announced; 10× Trainium3 compute targeted, per-chip vs per-rack not stated | 🟢 | [[S90034]](../../sources/bibliography.md#s90034)[[S91077]](../../sources/bibliography.md#s91077) |
| AWS P7-VeraRubin (72 GPUs) and P7-Rubin (8 GPUs) instances | 2026-12 → | generally available; ~2M more NVIDIA GPUs planned with AWS over 2027–2028 | 🟢 | [[S91079]](../../sources/bibliography.md#s91079)[[S91080]](../../sources/bibliography.md#s91080) |
| Trainium sold outside AWS | late 2027 → | intent stated; complete systems first | 🟢 / 🟡 | [[S91082]](../../sources/bibliography.md#s91082)[[S91083]](../../sources/bibliography.md#s91083) |
| Maia 300; multi-GW Maia from 2027 | 2027 → | announced / reported | 🟡 | [[S90046]](../../sources/bibliography.md#s90046)[[S90045]](../../sources/bibliography.md#s90045) |

> [!TIP]
> **Worked example — how much of hyperscaler capex can reach NVIDIA.** NVIDIA's CEO put a 1 GW AI factory at ~$50–60B all-in, with ~$35B of NVIDIA content (58–70%) [[S398]](../../sources/bibliography.md#s398). Apply that ratio to the big four's ~$730B of 2026 guidance (repo sum of latest midpoints 🟡) [[S12518]](../../sources/bibliography.md#s12518)[[S12519]](../../sources/bibliography.md#s12519)[[S91094]](../../sources/bibliography.md#s91094). The upper bound is ~$420–510B of NVIDIA-addressable spend. That compares with ~$520B a year at NVIDIA's $130B Q4 FY2027 guide [[S91001]](../../sources/bibliography.md#s91001), so even the big four's upper bound now sits below NVIDIA's run rate; non-hyperscale buyers took ~44% of Q3 FY2027 Data Center revenue [[S91002]](../../sources/bibliography.md#s91002). It is only an upper bound: hyperscaler capex also buys land, buildings, CPUs and their own TPUs, Trainium and Maia 🔴.

## Capacity and backlog progression

![Line chart of hyperscaler capital expenditure 2022–2026: Alphabet, Amazon and Meta together rise from $127B in 2022 to about $505B in their first 2026 guides (Amazon ~$200B, Alphabet ~$180B midpoint, Meta ~$125B midpoint), since raised to about $560B by October 2026; Microsoft reached $65B in FY2025 and Oracle guided about $50B for FY2026.](../../assets/charts/18-hyperscaler-capex-trend.svg)

These February guides (~$505B for the big three) have since risen to ~$560B; Alphabet moved to $195–205B in July and expects 2027 capex to rise again 🟡 [[S12518]](../../sources/bibliography.md#s12518), Meta narrowed to $135–145B in October, and Amazon kept ~$220B with "meaningfully more" in 2027 [[S91094]](../../sources/bibliography.md#s91094)[[S91104]](../../sources/bibliography.md#s91104). Oracle now guides $90–95B for FY2027, ~$70B of it net cash [[S92231]](../../sources/bibliography.md#s92231). Outside forecasts of 2027 capex range from ~$1.2T to ~$1.6T 🟡 [[S92235]](../../sources/bibliography.md#s92235)[[S92236]](../../sources/bibliography.md#s92236).

![Bar chart of CoreWeave's revenue backlog: about $30.1B at June 2025 (derived from the reported 246% growth), $55.6B at September 2025, $66.8B at December 2025, $104.2B at June 2026 and $132.5B at September 2026; the latest backlog equals about 10 years of its 2026 revenue guidance of $13.0-13.3B. Customers include OpenAI, Meta and Microsoft.](../../assets/charts/12-coreweave-backlog-growth.svg)

> [!TIP]
> **Worked example — turning backlog into power and capex.** CoreWeave's 2026 revenue guide is $13.0–13.3B [[S92250]](../../sources/bibliography.md#s92250), with ~0.85 GW live at the start of the year and >1.85 GW at the end [[S12500]](../../sources/bibliography.md#s12500)[[S12012]](../../sources/bibliography.md#s12012). On the ~1.35 GW average, that is roughly $9.7B of revenue per live GW-year (repo arithmetic 🔴). Serving a $132.5B backlog at that rate needs ~13.6 GW-years of live capacity: about 2.7 GW running for five years, more than the 1.85 GW targeted for end-2026. At ~$50–60B per GW all-in, each extra GW costs more than CoreWeave's entire $37–39B 2026 capex budget [[S398]](../../sources/bibliography.md#s398)[[S92250]](../../sources/bibliography.md#s92250). The backlog converts to revenue only as fast as financing allows.

<details>
<summary>🔧 Under the hood: reading neocloud capacity disclosures</summary>

**Active** (or connected) power is energized and billing. **Contracted** power is signed with a landlord or utility for future delivery. Backlog is signed customer revenue not yet recognized. The three move at different speeds: CoreWeave had ~3.1 GW contracted and >850 MW active at end-2025, then ~3.7 GW contracted and ~1.5 GW active by June 2026 [[S12012]](../../sources/bibliography.md#s12012)[[S12501]](../../sources/bibliography.md#s12501). A widening contracted-to-active gap is the build-out still to be financed. Watch the ratio of backlog to contracted GW: a falling ratio means capacity is being built ahead of customers. See [contracted vs active power](../../glossary.md#contracted-power).

</details>

## [Q7 · Roadmap & what changes the picture]

**[Q7 · Roadmap & what changes the picture]** NVIDIA's own layer-12 roadmap (open software, a marketplace, financing vehicles) is low-risk, except for rentals, which put GPU ownership and [utilization](the-utilization-problem.md) risk on NVIDIA itself; most of the risk sits with its buyers. Signals to watch:

- **Capex pause.** Microsoft already trimmed its calendar-2026 figure from ~$175B to ~$170B because third-party capacity arrived late 🟡 [[S12518]](../../sources/bibliography.md#s12518)[[S12519]](../../sources/bibliography.md#s12519). A guide cut by two of the big four for 2027 would hit neocloud rentals first, because hyperscalers use them as overflow [[S12526]](../../sources/bibliography.md#s12526); Microsoft already plans to use fewer neoclouds 🟡 [[S91093]](../../sources/bibliography.md#s91093).
- **GPU-rental price collapse.** H100 rentals fell from ~$8 (2023) to below $2 on marketplaces (late 2024), then rebounded 38% to $2.35 by March 2026 [[S393]](../../sources/bibliography.md#s393)[[S12516]](../../sources/bibliography.md#s12516). December 2026 readings disagree: Silicon Data's H100 index is $3.19 and rising, Ornn's executed trades are $2.79 and falling 🟡 [[S92077]](../../sources/bibliography.md#s92077)[[S92078]](../../sources/bibliography.md#s92078). A fall back below the $1.70 low as Rubin ramps would cut the collateral value behind [GPU-backed loans](../../glossary.md#gpu-backed-loan) (see [value chain](value-chain-and-corp-dev.md)).
- **Neocloud credit stress.** CoreWeave's net interest was $640M in Q2 2026 on $35.1B of debt, and it guided $860–940M for Q3 [[S12501]](../../sources/bibliography.md#s12501)[[S12502]](../../sources/bibliography.md#s12502). Q3 revenue was $3.66B with a $709M net loss [[S92252]](../../sources/bibliography.md#s92252), and in December it raised $3B of equity and a $4.3B loan [[S92250]](../../sources/bibliography.md#s92250)[[S92251]](../../sources/bibliography.md#s92251). Its unsecured spread widened by 557 bp in three months, against 18 bp for large clouds 🟡 [[S92257]](../../sources/bibliography.md#s92257). Nscale paused its Monarch campus [[S92254]](../../sources/bibliography.md#s92254), and Bloomberg Intelligence cut its 2027–2030 neocloud capex forecast by ~40% to $754.8B 🟡 [[S92237]](../../sources/bibliography.md#s92237).
- **Hyperscaler silicon ramps.** Maia 300 (2027), Trainium4 (H2 2027 target), Trainium sales outside AWS (from late 2027) and external TPU sales shift demand without touching NVIDIA's layer-12 levers [[S90046]](../../sources/bibliography.md#s90046)[[S90034]](../../sources/bibliography.md#s90034)[[S91077]](../../sources/bibliography.md#s91077)[[S91082]](../../sources/bibliography.md#s91082)[[S90027]](../../sources/bibliography.md#s90027).
- **Vera Rubin rentals scale or stay small.** Huang said on 2026-12-22 that rentals could become one of NVIDIA's largest recurring-revenue businesses, without a target [[S92053]](../../sources/bibliography.md#s92053). Watch who counts as "regional", the final revenue split (reported: ~$5 per GPU-hour to NVIDIA first, ~$3 to the cloud next 🟡 [[S92036]](../../sources/bibliography.md#s92036)) and who carries idle hours.
- **Financing platforms close or stall.** If the >$500B MOUs become signed funds, neocloud cost of capital falls; if not, the [circular-financing](../../glossary.md#circular-financing) critique sharpens [[S12528]](../../sources/bibliography.md#s12528). Anthropic is reportedly in talks to borrow ~$17B under the framework, with NVIDIA covering up to 25% of losses 🟡 [[S92048]](../../sources/bibliography.md#s92048)[[S92073]](../../sources/bibliography.md#s92073). Private credit is already moving: Apollo and Goldman Sachs priced ~$44B of notes funding Vera Rubin GPUs for SpaceX, the largest GPU financing to date [[S91099]](../../sources/bibliography.md#s91099).

> [!TIP]
> **Worked example — interest coverage as an early-warning gauge.** CoreWeave guided Q3 2026 interest expense of $860–940M [[S12502]](../../sources/bibliography.md#s12502). On the $3.66B of revenue it then reported [[S92252]](../../sources/bibliography.md#s92252), that is ~23–26%, about the same as Q2 (~25%, $640M on $2.58B) [[S12501]](../../sources/bibliography.md#s12501)[[S12500]](../../sources/bibliography.md#s12500). If a 20% rental-price decline hit uncontracted capacity while debt kept growing, that share could pass 30% 🔴. That is the region where lenders reprice and backstops start to matter.

## 🎯 Corp Dev Lens

1. Which indicator should a strategy team track monthly: hyperscaler capex guides, the H100/B200 rental indices or neocloud interest coverage?
2. NVIDIA's financing platforms are still MOUs, and in the first reported deal NVIDIA would cover up to 25% of losses 🟡 [[S92073]](../../sources/bibliography.md#s92073). Who carries the rest if GPU collateral values fall: the asset managers, the labs or the neoclouds?
3. Contracted power at Nebius (~5 GW) and Crusoe (~4.9 GW) far exceeds their live capacity. Which accelerator vendors could win a share of the uncommitted capacity?
4. If 2027 brings Maia 300, Trainium4 and external TPUs at scale, which neoclouds would offer non-NVIDIA capacity first, and on what terms?

## 📚 Sources

<!-- Auto-generated from the [S…] citations on this page by `make build`. Edit sources/registry/*.csv, not this list. -->

- [**S393**](../../sources/bibliography.md#s393) Latent Space (Eugene Cheah), *$2 H100s: how the GPU bubble burst*, 2024-10. [Link](https://www.latent.space/p/gpu-bubble)
- [**S398**](../../sources/bibliography.md#s398) NVIDIA Investor Relations, *NVIDIA Q2 FY2026 earnings call (2025-08-27): AI factory economics commentary*, 2025-08-27. [Link](https://investor.nvidia.com/events-and-presentations/events-and-presentations/default.aspx)
- [**S460**](../../sources/bibliography.md#s460) Alphabet Investor Relations, *Alphabet Q4 and fiscal year 2025 results and 2026 capex outlook*, 2026-02. [Link](https://abc.xyz/investor/)
- [**S461**](../../sources/bibliography.md#s461) Amazon Investor Relations, *Amazon.com Q4 2025 results and 2026 capex commentary*, 2026-02. [Link](https://ir.aboutamazon.com/)
- [**S462**](../../sources/bibliography.md#s462) Meta Investor Relations, *Meta Q4 and full year 2025 results and 2026 capex outlook*, 2026-01. [Link](https://investor.atmeta.com/)
- [**S472**](../../sources/bibliography.md#s472) CoreWeave Newsroom, *CoreWeave and NVIDIA expand partnership; NVIDIA invests $2B in CoreWeave Class A stock*, 2026-01-26. [Link](https://www.coreweave.com/news)
- [**S476**](../../sources/bibliography.md#s476) NVIDIA Blog, *NVIDIA to Acquire GPU Orchestration Software Provider Run:ai*, 2024-04-24. [Link](https://blogs.nvidia.com/blog/runai/)
- [**S598**](../../sources/bibliography.md#s598) NVIDIA Newsroom, *NVIDIA Announces DGX Cloud Lepton to Connect Developers to NVIDIA's Global Compute Ecosystem*, 2025-05-18. [Link](https://nvidianews.nvidia.com/news/nvidia-announces-dgx-cloud-lepton-to-connect-developers-to-nvidias-global-compute-ecosystem)
- [**S12000**](../../sources/bibliography.md#s12000) NVIDIA Blog, *NVIDIA Acquires Open-Source Workload Management Provider SchedMD*, 2025-12-15. [Link](https://blogs.nvidia.com/blog/nvidia-acquires-schedmd)
- [**S12005**](../../sources/bibliography.md#s12005) NVIDIA Blog, *New NVIDIA Software for Blackwell Infrastructure Runs AI Factories at Light Speed*, 2025-03-18. [Link](https://blogs.nvidia.com/?p=78497)
- [**S12006**](../../sources/bibliography.md#s12006) NVIDIA Technical Blog, *Automating AI Factory Operations with NVIDIA Mission Control*, 2026. [Link](https://developer.nvidia.com/blog/automating-ai-factory-operations-with-nvidia-mission-control)
- [**S12010**](../../sources/bibliography.md#s12010) DatacenterDynamics, *Neocloud results Q2 2026: CoreWeave, Nebius, Cerebras*, 2026-08. [Link](https://www.datacenterdynamics.com/en/news/neocloud-results-q2-2026-coreweave-nebius-cerebras/)
- [**S12012**](../../sources/bibliography.md#s12012) CoreWeave via Business Wire, *CoreWeave Reports Strong Fourth Quarter and Fiscal Year 2025 Results*, 2026-02-26. [Link](https://www.businesswire.com/news/home/20260226281661/en/CoreWeave-Reports-Strong-Fourth-Quarter-and-Fiscal-Year-2025-Results)
- [**S12013**](../../sources/bibliography.md#s12013) MarkTechPost, *Best GPU neoclouds 2026: CoreWeave, Nebius, Lambda, Crusoe and Groq ranked by published pricing and contracted power*, 2026-08-23. [Link](https://www.marktechpost.com/2026/08/23/best-gpu-neoclouds-2026/)
- [**S12500**](../../sources/bibliography.md#s12500) CoreWeave (press release via Seeking Alpha), *CoreWeave Reports Strong Second Quarter 2026 Results*, 2026-08. [Link](https://seekingalpha.com/pr/20615715)
- [**S12501**](../../sources/bibliography.md#s12501) Runtime Wire, *CoreWeave reports $2.58 billion Q2 revenue with $35 billion in debt*, 2026-08. [Link](https://runtimewire.com/article/coreweave-q2-2026-revenue-debt-ai-cloud)
- [**S12502**](../../sources/bibliography.md#s12502) MarketBeat, *CoreWeave Q2 earnings call highlights*, 2026-08-11. [Link](https://www.marketbeat.com/instant-alerts/coreweave-q2-earnings-call-highlights-2026-08-11/)
- [**S12503**](../../sources/bibliography.md#s12503) Quartr, *Nebius Group (NBIS) Q2 2026 earnings summary*, 2026-08. [Link](https://quartr.com/events/nebius-group-n-v-nbis-q2-2026_ozKEzQzr)
- [**S12510**](../../sources/bibliography.md#s12510) NVIDIA Technical Blog, *NVIDIA Run:ai is now open source as part of NVIDIA DSX AI Factory platform*, 2026-10. [Link](https://developer.nvidia.com/blog/nvidia-runai-is-now-open-source-as-part-of-nvidia-dsx-ai-factory-platform/)
- [**S12512**](../../sources/bibliography.md#s12512) Techstrong.ai, *NVIDIA hands Run:ai to the open source community*, 2026-10. [Link](https://techstrong.ai/articles/nvidia-hands-runai-to-the-open-source-community/)
- [**S12513**](../../sources/bibliography.md#s12513) NVIDIA Newsroom, *NVIDIA DSX Gives Infrastructure Builders the Playbook for AI Factories*, 2026-05-31. [Link](https://nvidianews.nvidia.com/news/dsx-infrastructure-ai-factory)
- [**S12514**](../../sources/bibliography.md#s12514) NVIDIA, *NVIDIA DSX OS (product page)*, 2026. [Link](https://www.nvidia.com/en-us/data-center/products/dsx/os/)
- [**S12516**](../../sources/bibliography.md#s12516) SemiAnalysis, *The Great GPU Shortage - Rental Capacity - Launching our H100 1 Year Rental Price Index*, 2026-03. [Link](https://newsletter.semianalysis.com/p/the-great-gpu-shortage-rental-capacity)
- [**S12518**](../../sources/bibliography.md#s12518) Datacentres.com, *Hyperscaler capex trends: over $700 billion for 2026*, 2026-08. [Link](https://www.datacentres.com/guides/hyperscaler-capex-trends)
- [**S12519**](../../sources/bibliography.md#s12519) Hargreaves Lansdown, *AI hyperscalers are expected to finish the year spending a whopping $828 billion on capex*, 2026-10. [Link](https://www.hl.co.uk/news/ai-hyperscalers-are-expected-to-finish-the-year-spending-a-whopping-828-billion-on-capex)
- [**S12524**](../../sources/bibliography.md#s12524) DatacenterDynamics, *Anthropic plans $50bn US data center spend, starting with Fluidstack sites in Texas and New York*, 2025-11-12. [Link](https://datacenterdynamics.com/en/news/anthropic-plans-50bn-us-data-center-spend-starting-with-fluidstack-sites-in-texas-and-new-york)
- [**S12526**](../../sources/bibliography.md#s12526) Introl, *Microsoft's $60B neocloud bet: buying time in the AI capacity crisis*, 2025-12. [Link](https://introl.com/blog/microsoft-60-billion-neocloud-spending-2025)
- [**S12528**](../../sources/bibliography.md#s12528) NVIDIA Newsroom, *NVIDIA Partners With Apollo, BlackRock, Blackstone, Brookfield, Goldman Sachs and KKR to Establish AI Compute Infrastructure Financing Platforms to Mobilize Over $500 Billion of Third-Party Capital*, 2026-08-10. [Link](https://nvidianews.nvidia.com/news/nvidia-partners-with-apollo-blackrock-blackstone-brookfield-goldman-sachs-and-kkr-to-establish-ai-compute-infrastructure-financing-platforms-to-mobilize-over-500-billion-of-third-party-capital)
- [**S12529**](../../sources/bibliography.md#s12529) NVIDIA Technical Blog, *Introducing NVIDIA DGX Cloud Lepton: a unified AI platform built for developers*, 2025-05. [Link](https://developer.nvidia.com/blog/introducing-nvidia-dgx-cloud-lepton-a-unified-ai-platform-built-for-developers)
- [**S90027**](../../sources/bibliography.md#s90027) The Next Web, *Google is building a four-partner chip supply chain to challenge Nvidia in AI inference*, 2026. [Link](https://thenextweb.com/news/google-inference-chips-nvidia-challenge-supply-chain)
- [**S90034**](../../sources/bibliography.md#s90034) NAND Research, *AWS releases Trainium3, teases Trainium4*, 2025-12. [Link](https://nand-research.com/research-note-aws-releases-trainium3-teases-trainium4/4/)
- [**S90035**](../../sources/bibliography.md#s90035) Business Today ME, *Trainium3 UltraServers now available*, 2025-12. [Link](https://businesstoday.me/tech-news/trainium3-ultraservers-now-available-enabling-customers-to-train-and-deploy-ai-models-fasterat-lower-cost/)
- [**S90045**](../../sources/bibliography.md#s90045) Pulse 2.0, *Microsoft to expand Azure Maia AI infrastructure to multi-gigawatt deployments starting in 2027*, 2026-10. [Link](https://pulse2.com/microsoft-to-expand-azure-maia-ai-infrastructure/)
- [**S90046**](../../sources/bibliography.md#s90046) IT Brief UK, *Microsoft unveils Maia 300 for 2027 AI deployments*, 2026-10. [Link](https://itbrief.co.uk/story/microsoft-unveils-maia-300-for-2027-ai-deployments)
- [**S90066**](../../sources/bibliography.md#s90066) HPCwire (NVIDIA press release), *NVIDIA enters production with Dynamo, the broadly adopted inference operating system for AI factories*, 2026-03-17. [Link](https://www.hpcwire.com/aiwire/tag/dynamo-1-0/)
- [**S91001**](../../sources/bibliography.md#s91001) NVIDIA Newsroom, *NVIDIA Announces Financial Results for Third Quarter Fiscal 2027*, 2026-11-17. [Link](https://nvidianews.nvidia.com/news/nvidia-announces-financial-results-for-third-quarter-fiscal-2027)
- [**S91002**](../../sources/bibliography.md#s91002) U.S. SEC (EDGAR), *NVIDIA Form 8-K exhibit: Q3 FY2027 press release*, 2026-11-17. [Link](https://www.sec.gov/Archives/edgar/data/0001045810/000104581026000088/q3fy27pr.htm)
- [**S91077**](../../sources/bibliography.md#s91077) Amazon, *AWS Trainium3SR AI inference chip (re:Invent 2026 explainer)*, 2026-12-01. [Link](https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip)
- [**S91079**](../../sources/bibliography.md#s91079) AWS What's New, *Amazon EC2 P7-VeraRubin and P7-Rubin now available*, 2026-12-01. [Link](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ec2-p7-verarubin-rubin-available/)
- [**S91080**](../../sources/bibliography.md#s91080) NVIDIA Newsroom, *AWS and NVIDIA to deliver 2 million additional GPUs…*, 2026-08-26. [Link](https://nvidianews.nvidia.com/news/aws-and-nvidia-to-deliver-2-million-additional-gpus-and-next-generation-infrastructure-for-agentic-and-physical-ai)
- [**S91082**](../../sources/bibliography.md#s91082) TechTimes, *Amazon Commits to Selling Trainium Chips Outside AWS*, 2026-10-30. [Link](https://www.techtimes.com/articles/329735/20261030/amazon-commits-selling-trainium-chips-outside-aws-late-2027-target-set.htm)
- [**S91083**](../../sources/bibliography.md#s91083) The Decoder, *Amazon plans to sell its Trainium AI chips directly to outside data centers starting in late 2027*, 2026-11-29. [Link](https://the-decoder.com/amazon-plans-to-sell-its-trainium-ai-chips-directly-to-outside-data-centers-starting-in-late-2027/)
- [**S91093**](../../sources/bibliography.md#s91093) CNBC, *Microsoft plans to use fewer neoclouds as AI buildout shows signs of strain*, 2026-11-06. [Link](https://www.cnbc.com/2026/11/06/microsoft-moves-to-consolidate-its-relationships-with-neoclouds-in-ai.html)
- [**S91094**](../../sources/bibliography.md#s91094) U.S. SEC (EDGAR), *Meta Q3 2026 results (8-K Ex. 99.1)*, 2026-10-29. [Link](https://www.sec.gov/Archives/edgar/data/0001326801/000162828026066700/meta-09302026xexhibit991.htm)
- [**S91099**](../../sources/bibliography.md#s91099) Apollo, *Apollo and Goldman Sachs Announce Pricing of $44 Billion SpaceX GPU Financing*, 2026-11-20. [Link](https://www.apollo.com/insights-news/pressreleases/2026/11/apollo-and-goldman-sachs-announce-pricing-of-44-billion-spacex-gpu-financing-3407671)
- [**S91104**](../../sources/bibliography.md#s91104) U.S. SEC (EDGAR), *Amazon Q3 2026 results (8-K Ex. 99.1)*, 2026-10-29. [Link](https://www.sec.gov/Archives/edgar/data/0001018724/000101872426000038/amzn-20260930xex991.htm)
- [**S92017**](../../sources/bibliography.md#s92017) GSM Global News, *Full text of Huang's statement to the House Intelligence Committee (headline shortened)*, 2026-12-10. [Link](https://gsmglobalnews.com/article/d20261210-huangintel2.html)
- [**S92036**](../../sources/bibliography.md#s92036) Yahoo Finance (TIKR), *Nvidia Reportedly Wants the First $5 an Hour From Cloud Partners' GPUs*, 2026-12-19. [Link](https://finance.yahoo.com/technology/articles/nvidia-reportedly-wants-first-5-133625484.html)
- [**S92048**](../../sources/bibliography.md#s92048) Reuters via Yahoo Finance, *Anthropic in Talks to Raise $17 Billion for Nvidia AI Chip Purchases, Bloomberg Reports*, 2026-12-17. [Link](https://finance.yahoo.com/technology/ai/articles/anthropic-talks-raise-17-billion-111739973.html)
- [**S92052**](../../sources/bibliography.md#s92052) TrendForce, *NVIDIA Eyes Shift to AI Hardware Rentals for Regional Clouds: What's at Stake for Neoclouds*, 2026-12-11. [Link](https://www.trendforce.com/news/2026/12/11/news-nvidia-eyes-shift-to-ai-hardware-rentals-for-regional-clouds-whats-at-stake-for-neoclouds-and-team-green/)
- [**S92053**](../../sources/bibliography.md#s92053) Yahoo Finance / Investing.com, *NVIDIA got rich selling AI chips; now it wants to rent them*, 2026-12-22. [Link](https://finance.yahoo.com/technology/ai/articles/nvidia-got-rich-selling-ai-173553525.html)
- [**S92073**](../../sources/bibliography.md#s92073) Yahoo Finance, *NVIDIA could cover 25% of losses on an Anthropic chip loan*, 2026-12-16. [Link](https://finance.yahoo.com/markets/stocks/articles/nvidia-could-cover-25-losses-105046098.html)
- [**S92077**](../../sources/bibliography.md#s92077) Silicon Data, *Silicon Index (GPU rental indices)*, 2026-12-23. [Link](https://www.silicondata.com/products/silicon-index)
- [**S92078**](../../sources/bibliography.md#s92078) Ornn, *Ornn Compute Price Index comparison*, 2026-12-22. [Link](https://data.ornn.com/gpu-cloud-price-comparison)
- [**S92231**](../../sources/bibliography.md#s92231) Investing.com, *Earnings call transcript: Oracle tops Q2 2027 estimates as cloud growth accelerates*, 2026-12-15. [Link](https://uk.investing.com/news/stock-market-news/earnings-call-transcript-oracle-tops-q2-2027-estimates-as-cloud-growth-accelerates-93CH-5036031)
- [**S92234**](../../sources/bibliography.md#s92234) TrendForce, *TrendForce: second cut to 2027 AI server growth forecast (press release 13370)*, 2026-12-23. [Link](https://www.trendforce.com/presscenter/news/20261223-13370.html)
- [**S92235**](../../sources/bibliography.md#s92235) Yahoo Finance, *Morgan Stanley economist sees about $1.6 trillion of hyperscaler capex in 2027*, 2026-12-12. [Link](https://finance.yahoo.com/technology/ai/articles/1-6-trillion-hyperscaler-capex-142122704.html)
- [**S92236**](../../sources/bibliography.md#s92236) Morningstar, *AI investment nearly doubled this year; investors are bracing for a slowdown in 2027*, 2026-12. [Link](https://global.morningstar.com/en-nd/markets/ai-investment-nearly-doubled-this-year-investors-are-bracing-slowdown-2027)
- [**S92237**](../../sources/bibliography.md#s92237) Yahoo Finance, *CoreWeave, Nebius, and Iren stocks sink as analyst cuts neocloud spending forecast*, 2026-12-07. [Link](https://finance.yahoo.com/markets/article/coreweave-nebius-and-iren-stocks-sink-as-analyst-cuts-neocloud-spending-forecast-155017936.html)
- [**S92250**](../../sources/bibliography.md#s92250) CoreWeave, *CoreWeave Advances Financing Strategy to Fund Existing Backlog Through 2027*, 2026-12-07. [Link](https://www.coreweave.com/news/coreweave-advances-financing-strategy-to-fund-existing-backlog-through-2027)
- [**S92251**](../../sources/bibliography.md#s92251) CoreWeave via StockTitan, *CoreWeave Closes $4.3 Billion Investment-Grade Financing Facility*, 2026-12-14. [Link](https://www.stocktitan.net/news/CRWV/core-weave-closes-4-3-billion-investment-grade-financing-facility-8wzuwtlltawc.html)
- [**S92252**](../../sources/bibliography.md#s92252) Pulse 2.0, *CoreWeave record Q3 revenue reaches $3.66 billion as backlog grows to $132.5 billion*, 2026-11. [Link](https://pulse2.com/coreweave-record-q3-revenue-reaches-3-66-billion-as-backlog-grows-to-132-5-billion/)
- [**S92254**](../../sources/bibliography.md#s92254) Yahoo Finance, *Nscale begins managed ramp-down at data center Anthropic promised $45B toward*, 2026-12-10. [Link](https://finance.yahoo.com/technology/article/nscale-begins-managed-ramp-down-at-data-center-anthropic-promised-45b-toward-160310846.html)
- [**S92257**](../../sources/bibliography.md#s92257) Reuters via WHTC, *Analysis: AI debt selloff exposes growing divide in financing its growth*, 2026-12-02. [Link](https://whtc.com/2026/12/02/analysis-ai-debt-selloff-exposes-growing-divide-in-financing-its-growth/)
