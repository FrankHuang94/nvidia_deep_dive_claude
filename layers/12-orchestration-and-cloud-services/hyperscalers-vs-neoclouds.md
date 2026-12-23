# Hyperscalers vs neoclouds: who rents out NVIDIA's GPUs

<sub>Layer 12 · Orchestration and cloud services · ~8 min read · Last verified: 2026-12-23</sub>

## ⚡ The Executive Take

- **[Hyperscalers](../../glossary.md#hyperscaler) are NVIDIA's largest customers and most capable rivals.** Hyperscale was ~$60.1B of Q3 FY2027 Data Center revenue [[S91002]](../../sources/bibliography.md#s91002); Microsoft, Amazon and Google bought ~850K of ~1.73M tracked Hopper GPUs in 2024 (Omdia Est.) [[S12014]](../../sources/bibliography.md#s12014). Each also builds its own accelerator: TPU, Trainium, Maia, MTIA [[S90026]](../../sources/bibliography.md#s90026)[[S90035]](../../sources/bibliography.md#s90035)[[S90044]](../../sources/bibliography.md#s90044)[[S160]](../../sources/bibliography.md#s160).
- **[Neoclouds](../../glossary.md#neocloud) are NVIDIA-first.** CoreWeave had ~1.5 GW live and 4.2 GW [contracted](../../glossary.md#contracted-power) by August 2026 [[S12010]](../../sources/bibliography.md#s12010); Nebius targets ~5 GW contracted by end-2026 [[S12010]](../../sources/bibliography.md#s12010). Synergy puts neocloud revenue above $25B in 2025, heading to ~$180B by 2030 (secondary citation) [[S12022]](../../sources/bibliography.md#s12022).
- **Oracle is a quasi-neocloud:** its Zettascale10 cluster targets up to 800,000 NVIDIA GPUs [[S6008]](../../sources/bibliography.md#s6008), yet it also ordered 50,000 AMD MI450s [[S90022]](../../sources/bibliography.md#s90022). In December 2026 it reported a $638B backlog after removing contracts hit by the remote-access rule, guided $90–95B of FY2027 capex and had finished the Abilene campus (832 MW of IT load) [[S92230]](../../sources/bibliography.md#s92230)[[S92231]](../../sources/bibliography.md#s92231). It plans to offer Google TPUs in 2027 🟡 [[S92183]](../../sources/bibliography.md#s92183).
- **NVIDIA steers demand with capital, and now with ownership:** a $2B CoreWeave stake (January 2026) [[S472]](../../sources/bibliography.md#s472), stakes in Nebius, Crusoe, Lambda, Together AI and Nscale [[S481]](../../sources/bibliography.md#s481), the $6.3B CoreWeave backstop [[S90067]](../../sources/bibliography.md#s90067) and Lepton routing [[S598]](../../sources/bibliography.md#s598). Since 2026-12-10, "regional cloud providers" can get Vera Rubin **only as systems NVIDIA keeps owning and rents out** [[S92017]](../../sources/bibliography.md#s92017)[[S92016]](../../sources/bibliography.md#s92016); whether US neoclouds are covered is unclear 🔴 [[S92052]](../../sources/bibliography.md#s92052).
- **The mix is shifting, unevenly:** [sovereign AI](../../glossary.md#sovereign-ai) exceeded ~$30B in FY2026; [ACIE](../../glossary.md#acie) (~$37B) roughly matched hyperscale in Q1 FY2027; regional neoclouds grew 35% q/q in Q2 FY2027 [[S90071]](../../sources/bibliography.md#s90071). Yet hyperscale's share rose from ~51% in Q1 to ~55% in Q2 and ~56% in Q3 FY2027 [[S403]](../../sources/bibliography.md#s403)[[S90011]](../../sources/bibliography.md#s90011)[[S91002]](../../sources/bibliography.md#s91002).
- **Weakness:** neoclouds' biggest tenants are hyperscalers and labs (Microsoft >$60B of neocloud contracts [[S12526]](../../sources/bibliography.md#s12526); Meta $14.2B with CoreWeave [[S12527]](../../sources/bibliography.md#s12527)), so much "diversified" demand is hyperscale overflow. Microsoft now plans to use fewer neoclouds 🟡 [[S91093]](../../sources/bibliography.md#s91093).

![Horizontal bar chart of estimated 2024 Hopper GPU purchases (Omdia): Microsoft 485,000; ByteDance and Tencent about 230,000 each (mostly China-specific H20/H800); Meta 224,000; xAI/Tesla about 200,000; Amazon 196,000; Google 169,000. The three hyperscalers total about 850K, 49% of the 1.73 million tracked. For comparison, CoreWeave reported more than 250K GPUs of all generations installed at the end of 2024.](../../assets/charts/12-gpu-purchases-by-buyer-2024.svg)

## Partner and competitor: the hyperscaler relationship

A hyperscaler is like a supermarket chain that stocks a famous brand and also sells its own label. It needs the brand to fill the shelves today, and its own label to protect margin tomorrow. Google rents TPU capacity to Anthropic (up to 1M TPUs) [[S90026]](../../sources/bibliography.md#s90026) and Meta [[S90025]](../../sources/bibliography.md#s90025); AWS built Project Rainier on ~500,000 Trainium2 chips [[S90034]](../../sources/bibliography.md#s90034), and Claude now runs on >1M of them [[S91077]](../../sources/bibliography.md#s91077); Microsoft runs Copilot on Maia 200 [[S90044]](../../sources/bibliography.md#s90044). The brand still fills the shelves: AWS made Vera Rubin (P7) instances generally available on 2026-12-01 and plans ~2M more NVIDIA GPUs over 2027–2028 with NVIDIA [[S91079]](../../sources/bibliography.md#s91079)[[S91080]](../../sources/bibliography.md#s91080).

| Dimension | Hyperscalers | Neoclouds | Sovereign / enterprise | NVIDIA (DGX Cloud, Lepton) |
|---|---|---|---|---|
| Share of fleet on NVIDIA | 🟨 Majority, falling with own chips | 🟩 Near 100% | 🟩 Mostly NVIDIA | 🟩 100% |
| Owns the end customer | 🟩 Yes | 🟨 Often a hyperscaler or lab | 🟩 Yes | 🟥 Rarely |
| Own accelerator | 🟦 TPU, Trainium, Maia, MTIA | 🟥 None | 🟥 None | 🟦 Sells the GPU |
| Cost of capital | 🟩 Investment grade | 🟥 High; debt-funded | 🟨 State-backed | 🟩 Cash-rich |
| NVIDIA equity tie | 🟥 None | 🟩 Often | 🟨 Some | n/a |

> [!TIP]
> **Worked example — the Q1 → Q3 FY2027 mix.** Q1: hyperscale ~$38B of $75.2B Data Center (~51%), ACIE ~$37B [[S403]](../../sources/bibliography.md#s403). Q2: hyperscale ~$48.7B of ~$89.0B (~55%), ACIE ~$40.3B [[S90011]](../../sources/bibliography.md#s90011)[[S90013]](../../sources/bibliography.md#s90013)[[S406]](../../sources/bibliography.md#s406). Hyperscale grew ~28% q/q, ACIE ~9%. Q3: hyperscale ~$60.1B of $107.6B (~56%), ACIE ~$47.5B; hyperscale grew ~23% q/q, ACIE ~18% [[S91002]](../../sources/bibliography.md#s91002). **Conclusion:** diversification is real (sovereign, neoclouds), but one quarter of hyperscale catch-up reversed the share shift, and Q3 kept it there.

## Neoclouds: GPU-only clouds with borrowed balance sheets

Neoclouds buy NVIDIA systems, often with debt, and rent them on multi-year contracts: CoreWeave (Microsoft, OpenAI, Meta), Lambda, Nebius, Crusoe, Together AI, Nscale and Fluidstack. Their edge is speed: a new NVIDIA generation reaches their racks quickly because they run nothing else. Under the rental policy of December 2026, some of them will rent Vera Rubin racks from NVIDIA instead of buying them (details below).

![Two panels. Left, CoreWeave: active power 0.36 GW at end-2024, 0.85 GW at end-2025 and 1.5 GW in mid-2026, with about 1.85 GW targeted for end-2026; contracted power rose from 1.3 GW to 3.1 GW and 4.2 GW by August 2026. Right, contracted vs active: CoreWeave 4.2 vs 1.5 GW; Nebius targets about 5 GW contracted by end-2026; Crusoe about 4.9 GW contracted and 0.2 GW energized at Abilene (secondary estimate).](../../assets/charts/12-neocloud-power-active-vs-contracted.svg)

> [!TIP]
> **Worked example — how many GPUs is 1.5 GW?** At end-2024 CoreWeave ran >250,000 GPUs on >360 MW, ~1.4 kW per GPU all-in [[S12011]](../../sources/bibliography.md#s12011). A GB300 draws ~1.83 kW of rack IT power (132 kW ÷ 72) [[S337]](../../sources/bibliography.md#s337), ~2.1 kW with cooling overhead. So 1.5 GW is roughly **0.7–1.0M GPUs** depending on the mix (🔴 repo Est.). **Conclusion:** one neocloud now runs a fleet comparable to one to two years of Microsoft's 2024 Hopper buying [[S12014]](../../sources/bibliography.md#s12014).

```mermaid
quadrantChart
  title Who controls the customer vs dependence on NVIDIA (repo judgement)
  x-axis Low NVIDIA share of fleet --> High NVIDIA share
  y-axis Wholesale capacity --> Owns end customer
  quadrant-1 NVIDIA-heavy and owns customer
  quadrant-2 Own silicon and owns customer
  quadrant-3 Niche
  quadrant-4 NVIDIA-dependent wholesalers
  AWS: [0.3, 0.92]
  Google Cloud: [0.25, 0.88]
  Microsoft Azure: [0.68, 0.9]
  Oracle OCI: [0.78, 0.62]
  CoreWeave: [0.94, 0.42]
  Nebius: [0.93, 0.36]
  Lambda: [0.96, 0.5]
  Small Lepton partners: [0.97, 0.15]
```

<details>
<summary>🔧 Under the hood: how NVIDIA allocates when supply is short</summary>

NVIDIA does not publish allocation rules. Observable levers: equity (CoreWeave's $2B at $87.20 per share [[S472]](../../sources/bibliography.md#s472)), capacity guarantees (the backstop [[S90067]](../../sources/bibliography.md#s90067)), demand routing (Lepton [[S598]](../../sources/bibliography.md#s598)) and early reference designs. Supply stays tight, with the CFO calling FY2028 "supply-constrained" [[S90012]](../../sources/bibliography.md#s90012), so allocation is a strategic tool, not just order-taking.

**Rental-only Vera Rubin (from 2026-12-10).** NVIDIA keeps title to complete systems for their useful life; the cloud must disclose end users, hold Commerce licences where required, accept physical inspections and run NVIDIA's Fleet Intelligence software [[S92017]](../../sources/bibliography.md#s92017). "Regional" is not defined, and reports disagree on whether US neoclouds are covered 🔴 [[S92052]](../../sources/bibliography.md#s92052)[[S92093]](../../sources/bibliography.md#s92093). Reported terms outside the US, not final: NVIDIA takes about the first $5 per GPU-hour, the cloud the next ~$3, then they split the rest 🟡 [[S92036]](../../sources/bibliography.md#s92036)[[S92053]](../../sources/bibliography.md#s92053). Huang says trusted partners can still buy [[S92053]](../../sources/bibliography.md#s92053).

The equity, backstops and [circular-financing](../../glossary.md#circular-financing) questions are developed in [value chain and corp dev](value-chain-and-corp-dev.md).

</details>

## What a rented GPU-hour buys, generation by generation

**[Q3 · Generational progress]** (cloud side). List prices per [GPU-hour](../../glossary.md#gpu-hour) fell fast after the 2023 shortage: H100 from ~$8 on neoclouds and $12.29 on AWS to ~$2–3 by 2025 [[S393]](../../sources/bibliography.md#s393)[[S391]](../../sources/bibliography.md#s391)[[S395]](../../sources/bibliography.md#s395); the median on-demand H100 was back at $3.57 in December 2026 🟡 [[S92079]](../../sources/bibliography.md#s92079). The first Rubin prices are $28.93 per GPU-hour for short AWS capacity blocks and $6.15–11.67 for 24–60-month offers [[S92076]](../../sources/bibliography.md#s92076)[[S92080]](../../sources/bibliography.md#s92080). Per unit of compute, each Blackwell generation is cheaper again.

![Scatter chart of GPU rental prices over time. H100: AWS p5 on-demand $12.29 per GPU-hour at launch in July 2023 and $6.88 after the June 2025 cut; neocloud H100 about $8 in 2023, marketplaces under $2 by late 2024, Lambda $2.99 and CoreWeave $6.16 list in 2025. Blackwell list prices in 2025: B200 $4.99 (Lambda) to $8.60 (CoreWeave), GB200 $10.50 (CoreWeave). December 2026: median on-demand H100 $3.57, B200 $8.34 and GB200 $13.25; AWS capacity blocks at $5.97, $14.21 and $10.58.](../../assets/charts/14-gpu-rental-price-trend.svg)

![Grouped horizontal bar chart of rental price per dense PFLOPS-hour, 2025 list prices. CoreWeave: H100 $6.16/GPU-hr = $3.11 per FP8 PFLOPS-hour; B200 $8.60 = $1.91 at FP8 and $0.96 at FP4; GB200 $10.50 = $2.10 at FP8 and $1.05 at FP4. Lambda: H100 $2.99 = $1.51; B200 $4.99 = $1.11 at FP8 and $0.55 at FP4. Blackwell is 1.4-1.6 times cheaper per FLOP at the same precision and 2.7-3.3 times cheaper using FP4.](../../assets/charts/12-rental-cost-per-pflops-hour.svg)

> [!TIP]
> **Worked example — B200 vs H100 at the same provider.** CoreWeave listed H100 at $6.16 and B200 at $8.60 per GPU-hour [[S394]](../../sources/bibliography.md#s394): 40% more money for 2.27× the dense [FP8](../../glossary.md#fp8) compute (4.5 vs 1.98 [PFLOPS](../../glossary.md#flops)) [[S33003]](../../sources/bibliography.md#s33003)[[S33002]](../../sources/bibliography.md#s33002), so a FP8 PFLOPS-hour costs 1.6× less. Using [FP4](../../glossary.md#fp4), which H100 lacks, it costs 3.3× less. **Conclusion:** most of the generational gain reaches renters only if their software uses the new number formats. Old GPUs did not simply depreciate: H100 one-year contracts rebounded ~38% from $1.70 (October 2025) to $2.35 (March 2026) as inference demand outran supply [[S12516]](../../sources/bibliography.md#s12516). In December 2026 Silicon Data's index read $3.19 and Ornn's executed trades $2.79; the two use different methods, so do not splice them 🟡 [[S92077]](../../sources/bibliography.md#s92077)[[S92078]](../../sources/bibliography.md#s92078).

> [!NOTE]
> **🐂 Bull view:** more buyer types (sovereigns, neoclouds, enterprises) dilute the bargaining power of the four hyperscalers and keep NVIDIA's pricing intact.

> [!WARNING]
> **🐻 Bear view:** neoclouds are leveraged, NVIDIA-financed and dependent on hyperscaler overflow. If hyperscalers shift to own silicon, neocloud demand weakens first, and NVIDIA's stakes and backstops sit right in that path.

## 🎯 Corp Dev Lens

1. **Customer quality matters as much as count.** Track how much neocloud backlog traces back to Microsoft, OpenAI and Meta [[S12526]](../../sources/bibliography.md#s12526)[[S12527]](../../sources/bibliography.md#s12527).
2. **Oracle's multi-sourcing (NVIDIA, AMD MI450 and, from 2027, Google TPUs 🟡) [[S6008]](../../sources/bibliography.md#s6008)[[S90022]](../../sources/bibliography.md#s90022)[[S92183]](../../sources/bibliography.md#s92183) is a template** other quasi-neoclouds may follow; MI450-series production shipments began in Q3 2026 🟡 [[S92155]](../../sources/bibliography.md#s92155).
3. **Neocloud equity is a call on utilization and financing spreads**, not on technology; private names (Crusoe, Lambda, Nscale) carry that risk at high marks. Nscale paused its Monarch campus in West Virginia in December 2026 [[S92254]](../../sources/bibliography.md#s92254).
4. **Qualcomm question (public information only):** HUMAIN's planned 200 MW of AI200/AI250 [[S90030]](../../sources/bibliography.md#s90030) is a sovereign-style anchor; which neocloud or sovereign buyers value a second inference source enough to dual-source?

## 📚 Sources

<!-- Auto-generated from the [S…] citations on this page by `make build`. Edit sources/registry/*.csv, not this list. -->

- [**S160**](../../sources/bibliography.md#s160) Meta AI Blog, *Our next-generation Meta Training and Inference Accelerator*, 2024-04-10. [Link](https://ai.meta.com/blog/next-generation-meta-training-inference-accelerator-AI-MTIA/)
- [**S337**](../../sources/bibliography.md#s337) Spheron, *NVIDIA GB300 (rental and specifications)*, 2026. [Link](https://spheron.network/gpu-rental/gb300/)
- [**S391**](../../sources/bibliography.md#s391) AWS, *Amazon EC2 P5 instances (NVIDIA H100) - product and on-demand pricing*, 2023-07-26. [Link](https://aws.amazon.com/ec2/instance-types/p5/)
- [**S393**](../../sources/bibliography.md#s393) Latent Space (Eugene Cheah), *$2 H100s: how the GPU bubble burst*, 2024-10. [Link](https://www.latent.space/p/gpu-bubble)
- [**S394**](../../sources/bibliography.md#s394) CoreWeave, *CoreWeave GPU cloud pricing*, 2025. [Link](https://www.coreweave.com/pricing)
- [**S395**](../../sources/bibliography.md#s395) Lambda, *Lambda GPU cloud pricing*, 2025. [Link](https://lambda.ai/pricing)
- [**S403**](../../sources/bibliography.md#s403) NVIDIA Corporation via SEC EDGAR, *NVIDIA Announces Financial Results for First Quarter Fiscal 2027 (Form 8-K exhibit 99.1)*, 2026-05-20. [Link](https://www.sec.gov/Archives/edgar/data/0001045810/000104581026000051/q1fy27pr.htm)
- [**S406**](../../sources/bibliography.md#s406) NVIDIA Corporation (Colette Kress), *CFO Commentary on Second Quarter Fiscal 2027 Results*, 2026-08-26. [Link](https://s201.q4cdn.com/141608511/files/doc_financials/2027/Q227/Q2FY27-CFO-Commentary.pdf)
- [**S472**](../../sources/bibliography.md#s472) CoreWeave Newsroom, *CoreWeave and NVIDIA expand partnership; NVIDIA invests $2B in CoreWeave Class A stock*, 2026-01-26. [Link](https://www.coreweave.com/news)
- [**S481**](../../sources/bibliography.md#s481) Various (company announcements; Reuters, Bloomberg, TechCrunch), *Reporting on NVIDIA participation in AI-lab and neocloud funding rounds 2023–2025 (Inflection, Cohere, Hugging Face, Databricks, Mistral, xAI, Perplexity, Crusoe, Lambda, Nebius, Nscale, Together AI, Poolside, Reflection AI, Thinking Machines, Cursor)*, 2025-11. [Link](https://techcrunch.com/)
- [**S598**](../../sources/bibliography.md#s598) NVIDIA Newsroom, *NVIDIA Announces DGX Cloud Lepton to Connect Developers to NVIDIA's Global Compute Ecosystem*, 2025-05-18. [Link](https://nvidianews.nvidia.com/news/nvidia-announces-dgx-cloud-lepton-to-connect-developers-to-nvidias-global-compute-ecosystem)
- [**S6008**](../../sources/bibliography.md#s6008) Oracle, *Oracle Unveils Next-Generation Oracle Cloud Infrastructure Zettascale10 Cluster for AI*, 2025-10-14. [Link](https://www.oracle.com/news/announcement/ai-world-oracle-unveils-next-generation-oci-zettascale10-cluster-for-ai-2025-10-14/)
- [**S12010**](../../sources/bibliography.md#s12010) DatacenterDynamics, *Neocloud results Q2 2026: CoreWeave, Nebius, Cerebras*, 2026-08. [Link](https://www.datacenterdynamics.com/en/news/neocloud-results-q2-2026-coreweave-nebius-cerebras/)
- [**S12011**](../../sources/bibliography.md#s12011) DatacenterDynamics, *CoreWeave files for IPO on Nasdaq stock market*, 2025-03. [Link](https://www.datacenterdynamics.com/en/news/coreweave-files-for-ipo-on-nasdaq-stock-market/)
- [**S12014**](../../sources/bibliography.md#s12014) DatacenterDynamics, *Microsoft bought twice as many Nvidia Hopper GPUs as other big tech companies - report*, 2024-12. [Link](https://www.datacenterdynamics.com/en/news/microsoft-bought-twice-as-many-nvidia-hopper-gpus-as-other-big-tech-companies-report)
- [**S12022**](../../sources/bibliography.md#s12022) Trending Topics, *Neoclouds challenge the hyperscalers in big bets on AI infrastructure*, 2026. [Link](https://www.trendingtopics.eu/neoclouds-challenge-the-hyperscalers-in-big-bets-on-ai-infrastructure/)
- [**S12516**](../../sources/bibliography.md#s12516) SemiAnalysis, *The Great GPU Shortage - Rental Capacity - Launching our H100 1 Year Rental Price Index*, 2026-03. [Link](https://newsletter.semianalysis.com/p/the-great-gpu-shortage-rental-capacity)
- [**S12526**](../../sources/bibliography.md#s12526) Introl, *Microsoft's $60B neocloud bet: buying time in the AI capacity crisis*, 2025-12. [Link](https://introl.com/blog/microsoft-60-billion-neocloud-spending-2025)
- [**S12527**](../../sources/bibliography.md#s12527) TechRepublic, *Meta inks $14.2B AI infrastructure deal with CoreWeave*, 2025-09-30. [Link](https://www.techrepublic.com/article/news-coreweave-meta-deal/)
- [**S33002**](../../sources/bibliography.md#s33002) NVIDIA, *NVIDIA H100 Tensor Core GPU (product page and datasheet)*, 2022-03-22. [Link](https://www.nvidia.com/en-us/data-center/h100/)
- [**S33003**](../../sources/bibliography.md#s33003) Lenovo Press, *ThinkSystem NVIDIA B200 180GB 1000W GPU product guide*, 2025. [Link](https://lenovopress.lenovo.com/lp2226-thinksystem-nvidia-b200-180gb-1000w-gpu)
- [**S90011**](../../sources/bibliography.md#s90011) Nasdaq (Zacks), *NVIDIA Q2 earnings beat on Blackwell Ultra and Data Center strength*, 2026-08-27. [Link](https://www.nasdaq.com/articles/nvidia-q2-earnings-beat-blackwell-ultra-data-center-strength)
- [**S90012**](../../sources/bibliography.md#s90012) Tomasz Tunguz (Tomasz Tunguz), *Nvidia Q2 FY27 earnings*, 2026-08. [Link](https://www.tomtunguz.com/nvidia-q2-fy27-earnings/index.md)
- [**S90013**](../../sources/bibliography.md#s90013) Quartr, *NVIDIA (NVDA) Q2 2027 earnings summary*, 2026-08-26. [Link](https://quartr.com/events/nvidia-corporation-nvda-q2-2027_33dRoFp6)
- [**S90022**](../../sources/bibliography.md#s90022) Tom's Hardware, *AMD and Oracle partner to deploy 50,000 MI450 Instinct GPUs*, 2025-10. [Link](https://www.tomshardware.com/tech-industry/artificial-intelligence/amd-and-oracle-partner-to-deploy-50-000-mi450-instinct-gpus-in-new-ai-superclusters-deployment-of-expansion-set-for-2026-powered-by-amds-helios-rack)
- [**S90025**](../../sources/bibliography.md#s90025) SiliconANGLE, *Google and Meta reportedly strike new multibillion-dollar AI chip deal*, 2026-02-26. [Link](https://siliconangle.com/2026/02/26/google-meta-reportedly-strike-new-multibillion-dollar-ai-chip-deal/)
- [**S90026**](../../sources/bibliography.md#s90026) Maginative, *Anthropic secures 1M Google TPUs while keeping Amazon as primary training partner*, 2025-10. [Link](https://www.maginative.com/anthropic-secures-1m-google-tpus-while-keeping-amazon-as-primary-training-partner)
- [**S90030**](../../sources/bibliography.md#s90030) Morningstar, *Qualcomm: Humain deal provides some AI upside*, 2025-10. [Link](https://www.morningstar.com/stocks/qualcomm-humain-deal-provides-some-ai-upside)
- [**S90034**](../../sources/bibliography.md#s90034) NAND Research, *AWS releases Trainium3, teases Trainium4*, 2025-12. [Link](https://nand-research.com/research-note-aws-releases-trainium3-teases-trainium4/4/)
- [**S90035**](../../sources/bibliography.md#s90035) Business Today ME, *Trainium3 UltraServers now available*, 2025-12. [Link](https://businesstoday.me/tech-news/trainium3-ultraservers-now-available-enabling-customers-to-train-and-deploy-ai-models-fasterat-lower-cost/)
- [**S90044**](../../sources/bibliography.md#s90044) eWeek, *Microsoft introduces Maia 200, its most powerful AI chip yet*, 2026-01-27. [Link](https://www.eweek.com/news/microsoft-maia-200-ai-chip/)
- [**S90067**](../../sources/bibliography.md#s90067) DatacenterDynamics, *Nvidia to purchase unsold compute capacity from CoreWeave for $6.3bn*, 2025-09-16. [Link](https://www.datacenterdynamics.com/en/news/nvidia-to-purchase-unsold-compute-capacity-from-coreweave-for-63bn/)
- [**S90071**](../../sources/bibliography.md#s90071) Crypto Briefing, *Nvidia CFO emphasizes neutral partnership with AI customers as company diversifies beyond hyperscalers*, 2026. [Link](https://cryptobriefing.com/nvidia-cfo-neutral-ai-partnership/)
- [**S91002**](../../sources/bibliography.md#s91002) U.S. SEC (EDGAR), *NVIDIA Form 8-K exhibit: Q3 FY2027 press release*, 2026-11-17. [Link](https://www.sec.gov/Archives/edgar/data/0001045810/000104581026000088/q3fy27pr.htm)
- [**S91077**](../../sources/bibliography.md#s91077) Amazon, *AWS Trainium3SR AI inference chip (re:Invent 2026 explainer)*, 2026-12-01. [Link](https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip)
- [**S91079**](../../sources/bibliography.md#s91079) AWS What's New, *Amazon EC2 P7-VeraRubin and P7-Rubin now available*, 2026-12-01. [Link](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ec2-p7-verarubin-rubin-available/)
- [**S91080**](../../sources/bibliography.md#s91080) NVIDIA Newsroom, *AWS and NVIDIA to deliver 2 million additional GPUs…*, 2026-08-26. [Link](https://nvidianews.nvidia.com/news/aws-and-nvidia-to-deliver-2-million-additional-gpus-and-next-generation-infrastructure-for-agentic-and-physical-ai)
- [**S91093**](../../sources/bibliography.md#s91093) CNBC, *Microsoft plans to use fewer neoclouds as AI buildout shows signs of strain*, 2026-11-06. [Link](https://www.cnbc.com/2026/11/06/microsoft-moves-to-consolidate-its-relationships-with-neoclouds-in-ai.html)
- [**S92016**](../../sources/bibliography.md#s92016) CNBC, *Lawmakers slam Nvidia CEO Jensen Huang after closed-door hearing*, 2026-12-10. [Link](https://www.cnbc.com/2026/12/10/nvidia-jensen-huang-capitol-hill-classified.html)
- [**S92017**](../../sources/bibliography.md#s92017) GSM Global News, *Full text of Huang's statement to the House Intelligence Committee (headline shortened)*, 2026-12-10. [Link](https://gsmglobalnews.com/article/d20261210-huangintel2.html)
- [**S92036**](../../sources/bibliography.md#s92036) Yahoo Finance (TIKR), *Nvidia Reportedly Wants the First $5 an Hour From Cloud Partners' GPUs*, 2026-12-19. [Link](https://finance.yahoo.com/technology/articles/nvidia-reportedly-wants-first-5-133625484.html)
- [**S92052**](../../sources/bibliography.md#s92052) TrendForce, *NVIDIA Eyes Shift to AI Hardware Rentals for Regional Clouds: What's at Stake for Neoclouds*, 2026-12-11. [Link](https://www.trendforce.com/news/2026/12/11/news-nvidia-eyes-shift-to-ai-hardware-rentals-for-regional-clouds-whats-at-stake-for-neoclouds-and-team-green/)
- [**S92053**](../../sources/bibliography.md#s92053) Yahoo Finance / Investing.com, *NVIDIA got rich selling AI chips; now it wants to rent them*, 2026-12-22. [Link](https://finance.yahoo.com/technology/ai/articles/nvidia-got-rich-selling-ai-173553525.html)
- [**S92076**](../../sources/bibliography.md#s92076) Amazon Web Services, *Amazon EC2 Capacity Blocks for ML pricing*, 2026-12-23. [Link](https://aws.amazon.com/ec2/capacityblocks/pricing/)
- [**S92077**](../../sources/bibliography.md#s92077) Silicon Data, *Silicon Index (GPU rental indices)*, 2026-12-23. [Link](https://www.silicondata.com/products/silicon-index)
- [**S92078**](../../sources/bibliography.md#s92078) Ornn, *Ornn Compute Price Index comparison*, 2026-12-22. [Link](https://data.ornn.com/gpu-cloud-price-comparison)
- [**S92079**](../../sources/bibliography.md#s92079) Compute Census, *GPU prices: median on-demand and reserved rates*, 2026-12-16. [Link](https://computecensus.com/gpu-prices/)
- [**S92080**](../../sources/bibliography.md#s92080) GetDeploying, *NVIDIA Vera Rubin cloud pricing*, 2026-12-23. [Link](https://getdeploying.com/gpus/nvidia-vera-rubin)
- [**S92093**](../../sources/bibliography.md#s92093) Yahoo Finance (Wiltone Asuncion), *Core Scientific has more to lose than CoreWeave as NVIDIA leases Vera Rubin directly*, 2026-12-14. [Link](https://finance.yahoo.com/markets/stocks/articles/forget-coreweave-core-scientific-more-130445799.html)
- [**S92155**](../../sources/bibliography.md#s92155) Investing.com, *AMD at Barclays tech conference: AI demand outruns supply*, 2026-12-09. [Link](https://www.investing.com/news/transcripts/amd-at-barclays-tech-conference-ai-demand-outruns-supply-93CH-5077160)
- [**S92183**](../../sources/bibliography.md#s92183) N Global News, *Google expects to sign more partners to sell its homegrown AI chip, the TPU*, 2026-12-03. [Link](https://nglobenews.com/en/article/us-google-tpu-more-partners-distribution-2026-12-03)
- [**S92230**](../../sources/bibliography.md#s92230) Oracle via Finviz, *Oracle Announces Fiscal Year 2027 Second Quarter Financial Results (release copy)*, 2026-12-14. [Link](https://finviz.com/news/433350/oracle-announces-strong-q2-results-beating-revenue-guidance-by-nearly-1-billion)
- [**S92231**](../../sources/bibliography.md#s92231) Investing.com, *Earnings call transcript: Oracle tops Q2 2027 estimates as cloud growth accelerates*, 2026-12-15. [Link](https://uk.investing.com/news/stock-market-news/earnings-call-transcript-oracle-tops-q2-2027-estimates-as-cloud-growth-accelerates-93CH-5036031)
- [**S92254**](../../sources/bibliography.md#s92254) Yahoo Finance, *Nscale begins managed ramp-down at data center Anthropic promised $45B toward*, 2026-12-10. [Link](https://finance.yahoo.com/technology/article/nscale-begins-managed-ramp-down-at-data-center-anthropic-promised-45b-toward-160310846.html)
