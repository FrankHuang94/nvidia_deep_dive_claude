# Memory, packaging and supply chain: Value chain and corp dev angles

<sub>Layer 03 · Memory, packaging and supply chain · ~12 min read · Last verified: 2026-12-23</sub>

## ⚡ The Executive Take

- **Memory has become the biggest new value pool in an AI rack.** Morgan Stanley estimates memory at ~$2.0M of a ~$7.8M Vera Rubin [NVL72](../../glossary.md#nvl72) (~26%), up from ~$0.37M of ~$4.0M (~9%) for GB300 NVL72 (Est.) [[S330]](../../sources/bibliography.md#s330)[[S331]](../../sources/bibliography.md#s331)[[S332]](../../sources/bibliography.md#s332).
- **Memory makers now out-earn NVIDIA on margin.** Micron reported an 86.7% GAAP gross margin on $63.6B of revenue for its quarter to December 3, 2026 [[S92220]](../../sources/bibliography.md#s92220) and SK hynix an ~80% operating margin in Q3 2026 [[S3502]](../../sources/bibliography.md#s3502), against NVIDIA's 75.0% gross margin in Q2 FY2027 [[S405]](../../sources/bibliography.md#s405) (74.8% in Q3, guided to 71–72% for Q4 partly on memory costs [[S91001]](../../sources/bibliography.md#s91001)).
- **TSMC monetises packaging steadily but less spectacularly.** Its Q3 2026 gross margin was 66.4% [[S3538]](../../sources/bibliography.md#s3538); advanced packaging was ~10% of 2025 revenue [[S3509]](../../sources/bibliography.md#s3509), and CoWoS prices are reported to rise 10–20% (🟡) [[S3510]](../../sources/bibliography.md#s3510).
- **Test and connectivity specialists earn chip-like margins.** Advantest forecasts a 51.9% operating margin for FY2026 [[S3521]](../../sources/bibliography.md#s3521); Astera Labs guides ~72% gross margin [[S3525]](../../sources/bibliography.md#s3525).
- **Rack builders keep crumbs.** An [ODM](../../glossary.md#odm) earns an estimated 1.9% gross margin on a Vera Rubin rack (Est.) [[S332]](../../sources/bibliography.md#s332); Foxconn, with ~40% of AI servers [[S3014]](../../sources/bibliography.md#s3014), reported a ~6.3% company gross margin [[S3522]](../../sources/bibliography.md#s3522).
- **NVIDIA's "M&A" in this layer is contracts, not acquisitions.** It holds $390B of supply commitments [[S92002]](../../sources/bibliography.md#s92002) and on 2026-11-17 funded SPIL packaging and Kinsus substrate expansions [[S91062]](../../sources/bibliography.md#s91062); its relevant deals are the Enfabrica acquihire (>$900M) [[S475]](../../sources/bibliography.md#s475), the Groq licence (~$20B reported) [[S90019]](../../sources/bibliography.md#s90019) and a $5B Intel stake [[S468]](../../sources/bibliography.md#s468).
- **[Q8 · Value pools & M&A angles]** The fastest-growing pools are HBM, a market Micron expects to approach $200B in 2027 [[S92221]](../../sources/bibliography.md#s92221), and packaging; the investable private angles sit in memory tiers outside HBM ([CXL](../../glossary.md#cxl), [SRAM](../../glossary.md#sram), photonic fabrics), where Marvell paid ~$3.25B upfront for Celestial AI [[S2513]](../../sources/bibliography.md#s2513).

![Horizontal bar chart of margins: Micron 86.7% GAAP gross margin (fiscal Q1 2027), SK hynix about 80% operating margin (Q3 2026), NVIDIA 74.8% gross (Q3 FY2027), Astera Labs about 72% gross (guidance), TSMC 66.4% gross (Q3 2026), Advantest 51.9% operating (FY2026 forecast), Foxconn about 6.3% gross (Q2 2025) and rack ODMs an estimated 2.7% (GB300 NVL72) and 1.9% (Vera Rubin NVL72) gross margin on the rack.](../../assets/charts/03-value-chain-margins.svg)

## Who captures the dollars on a rack

Most of a rack dollar flows to NVIDIA, but inside NVIDIA's cost of goods the largest item is no longer silicon: Epoch AI estimates [HBM](../../glossary.md#hbm) at ~45% of a B200's build cost [[S35020]](../../sources/bibliography.md#s35020) and memory at ~63% of AI-chip component spend by Q4 2025 [[S35021]](../../sources/bibliography.md#s35021). The [memory supercycle](../../glossary.md#memory-supercycle) of 2026 (DRAM industry revenue +81% q/q in Q1 2026 to $97B) [[S3518]](../../sources/bibliography.md#s3518) pushed that share higher (cost mechanics in [P5](../../primers/P5-chip-economics-101.md); rack economics in [layer 08](../08-systems-racks-ai-factories/index.md)).

```mermaid
flowchart LR
  HBM["HBM makers<br/>SK hynix · Samsung · Micron"] --> PKG["CoWoS packaging<br/>TSMC + OSATs"]
  FAB["TSMC logic wafers"] --> PKG
  SUB["ABF substrates<br/>Ibiden · Unimicron"] --> PKG
  PKG --> TST["Test<br/>Advantest"]
  TST --> NV["NVIDIA GPU"]
  NV --> ODM["ODM rack build<br/>Foxconn · Quanta · Wistron"]
  ODM --> CSP["Hyperscaler or neocloud"]
  classDef nvidia fill:#5F9E00,color:#ffffff,stroke:#3F6B00
  class NV nvidia
```

![Stacked bar chart of estimated NVL72 rack cost: GB300 NVL72 $3.99M with GPUs $2.52M and memory $0.37M (9%); Vera Rubin NVL72 $7.80M with GPUs $3.96M and memory $2.00M (26%), a 5.4-fold rise in memory dollars per rack.](../../assets/charts/03-memory-share-of-rack-bom.svg)

> [!TIP]
> **Worked example — gross profit per Vera Rubin rack, by link (🔴 illustrative).** Apply each firm's latest margin to its slice of Morgan Stanley's $7.8M rack [[S332]](../../sources/bibliography.md#s332): GPUs $3.96M × 75% ≈ **$3.0M** to NVIDIA [[S405]](../../sources/bibliography.md#s405); memory $2.0M × ~80% ≈ **$1.6M** to memory makers [[S3502]](../../sources/bibliography.md#s3502); ODM 1.9% × $7.8M ≈ **$0.15M** [[S332]](../../sources/bibliography.md#s332). Company margins are only proxies, but memory makers now capture roughly half NVIDIA's gross profit per rack. Morgan Stanley also estimates the rack at ~$6.7M if the buyer sources [SOCAMM](../../glossary.md#socamm) memory directly [[S332]](../../sources/bibliography.md#s332), ~$1.1M of pass-through that inflates the invoice without adding margin.

| Link | Main players | Margin signal | Pricing power, 2026 |
|---|---|---|---|
| HBM / DRAM | SK hynix, Samsung, Micron | 80–87% [[S3502]](../../sources/bibliography.md#s3502)[[S92220]](../../sources/bibliography.md#s92220) | High: Micron's 2027 HBM sold out at fixed prices [[S92221]](../../sources/bibliography.md#s92221); 14 [long-term agreements](../../glossary.md#long-term-agreement) at SK hynix [[S3503]](../../sources/bibliography.md#s3503); HBM4 forecast at $3.00–5.50/Gb in 2027 vs ≥$2.05 in 2026 🟡 [[S91063]](../../sources/bibliography.md#s91063) |
| Foundry + [CoWoS](../../glossary.md#cowos) | TSMC | 66.4% gross [[S3538]](../../sources/bibliography.md#s3538) | Rising: CoWoS wafer prices near 7 nm logic levels [[S3509]](../../sources/bibliography.md#s3509); rises of up to 20% reportedly under consideration 🟡 [[S91067]](../../sources/bibliography.md#s91067) |
| OSAT | ASE/SPIL, Amkor | No margin data; NVIDIA-funded scale: SPIL "multibillion-dollar" expansion (~3× by mid-2029), Amkor ~$3B deals [[S91062]](../../sources/bibliography.md#s91062) | Growing: TSMC outsourcing more of the CoW step [[S3003]](../../sources/bibliography.md#s3003) |
| [ABF substrates](../../glossary.md#abf-substrate), PCB | Ibiden, Unimicron and others | No margin data; Kinsus to raise NVIDIA-dedicated ABF capacity >3.5× (2H 2027); NVIDIA targets 2.5× substrates in three years [[S91062]](../../sources/bibliography.md#s91062) | Rising content per Rubin rack [[S332]](../../sources/bibliography.md#s332); buyers offer [prepayments](../../glossary.md#prepayment) [[S3532]](../../sources/bibliography.md#s3532) |
| Test | Advantest | 51.9% operating (FY2026 forecast) [[S3521]](../../sources/bibliography.md#s3521) | High in SoC testers |
| Rack integration | Foxconn, Quanta, Wistron | ~2% on the rack (Est.) [[S332]](../../sources/bibliography.md#s332) | Low |

![Sankey diagram of estimated value flows for a GB300 NVL72 rack plus its share of network: of about $4.8M, NVIDIA GPU gross profit about $2.27M, TSMC logic wafers about $0.14M and CoWoS-L packaging about $0.09M, HBM makers about $0.31M, LPDDR5X about $0.06M, other rack content about $0.94M, liquid cooling $0.05M, ODM margin about $0.11M and scale-out networking and storage about $0.8M.](../../assets/charts/03-supply-chain-value-sankey.svg)

<details>
<summary>🔧 Under the hood: why memory margins can exceed NVIDIA's</summary>

DRAM is normally a commodity with boom-bust margins. In 2026 conventional DRAM contract prices rose 93–98% in one quarter [[S3518]](../../sources/bibliography.md#s3518), and another 10–15% q/q in Q4 2026 🟡 [[S91066]](../../sources/bibliography.md#s91066) (TrendForce expects only 3–8% in Q1 2027 🟡 [[S92229]](../../sources/bibliography.md#s92229)), because HBM consumes far more wafer area per bit, Micron says about 3× DDR5's for [HBM3E](../../glossary.md#hbm3e) [[S3006]](../../sources/bibliography.md#s3006). Every HBM wafer start removes conventional supply, so prices rise across the product line. Memory margins are cyclical, which matters for anyone underwriting long-term supply contracts.

</details>

## Private companies worth knowing (public information only)

| Company | What it does | Stage / last public funding | Why it matters |
|---|---|---|---|
| Panmnesia | CXL 3.x switch silicon and IP for [memory pooling](../../glossary.md#memory-pooling) | Series A >$60M (Nov 2024); valuation >$250M [[S3523]](../../sources/bibliography.md#s3523) | A capacity tier outside HBM for KV cache and large models |
| d-Matrix | SRAM plus LPDDR in-memory-compute inference cards | Series C $275M at $2B (Nov 2025) [[S2511]](../../sources/bibliography.md#s2511) | Memory-centric inference without HBM [[S170]](../../sources/bibliography.md#s170); next chip Raptor stacks 3D DRAM under compute (racks Q4 2027, vendor claims) 🟡 [[S91059]](../../sources/bibliography.md#s91059) |
| SambaNova | Three-tier memory: SRAM, 64 GB HBM, up to 1.5 TB DDR [[S168]](../../sources/bibliography.md#s168) | Series F: $969.5M sold (Dec 2026) [[S92196]](../../sources/bibliography.md#s92196), after Intel talks at ~$1.6B incl. debt stalled [[S2512]](../../sources/bibliography.md#s2512) | Tiering proof point with fresh capital; SN50 to ship in Supermicro systems 🟡 [[S91061]](../../sources/bibliography.md#s91061) |
| Lightmatter | Photonic interconnect | $400M Series D at $4.4B (Oct 2024) [[S2510]](../../sources/bibliography.md#s2510) | Optical links could separate memory from compute |
| Groq (GroqCloud) | SRAM-based LPU cloud, after licensing to NVIDIA | ~$20B NVIDIA licence (reported) [[S90019]](../../sources/bibliography.md#s90019); sought a round at $8B pre-money (Nov 2026), not closed by 2026-12-23 🟡 [[S91056]](../../sources/bibliography.md#s91056) | Shows the price NVIDIA pays to absorb an alternative memory architecture |

> [!TIP]
> **Worked example — what a memory tier adds.** Enfabrica's EMFASYS claims up to 18 TB of DDR5 behind one Ethernet-attached appliance [[S3526]](../../sources/bibliography.md#s3526), the HBM capacity of ~62 Rubin GPUs (18,000 ÷ 288 GB) [[S100]](../../sources/bibliography.md#s100), at DDR5 rather than HBM bandwidth. For rarely read [KV cache](../../glossary.md#kv-cache), such a tier can beat buying GPUs for their memory; the vendor claims up to 50% lower cost per token [[S3526]](../../sources/bibliography.md#s3526). See also [Memory tiering and Rubin CPX](memory-tiering-and-rubin-cpx.md).

Public peers to watch: Astera Labs ([PCIe](../../glossary.md#pcie)/CXL connectivity; Q2 2026 revenue $392M, +104% y/y) [[S3524]](../../sources/bibliography.md#s3524) and Cerebras (public since May 2026) [[S2504]](../../sources/bibliography.md#s2504).

## M&A history in this layer

| Date | Deal | Value | Relevance | Source |
|---|---|---|---|---|
| 2025-09 | NVIDIA acquihire and licence: Enfabrica | >$900M (reported) | SuperNIC plus EMFASYS: up to 18 TB of CXL memory over Ethernet | [[S475]](../../sources/bibliography.md#s475)[[S3526]](../../sources/bibliography.md#s3526) |
| 2025-09 | NVIDIA equity: Intel | $5B | Option on a US foundry and EMIB packaging partner | [[S468]](../../sources/bibliography.md#s468) |
| 2025-10 | OpenAI letters of intent with Samsung, SK hynix | non-binding | Buyers contracting memory directly | [[S3535]](../../sources/bibliography.md#s3535) |
| 2025-12 | NVIDIA licence and team hire: Groq | ~$20B (reported) | SRAM inference without HBM | [[S90019]](../../sources/bibliography.md#s90019) |
| 2026-02 | Marvell acquires Celestial AI | ~$3.25B upfront + earn-outs | Photonic memory fabric | [[S2513]](../../sources/bibliography.md#s2513) |
| 2026-03 | AMD–Samsung HBM4 MOU | n/a | Supply priority as a deal currency | [[S3511]](../../sources/bibliography.md#s3511) |
| 2026-11 | NVIDIA supplier commitments: SPIL, Kinsus, Samsung Electro-Mechanics, Amkor | "Multibillion-dollar" (SPIL); ~$3B (Amkor) | Packaging and substrate capacity bought by contract | [[S91062]](../../sources/bibliography.md#s91062) |

> [!TIP]
> **Worked example — prepay or buy?** Celestial AI's ~$3.25B upfront [[S2513]](../../sources/bibliography.md#s2513) equals about 0.8% of NVIDIA's $390B commitments [[S92002]](../../sources/bibliography.md#s92002). For a challenger, the same ~$3.25B could instead prepay roughly 210,000 Rubin-class HBM sets (288 GB at Bernstein's ~$53/GB 2027 forecast, ~$15K each) [[S333]](../../sources/bibliography.md#s333) (🔴 repo calc). At today's memory margins, securing supply may buy more competitiveness than acquiring a memory-architecture start-up.

**[Q8 · Value pools & M&A angles]** The largest incremental pools sit with memory makers and TSMC; they are not acquirable, so the angles are contracts (prepayments, LTAs, co-designed custom HBM base dies) and minority stakes in memory-tier start-ups.

## 🎯 Corp Dev Lens

1. For LPDDR-heavy inference such as AI200's 768 GB per card [[S173]](../../sources/bibliography.md#s173), at what bandwidth per gigabyte does [LPDDR](../../glossary.md#lpddr) beat HBM on cost per token?
2. Would a stake in a CXL switch or memory-fabric company (Panmnesia, or partnership with Astera Labs) give a challenger a capacity tier that NVIDIA's HBM-only package lacks?
3. At ~$2–3B entry valuations (d-Matrix, Celestial AI), do SRAM and photonic memory architectures look like buy, partner or watch?
4. Is capital better spent on supply prepayments and LTAs with memory makers earning 80%+ margins, or on equity in them?
5. Could co-designing a custom HBM base die with SK hynix, Samsung or TSMC [[S3011]](../../sources/bibliography.md#s3011)[[S3008]](../../sources/bibliography.md#s3008) deliver near-memory compute benefits like those AI250 claims [[S173]](../../sources/bibliography.md#s173)?

## 📚 Sources

<!-- Auto-generated from the [S…] citations on this page by `make build`. Edit sources/registry/*.csv, not this list. -->

- [**S100**](../../sources/bibliography.md#s100) NVIDIA Technical Blog, *Inside the NVIDIA Vera Rubin Platform: Six New Chips, One AI Supercomputer*, 2026-01-05. [Link](https://developer.nvidia.com/blog/inside-the-nvidia-rubin-platform-six-new-chips-one-ai-supercomputer/)
- [**S168**](../../sources/bibliography.md#s168) arXiv 2405.07518 (Raghu Prabhakar et al.), *SambaNova SN40L: Scaling the AI Memory Wall with Dataflow and Composition of Experts*, 2024-05-13. [Link](https://arxiv.org/abs/2405.07518)
- [**S170**](../../sources/bibliography.md#s170) d-Matrix, *d-Matrix Corsair inference platform*, 2024-11-19. [Link](https://www.d-matrix.ai/product/)
- [**S173**](../../sources/bibliography.md#s173) Qualcomm, *Qualcomm Unveils AI200 and AI250 - Redefining Rack-Scale Data Center Inference*, 2025-10-27. [Link](https://www.qualcomm.com/news/releases/2025/10/qualcomm-unveils-ai200-and-ai250-redefining-rack-scale-data-cent)
- [**S330**](../../sources/bibliography.md#s330) PC Gamer, *A single Nvidia Vera Rubin rack is estimated to cost $7,803,148 with over $2 million of that figure spent on memory alone*, 2026-05. [Link](https://pcgamer.com/hardware/a-single-nvidia-vera-rubin-rack-is-estimated-to-cost-usd7-803-148-with-over-usd2-million-of-that-figure-spent-on-memory-alone)
- [**S331**](../../sources/bibliography.md#s331) Wccftech, *NVIDIA's Vera Rubin rack hit with 435% memory price surge, pushing HBM4 & LPDDR5X bill to $2M of $7.8M total*, 2026-05. [Link](https://wccftech.com/nvidia-vera-rubin-rack-hit-with-memory-price-surge-pushing-hbm4-lpddr5x-bill-to-2m-of-7-8m-total/)
- [**S332**](../../sources/bibliography.md#s332) Tiger Brokers (iTiger), *Morgan Stanley's BOM analysis of NVIDIA's Rubin: GPU share declines; PCB, MLCC and ABF substrate values soar*, 2026-05-20. [Link](https://www.itiger.com/news/1188068712)
- [**S333**](../../sources/bibliography.md#s333) Wccftech, *Bernstein warns NVIDIA's Vera Rubin racks will hit $9.1 million as HBM4 prices triple to $53 per gigabyte*, 2026-07. [Link](https://wccftech.com/bernstein-warns-nvidias-vera-rubin-racks-will-hit-9-1-million-as-hbm4-prices-triple-to-53-per-gigabyte/)
- [**S405**](../../sources/bibliography.md#s405) NVIDIA Corporation via SEC EDGAR, *NVIDIA Announces Financial Results for Second Quarter Fiscal 2027 (Form 8-K exhibit 99.1)*, 2026-08-26. [Link](https://www.sec.gov/Archives/edgar/data/0001045810/000104581026000073/q2fy27pr.htm)
- [**S468**](../../sources/bibliography.md#s468) NVIDIA Newsroom, *NVIDIA and Intel to Develop AI Infrastructure and Personal Computing Products*, 2025-09-18. [Link](https://nvidianews.nvidia.com/news/nvidia-and-intel-to-develop-ai-infrastructure-and-personal-computing-products)
- [**S475**](../../sources/bibliography.md#s475) CNBC, *Nvidia spends over $900 million on Enfabrica CEO, AI startup technology*, 2025-09-18. [Link](https://www.cnbc.com/technology/)
- [**S2504**](../../sources/bibliography.md#s2504) TechCrunch, *Cerebras raises $5.5B kicking off 2026's IPO season with a bang*, 2026-05-14. [Link](https://techcrunch.com/2026/05/14/cerebras-raises-5-5b-kicking-off-2026s-ipo-season-with-a-bang)
- [**S2510**](../../sources/bibliography.md#s2510) Bloomberg, *Photonic Computing Startup Lightmatter Reaches $4.4 Billion Valuation*, 2024-10-16. [Link](https://www.bloomberg.com/news/articles/2024-10-16/photonic-computing-startup-lightmatter-reaches-4-4-billion-valuation)
- [**S2511**](../../sources/bibliography.md#s2511) Converge Digest, *d-Matrix raises $275 million to accelerate the age of AI inference*, 2025-11-12. [Link](https://convergedigest.com/d-matrix-raises-275-million-to-accelerate-the-age-of-ai-inference/)
- [**S2512**](../../sources/bibliography.md#s2512) Verdict, *Intel pursues SambaNova acquisition amid AI expansion plans*, 2025-12. [Link](https://www.verdict.co.uk/intel-sambanova-acquisition/)
- [**S2513**](../../sources/bibliography.md#s2513) Business Wire (Marvell), *Marvell Completes Acquisition of Celestial AI*, 2026-02-02. [Link](https://www.businesswire.com/news/home/20260201331090/en/marvell-completes-acquisition-of-celestial-ai)
- [**S3003**](../../sources/bibliography.md#s3003) TrendForce, *TSMC reportedly expands outsourcing of key CoWoS front-end step to OSATs amid rising NVIDIA and ASIC demand*, 2026-08-05. [Link](https://www.trendforce.com/news/2026/08/05/news-tsmc-reportedly-expands-outsourcing-of-key-cowos-front-end-step-to-osats-amid-rising-nvidia-asic-demand/)
- [**S3006**](../../sources/bibliography.md#s3006) Tom's Hardware, *Micron says the silicon gap between HBM and DDR5 is widening with every generation*, 2026-08. [Link](https://www.tomshardware.com/tech-industry/semiconductors/micron-says-the-silicon-gap-between-hbm-and-ddr5-is-widening-with-every-generation)
- [**S3008**](../../sources/bibliography.md#s3008) TrendForce, *TSMC unveils custom C-HBM4E details: N3P logic dies reportedly target 2x efficiency gain*, 2025-12-01. [Link](https://www.trendforce.com/news/2025/12/01/news-tsmc-unveils-custom-c-hbm4e-details-n3p-logic-dies-reportedly-target-2x-efficiency-gain/)
- [**S3011**](../../sources/bibliography.md#s3011) TrendForce, *Samsung's custom HBM4E design reportedly aimed for mid-2026, parallels SK hynix and Micron*, 2026-01-23. [Link](https://www.trendforce.com/news/2026/01/23/news-samsungs-custom-hbm4e-design-reportedly-aimed-for-mid-2026-parallels-sk-hynix-and-micron/)
- [**S3014**](../../sources/bibliography.md#s3014) Focus Taiwan (CNA), *Foxconn expects AI server rack shipments to double in 2026*, 2026-03-16. [Link](https://focustaiwan.tw/business/202603160022)
- [**S3502**](../../sources/bibliography.md#s3502) The Korea Times, *SK hynix logs record Q3 operating profit*, 2026-10-28. [Link](https://www.koreatimes.co.kr/business/companies/20261028/sk-hynix-logs-record-q3-operating-profit-of-628-bil)
- [**S3503**](../../sources/bibliography.md#s3503) SammyFans, *SK hynix Q3 margin hits record 80%, secures 14 LTAs with memory supply booked to 2029*, 2026-10-28. [Link](https://www.sammyfans.com/2026/10/28/sk-hynix-q3-margin-hits-record-80-secures-14-ltas-with-memory-supply-booked-to-2029/amp/)
- [**S3509**](../../sources/bibliography.md#s3509) TrendForce, *TSMC CoWoS wafer ASP reportedly nears 7nm levels, advanced packaging poised to become a key profit driver*, 2026-04-28. [Link](https://www.trendforce.com/news/2026/04/28/news-tsmc-cowos-wafer-asp-reportedly-nears-7nm-levels-advanced-packaging-poised-to-become-a-key-profit-driver/)
- [**S3510**](../../sources/bibliography.md#s3510) AI Weekly, *TSMC mulls up to 20% CoWoS hike and 2027 wafer price rise*, 2026. [Link](https://aiweekly.co/alerts/tsmc-mulls-up-to-20-cowos-hike-and-2027-wafer-price-rise)
- [**S3511**](../../sources/bibliography.md#s3511) ITPro, *AMD and Samsung forge closer ties on AI memory, potential foundry deal*, 2026-03. [Link](https://itpro.com/hardware/amd-and-samsung-forge-closer-ties-on-ai-memory-potential-foundry-deal)
- [**S3518**](../../sources/bibliography.md#s3518) Tiger Brokers (iTiger), *DRAM industry revenue soars 81% to $97 billion in Q1 amid accelerating price hikes (TrendForce)*, 2026-06. [Link](https://www.itiger.com/hans/news/1108307708)
- [**S3521**](../../sources/bibliography.md#s3521) Advantest Corporation, *Advantest Q2 FY2026 financial results briefing (notes)*, 2026-10-28. [Link](https://www.advantest.com/document/ja/investors/ir-library/result/JE_BIZ_261028_note.pdf)
- [**S3522**](../../sources/bibliography.md#s3522) AI CERTS News, *Foxconn results and AI server margin pressure*, 2026. [Link](https://www.aicerts.ai/news/?p=29781)
- [**S3523**](../../sources/bibliography.md#s3523) Blocks and Files, *Panmnesia scores $60M to push CXL switch chip designs*, 2024-11-25. [Link](https://www.blocksandfiles.com/ai-ml/2024/11/25/panmnesia-scores-60m-to-push-cxl-switch-chip-designs/1611800)
- [**S3524**](../../sources/bibliography.md#s3524) Dealroom, *Astera Labs revenue doubles to $392M as new investors pile in*, 2026-08. [Link](https://dealroom.co/news/147670-astera-labs-revenue-doubles-to-392m-as-new-investors-pile-in/)
- [**S3525**](../../sources/bibliography.md#s3525) TS2 Tech, *Astera Labs climbs after hours as Q3 revenue forecast beats consensus*, 2026-08. [Link](https://ts2.tech/en/astera-labs-nasdaqalab-climbs-in-after-hours-as-q3-revenue-forecast-beats-consensus-by-32/)
- [**S3526**](../../sources/bibliography.md#s3526) Tom's Hardware, *NVIDIA-backed startup invents Ethernet memory pool to help power AI (Enfabrica EMFASYS)*, 2025-07-29. [Link](https://www.tomshardware.com/tech-industry/nvidia-backed-startup-invents-ethernet-memory-pool-to-help-power-ai-claims-it-can-add-up-to-18tb-of-ddr5-capacity-for-large-scale-inference-workloads-and-reduce-per-token-generation-costs-by-up-to-50-percent)
- [**S3532**](../../sources/bibliography.md#s3532) Tom's Hardware, *Intel reportedly in talks with Google and Amazon over advanced packaging*, 2026. [Link](https://www.tomshardware.com/tech-industry/semiconductors/intel-reportedly-in-talks-with-google-and-amazon-over-advanced-packaging)
- [**S3535**](../../sources/bibliography.md#s3535) TechCrunch, *OpenAI ropes in Samsung and SK hynix to source memory chips for Stargate*, 2025-10-01. [Link](https://techcrunch.com/2025/10/01/openai-ropes-in-samsung-sk-hynix-to-source-memory-chips-for-stargate)
- [**S3538**](../../sources/bibliography.md#s3538) TSMC, *TSMC reports third quarter 2026 results*, 2026-10. [Link](https://pr.tsmc.com/english/news/3346)
- [**S35020**](../../sources/bibliography.md#s35020) Epoch AI, *NVIDIA's B200 costs around $6,400 to produce, with memory accounting for half*, 2025-12. [Link](https://epoch.ai/data-insights/b200-cost-breakdown)
- [**S35021**](../../sources/bibliography.md#s35021) Epoch AI, *Memory has grown to nearly two-thirds of AI chip component costs*, 2026-05-21. [Link](https://epoch.ai/data-insights/ai-chip-component-cost-shares)
- [**S90019**](../../sources/bibliography.md#s90019) TechSpot, *Nvidia's $20 billion Groq deal looks a lot like an acquisition*, 2025-12. [Link](https://www.techspot.com/news/110723-nvidia-20-billion-groq-deal-looks-lot-like.html)
- [**S91001**](../../sources/bibliography.md#s91001) NVIDIA Newsroom, *NVIDIA Announces Financial Results for Third Quarter Fiscal 2027*, 2026-11-17. [Link](https://nvidianews.nvidia.com/news/nvidia-announces-financial-results-for-third-quarter-fiscal-2027)
- [**S91056**](../../sources/bibliography.md#s91056) Bloomberg, *Neocloud Groq Aims to Double Value to $8 Billion Amid AI Selloff*, 2026-11-06. [Link](https://www.bloomberg.com/news/articles/2026-11-06/neocloud-groq-aims-to-double-value-to-8-billion-amid-ai-selloff)
- [**S91059**](../../sources/bibliography.md#s91059) SiliconANGLE, *Raptor chip stacks 3D DRAM to tackle inference memory limits*, 2026-11-19. [Link](https://siliconangle.com/2026/11/19/raptor-chip-stacks-3d-dram-tackle-inference-memory-limits-sc26/)
- [**S91061**](../../sources/bibliography.md#s91061) DatacenterDynamics, *SambaNova partners with Supermicro for SN50 RDU deployments*, 2026-11-03. [Link](https://www.datacenterdynamics.com/en/news/sambanova-partners-with-supermicro-for-sn50-rdu-deployments/)
- [**S91062**](../../sources/bibliography.md#s91062) NVIDIA Newsroom, *NVIDIA Expands Commitments With Supply Chain Partners to Support AI Infrastructure Buildout*, 2026-11-17. [Link](https://nvidianews.nvidia.com/news/nvidia-expands-commitments-with-supply-chain-partners-to-support-ai-infrastructure-buildout)
- [**S91063**](../../sources/bibliography.md#s91063) Tech Times, *HBM4 Memory Price Forecast: TrendForce Sees $3 to $5.50 Per Gigabit Next Year*, 2026-11-18. [Link](https://www.techtimes.com/articles/331031/20261118/hbm4-memory-price-forecast-trendforce-sees-3-550-per-gigabit-next-year-205-now.htm)
- [**S91066**](../../sources/bibliography.md#s91066) TechRadar, *Memory price skyrockets as demand for AI data centers drives 369% year-over-year surge*, 2026-11. [Link](https://www.techradar.com/pro/memory-price-skyrockets-as-demand-for-ai-data-centers-drives-369-percent-year-over-year-surge)
- [**S91067**](../../sources/bibliography.md#s91067) TrendForce, *TSMC Reportedly Eyes 20% CoWoS Price Hike…*, 2026-10-27. [Link](https://www.trendforce.com/news/2026/10/27/news-tsmc-reportedly-eyes-20-cowos-price-hike-skips-equipment-price-renegotiations-amid-ai-demand-surge/)
- [**S92002**](../../sources/bibliography.md#s92002) U.S. SEC (EDGAR), *NVIDIA Form 10-Q for the quarter ended October 25, 2026 (Q3 FY2027)*, 2026-12-09. [Link](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000101/nvda-20261025.htm)
- [**S92196**](../../sources/bibliography.md#s92196) U.S. SEC (EDGAR), *SambaNova Systems Form D (Series F)*, 2026-12-04. [Link](https://www.sec.gov/Archives/edgar/data/1733073/000173307326000002/primary_doc.xml)
- [**S92220**](../../sources/bibliography.md#s92220) U.S. SEC (EDGAR), *Micron Form 8-K exhibit 99.1: fiscal Q1 2027 results*, 2026-12-17. [Link](https://www.sec.gov/Archives/edgar/data/0000723125/000072312526000042/a2027q1ex991-pressrelease.htm)
- [**S92221**](../../sources/bibliography.md#s92221) Micron Technology, *Micron fiscal Q1 2027 prepared remarks (PDF)*, 2026-12-17. [Link](https://s25.q4cdn.com/621799436/files/doc_financials/2027/q1/Q1FY27-Prepared-Remarks.pdf)
- [**S92229**](../../sources/bibliography.md#s92229) vlsi.kr, *TrendForce cuts 2027 memory demand forecast (summary of TrendForce report)*, 2026-12-21. [Link](https://www.vlsi.kr/en/trendforce-2027-memory-demand-cut-en/)
