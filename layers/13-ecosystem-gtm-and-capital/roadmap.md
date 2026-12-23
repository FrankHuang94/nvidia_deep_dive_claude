# Ecosystem, go-to-market and capital: Roadmap

<sub>Layer 13 · Ecosystem, go-to-market and capital · ~11 min read · Last verified: 2026-12-23</sub>

## ⚡ The Executive Take

- **Latest markers:** at GTC DC (2026-12-01 to 12-03) Ian Buck gave the keynote in Huang's place, with the Kyber Galaxy orbital rack (launches planned from 2027 🔴), the Vera RTX PRO Server and a Cerebras partnership [[S90047]](../../sources/bibliography.md#s90047)[[S91017]](../../sources/bibliography.md#s91017)[[S91019]](../../sources/bibliography.md#s91019)[[S91020]](../../sources/bibliography.md#s91020). On 2026-12-10 NVIDIA said regional clouds can only rent Vera Rubin [[S92017]](../../sources/bibliography.md#s92017), and on 2026-12-21 the European Commission took up the Hugging Face deal [[S92038]](../../sources/bibliography.md#s92038).
- **2026–2029 is a calendar of contract tranches.** AMD's first 1 GW for OpenAI starts in H2 2026, Broadcom's 10 GW runs H2 2026 to 2029, Anthropic's next multi-GW TPU block starts in 2027, and Microsoft's Maia goes multi-gigawatt from 2027 [[S13506]](../../sources/bibliography.md#s13506)[[S174]](../../sources/bibliography.md#s174)[[S655]](../../sources/bibliography.md#s655)[[S90045]](../../sources/bibliography.md#s90045).
- **NVIDIA's own commitments run longer still.** The CoreWeave [capacity backstop](../../glossary.md#capacity-backstop) lasts to 2032-04-13, and the financing platforms announced in August 2026 are memoranda of understanding awaiting final agreements 🟡 [[S90067]](../../sources/bibliography.md#s90067)[[S12528]](../../sources/bibliography.md#s12528). A first loan under them, ~$17B for Anthropic with NVIDIA covering up to 25% of losses, is in talks 🟡 [[S92048]](../../sources/bibliography.md#s92048)[[S92073]](../../sources/bibliography.md#s92073).
- **Regulators have open files.** China's SAMR issued a preliminary finding in September 2025 that NVIDIA breached its Mellanox approval conditions; the US DOJ opened a probe in 2024; neither has a public 2026 resolution 🔴 [[S9505]](../../sources/bibliography.md#s9505)[[S9503]](../../sources/bibliography.md#s9503)[[S9504]](../../sources/bibliography.md#s9504). Separately, a congressional inquiry into alleged diversion of NVIDIA chips to China is open, and after Huang's resignation (2026-11-12) and reinstatement (2026-11-23) the board formed a National Security and Export Control Committee 🟡 [[S91014]](../../sources/bibliography.md#s91014)[[S91007]](../../sources/bibliography.md#s91007)[[S91008]](../../sources/bibliography.md#s91008)[[S91050]](../../sources/bibliography.md#s91050). The December 10-Q disclosed four material weaknesses in controls, with no restatement, and a separate investigation by independent directors 🟢 [[S92002]](../../sources/bibliography.md#s92002); S&P then cut its rating to AA− 🟡 [[S92242]](../../sources/bibliography.md#s92242).
- **The portfolio now moves earnings.** NVIDIA booked $23.7B of net equity gains in H1 FY2027, largely [mark-to-market](../../glossary.md#mark-to-market); they can reverse [[S90072]](../../sources/bibliography.md#s90072).
- **[Q7 · Roadmap & what changes the picture]** Three things would change it: antitrust action against investments-for-allocation, a turn in the [hyperscaler](../../glossary.md#hyperscaler) capex cycle, and write-downs on private stakes.

```mermaid
gantt
    title Ecosystem and capital roadmap 2024-2029 (🟢 confirmed · 🟡 reported · 🔴 speculative)
    dateFormat YYYY-MM
    axisFormat %Y
    tickInterval 12month
    section NVIDIA capital and ecosystem
    CoreWeave backstop (runs to Apr 2032) 🟢   :2025-09, 2029-12
    Anthropic up to 1 GW 🟢                    :2026-01, 2027-12
    OpenAI ~$30B equity closed 🟡              :2026-02, 2026-04
    Financing platforms, final terms 🟡        :2026-08, 2027-06
    GTC DC keynote 🟢                          :2026-12, 2027-01
    Hugging Face close, needs EU clearance 🟡  :2026-12, 2027-06
    Vera Rubin rentals to regional clouds 🟢   :2026-12, 2029-12
    GTC 2027, San Jose 🟢                      :2027-03, 2027-04
    HUMAIN 70 MW Vera Rubin 🟡                 :2027-06, 2028-06
    section Rival ecosystem deals
    AMD to OpenAI first 1 GW 🟢                :2026-07, 2027-06
    AMD to OpenAI up to 6 GW 🟡                :2027-06, 2029-12
    AMD to Anthropic 2 GW 🔴                   :2026-10, 2028-06
    Broadcom to OpenAI 10 GW 🟢                :2026-07, 2029-12
    Anthropic multi-GW TPU 🟢                  :2027-01, 2028-12
    Microsoft Maia multi-GW 🟡                 :2027-01, 2028-12
    Qualcomm AI200 then AI250 🟢               :2026-01, 2027-12
    Qualcomm C1000 at Meta 🟢                  :2028-07, 2029-06
    section Regulatory
    SAMR Mellanox probe open 🟡                :2024-12, 2026-12
    DOJ probe status unclear 🔴                :2024-08, 2026-12
    Intel 14A customer decisions 🟡            :2026-07, 2027-03
```

<sub>Sources per row in the table below; the OpenAI equity bar: ~$30B direct investment replacing the LOI [[S90015]](../../sources/bibliography.md#s90015)[[S13526]](../../sources/bibliography.md#s13526).</sub>

| Item | Window | Status | Confidence | Source |
|---|---|---|---|---|
| GTC DC keynote | 2026-12-01 | held; Ian Buck keynoted in Huang's place | 🟢 | [[S90047]](../../sources/bibliography.md#s90047)[[S91020]](../../sources/bibliography.md#s91020) |
| Hugging Face acquisition, ~$12.9B | target H1 2027 | EU review accepted 2026-12-21; cannot close before clearance; four US senators asked DOJ to examine it | 🟢 / 🟡 | [[S92038]](../../sources/bibliography.md#s92038)[[S92039]](../../sources/bibliography.md#s92039) |
| Vera Rubin rental-only for regional clouds | from 2026-12-10 | in force; "regional" not defined | 🟢 / 🔴 | [[S92017]](../../sources/bibliography.md#s92017)[[S92052]](../../sources/bibliography.md#s92052) |
| GTC 2027, San Jose | 2027-03-15 to 03-18 | dates set | 🟢 | [[S92043]](../../sources/bibliography.md#s92043) |
| NVIDIA–Anthropic up to 1 GW, up to $10B | 2026 onward | announced; ~$10B of Class N shares at the 2026-11-18 IPO reported | 🟢 / 🟡 | [[S469]](../../sources/bibliography.md#s469)[[S91024]](../../sources/bibliography.md#s91024) |
| Financing platforms with six asset managers (>$500B target) | from Aug 2026 | MOUs; first loan (~$17B, Anthropic) in talks | 🟡 | [[S12528]](../../sources/bibliography.md#s12528)[[S92048]](../../sources/bibliography.md#s92048) |
| HUMAIN 84 MW (~27k GPUs) then 70 MW of Vera Rubin | now; from mid-2027 | announced | 🟡 | [[S13516]](../../sources/bibliography.md#s13516) |
| CoreWeave backstop, up to $6.3B | to 2032-04-13 | active | 🟢 | [[S90067]](../../sources/bibliography.md#s90067) |
| AMD–OpenAI first 1 GW of MI450, warrant tranche 1 | H2 2026 | shipping since Q3 2026; first GW not confirmed as deployed | 🟢 / 🟡 | [[S13506]](../../sources/bibliography.md#s13506)[[S92155]](../../sources/bibliography.md#s92155) |
| AMD–Anthropic up to $5B, 2 GW Helios | 2026 onward | announced; Anthropic's S-1 lists Helios supply with no fixed amount | 🟡 | [[S9538]](../../sources/bibliography.md#s9538)[[S91096]](../../sources/bibliography.md#s91096) |
| Broadcom–OpenAI 10 GW custom accelerators | H2 2026 – 2029 | announced | 🟢 | [[S174]](../../sources/bibliography.md#s174) |
| Anthropic multi-GW TPU expansion | from 2027 | announced; S-1: Broadcom TPU leases $161.2B, Google ≥ $121.3B | 🟢 | [[S655]](../../sources/bibliography.md#s655)[[S91096]](../../sources/bibliography.md#s91096) |
| Qualcomm–Modular | closed 2026-07-29 | closed | 🟢 | [[S9511]](../../sources/bibliography.md#s9511) |
| Qualcomm C1000 at Meta | H2 2028 | announced | 🟢 | [[S90058]](../../sources/bibliography.md#s90058) |
| SAMR Mellanox probe | since Dec 2024 | preliminary finding | 🟡 | [[S9505]](../../sources/bibliography.md#s9505) |

## How the roadmap reads in a capital layer

Here a roadmap is a schedule of **obligations and options**: tranches that vest per gigawatt, backstops that trigger on unsold capacity, stakes repriced by funding rounds. For each, ask who carries the risk if demand slows.

![Grouped bar chart comparing NVIDIA's year-to-date cash uses. H1 FY2026: buybacks and dividends $24.3B, equity purchases $1.2B (5%). H1 FY2027: buybacks and dividends $46.0B, equity purchases $42.4B (92%), led by the ~$30B OpenAI stake. Nine months of FY2027: $74.1B and $58.1B (78%). Net gains on equity securities in H1 FY2027 were $23.7B, largely unrealised, and further equity commitments were $20B at October 2026.](../../assets/charts/13-equity-vs-shareholder-returns.svg)

> [!TIP]
> **Worked example — what a 30% markdown of private stakes would do.** NVIDIA held $65.5B of non-marketable equity in October 2026 🟢, up from $51.2B in July [[S92002]](../../sources/bibliography.md#s92002)[[S90072]](../../sources/bibliography.md#s90072). A 30% markdown, the kind of reset a down round or a stalled lab could cause, is ~$19.7B of losses through other income, about 30% of Q3 FY2027 net income of $65.3B [[S92002]](../../sources/bibliography.md#s92002). Painful, not existential; the larger risk is that the same shock hits those customers' GPU orders.

<details>
<summary>🔧 Under the hood: where these items show up in the filings</summary>

Private stakes appear as non-marketable equity securities, measured at cost and adjusted for observable price changes; listed stakes (Intel, Nokia, Synopsys, CoreWeave) are marked to market every quarter [[S90072]](../../sources/bibliography.md#s90072)[[S90073]](../../sources/bibliography.md#s90073). The backstop and multi-year cloud agreements sit in the commitments note, not on the balance sheet: $28B of cloud service commitments, $32B of AI-cloud capacity agreements and guarantees of up to $118.0B in October 2026 [[S92002]](../../sources/bibliography.md#s92002)[[S92003]](../../sources/bibliography.md#s92003). A customer warrant like AMD's is typically recorded as a reduction of revenue as tranches become probable to vest (consideration payable to a customer), so its cost shows up in AMD's reported margins, not in cash (🔴 repo reading of standard US GAAP practice).

</details>

## [Q7 · Roadmap & what changes the picture]

**1. Antitrust action against investments-for-allocation.** Investigators' stated concerns include making it harder to switch suppliers and penalising buyers that do not use NVIDIA exclusively [[S9503]](../../sources/bibliography.md#s9503). A finding that stakes were tied to allocation would constrain the playbook. SAMR penalties could range from 1% to 10% of prior-year China sales [[S9505]](../../sources/bibliography.md#s9505); senators have also questioned the Groq licence as a way around merger review [[S13511]](../../sources/bibliography.md#s13511). Hugging Face is the next test: a full acquisition that needs European Commission clearance [[S92038]](../../sources/bibliography.md#s92038).

**2. A turn in the capex cycle.** NVIDIA beat its Q3 FY2027 guide with $115.8B and guided Q4 to $130.0B ± 3%, again excluding China Data Center compute; it expects ~75% revenue growth in FY2028, last repeated on 2026-12-01 [[S91001]](../../sources/bibliography.md#s91001)[[S91004]](../../sources/bibliography.md#s91004)[[S92034]](../../sources/bibliography.md#s92034). Markets are less sure: in a November 2026 AI-sector selloff, partly on doubts about returns on AI capex, NVIDIA shares fell ~25–27% 🟡 [[S91012]](../../sources/bibliography.md#s91012); they closed at $140.81 on 2026-12-23, ~41% below the October record [[S92030]](../../sources/bibliography.md#s92030)[[S91013]](../../sources/bibliography.md#s91013). TrendForce cut its 2027 AI-server growth forecast to 28–29% 🟡 [[S92234]](../../sources/bibliography.md#s92234).

> [!TIP]
> **Worked example — how much a hyperscaler pause would remove.** Hyperscale customers bought ~$60.1B of NVIDIA's $107.6B Q3 FY2027 Data Center revenue [[S91002]](../../sources/bibliography.md#s91002). A 20% cut in their NVIDIA spend removes ~$12.0B a quarter, most of the ~$14.2B step-up NVIDIA guided from Q3 ($115.8B) to Q4 ($130.0B) [[S91001]](../../sources/bibliography.md#s91001). [Neocloud](../../glossary.md#neocloud) and sovereign buyers cushion that, but NVIDIA has financed many of them.

![Line chart of hyperscaler capital expenditure 2022–2026: Alphabet, Amazon and Meta together rise from $127B in 2022 to about $505B in their first 2026 guides (Amazon ~$200B, Alphabet ~$180B midpoint, Meta ~$125B midpoint), since raised to about $560B by October 2026; Microsoft reached $65B in FY2025 and Oracle guided about $50B for FY2026.](../../assets/charts/18-hyperscaler-capex-trend.svg)

**3. Mark-to-market losses.** H1 FY2027's $23.7B of net equity gains flattered other income; a reversal would hit earnings just as customers' funding tightens [[S90072]](../../sources/bibliography.md#s90072).

**4. Custom silicon delivering.** SemiAnalysis rates OpenAI's Broadcom-built inference chip as competitive with Blackwell on performance per [TCO](../../glossary.md#tco) 🟡 [[S628]](../../sources/bibliography.md#s628). If it ships on time, the coalition's case strengthens with every frontier lab.

**5. What would help NVIDIA.** Final agreements on the >$500B financing platforms would shift funding risk to third parties [[S12528]](../../sources/bibliography.md#s12528); 17 straight quarters of beating its own guidance (chart below) help with financiers.

![Bar chart of NVIDIA's revenue surprise versus its own guidance midpoint from Q1FY23 to Q3FY27: a -17% miss in Q2 FY2023 during the gaming correction, then 17 consecutive beats averaging 7.1%, the largest +23% in Q2FY24.](../../assets/charts/13-guidance-beat-history.svg)

| Signal to watch | Leading indicator | Direction for NVIDIA |
|---|---|---|
| Antitrust | DOJ/FTC complaint, SAMR penalty, the EU decision on Hugging Face | ⬇ negative |
| Capex cycle | Hyperscaler 2027 capex guides (Jan–Feb 2027) | ± |
| Private marks | Down rounds at labs or neoclouds; CoreWeave backstop draws; any payment on the $118B of guarantees | ⬇ negative |
| Custom silicon | OpenAI–Broadcom first-GW timing; Anthropic TPU block in 2027 | ⬇ negative |
| Financing platforms | Definitive agreements; the ~$17B Anthropic loan closing | ⬆ positive |

## 🎯 Corp Dev Lens

1. Which of NVIDIA's commitments (backstop, cloud agreements, equity commitments) would a buyer of capacity treat as a price floor, and does that floor help or hurt a new entrant's pricing?
2. If regulators restrict investments-for-allocation, would sovereign partnerships, where governments carry the capital, become the main route to market for every vendor?
3. AMD's warrant tranches vest on deployment milestones from H2 2026. What evidence of on-time delivery should a partner want before committing alongside AMD?
4. If private AI marks reset, which assets (optics suppliers, software teams, licensed IP) become cheaper to acquire, and who has the balance sheet to act?

## 📚 Sources

<!-- Auto-generated from the [S…] citations on this page by `make build`. Edit sources/registry/*.csv, not this list. -->

- [**S174**](../../sources/bibliography.md#s174) OpenAI, *OpenAI and Broadcom announce strategic collaboration to deploy 10 gigawatts of OpenAI-designed AI accelerators*, 2025-10-13. [Link](https://openai.com/index/openai-and-broadcom-announce-strategic-collaboration/)
- [**S469**](../../sources/bibliography.md#s469) Microsoft Official Blog, *Microsoft, NVIDIA and Anthropic announce strategic partnerships*, 2025-11-18. [Link](https://blogs.microsoft.com/blog/2025/11/18/microsoft-nvidia-and-anthropic-announce-strategic-partnerships/)
- [**S628**](../../sources/bibliography.md#s628) SemiAnalysis, *OpenAI Jalapeño: Better Than Nvidia Blackwell*, 2026-08-25. [Link](https://github.com/SemiAnalysisAI/InferenceX-app/blob/main/packages/app/content/blog/openai-jalapeno-better-than-nvidia.mdx)
- [**S655**](../../sources/bibliography.md#s655) Anthropic, *Anthropic expands partnership with Google and Broadcom for multiple gigawatts of next-generation compute*, 2026-04-06. [Link](https://www.anthropic.com/news/google-broadcom-partnership-compute)
- [**S9503**](../../sources/bibliography.md#s9503) Business Standard (Bloomberg), *Nvidia gets subpoena from US Justice Dept as antitrust probe deepens*, 2024-09-04. [Link](https://www.business-standard.com/world-news/nvidia-gets-subpoena-from-us-justice-dept-as-antitrust-probe-deepens-124090400121_1.html)
- [**S9504**](../../sources/bibliography.md#s9504) Business Standard, *US launches antitrust investigation into Nvidia over sales practices*, 2024-08-02. [Link](https://www.business-standard.com/world-news/us-launches-antitrust-investigation-into-nvidia-over-sales-practices-124080201689_1.html)
- [**S9505**](../../sources/bibliography.md#s9505) JURIST, *China finds Nvidia violated antimonopoly law in preliminary probe*, 2025-09-15. [Link](https://www.jurist.org/news/2025/09/china-finds-nvidia-violated-antimonopoly-law-in-preliminary-probe/)
- [**S9511**](../../sources/bibliography.md#s9511) Nasdaq (Qualcomm press release), *Qualcomm Completes Acquisition of Modular*, 2026-07-29. [Link](https://www.nasdaq.com/press-release/qualcomm-completes-acquisition-modular-2026-07-29)
- [**S9538**](../../sources/bibliography.md#s9538) The Next Web, *AMD is investing $5 billion in Anthropic and deploying 2 gigawatts of Helios GPUs to run Claude*, 2026. [Link](https://thenextweb.com/news/amd-anthropic-5-billion-investment-2gw-helios-mi450)
- [**S12528**](../../sources/bibliography.md#s12528) NVIDIA Newsroom, *NVIDIA Partners With Apollo, BlackRock, Blackstone, Brookfield, Goldman Sachs and KKR to Establish AI Compute Infrastructure Financing Platforms to Mobilize Over $500 Billion of Third-Party Capital*, 2026-08-10. [Link](https://nvidianews.nvidia.com/news/nvidia-partners-with-apollo-blackrock-blackstone-brookfield-goldman-sachs-and-kkr-to-establish-ai-compute-infrastructure-financing-platforms-to-mobilize-over-500-billion-of-third-party-capital)
- [**S13506**](../../sources/bibliography.md#s13506) Tom's Hardware, *OpenAI signs 6 GW AMD GPU deal*, 2025-10-06. [Link](https://www.tomshardware.com/pc-components/gpus/openai-signs-6gw-amd-gpu-deal)
- [**S13511**](../../sources/bibliography.md#s13511) Kavout, *Is Nvidia's Groq deal a masterstroke or an antitrust minefield?*, 2026. [Link](https://www.kavout.com/market-lens/is-nvidia-s-groq-deal-a-masterstroke-or-an-antitrust-minefield)
- [**S13516**](../../sources/bibliography.md#s13516) The National, *Saudi Arabia's Humain expands Nvidia deal with 84 MW AI computing plan*, 2026-10-22. [Link](https://www.thenationalnews.com/future/technology/2026/10/22/saudi-arabias-humain-expands-nvidia-deal-with-84mw-ai-computing-plan/)
- [**S13526**](../../sources/bibliography.md#s13526) Storyboard18, *Nvidia CEO Jensen Huang hints no further investments in OpenAI, Anthropic*, 2026. [Link](https://www.storyboard18.com/brand-makers/nvidia-ceo-jensen-huang-hints-no-further-investments-in-openai-anthropic-heres-why-91280.htm)
- [**S90015**](../../sources/bibliography.md#s90015) DatacenterDynamics, *Nvidia plans $30bn investment in upcoming OpenAI funding round*, 2026-02. [Link](https://www.datacenterdynamics.com/en/news/nvidia-plans-30bn-investment-in-upcoming-openai-funding-round/)
- [**S90045**](../../sources/bibliography.md#s90045) Pulse 2.0, *Microsoft to expand Azure Maia AI infrastructure to multi-gigawatt deployments starting in 2027*, 2026-10. [Link](https://pulse2.com/microsoft-to-expand-azure-maia-ai-infrastructure/)
- [**S90047**](../../sources/bibliography.md#s90047) NVIDIA, *NVIDIA GTC DC 2026 (November 30 – December 3, 2026)*, 2026. [Link](https://www.nvidia.com/en-us/gtc-dc/topics/ai-policy/)
- [**S90058**](../../sources/bibliography.md#s90058) Constellation Research, *Qualcomm outlines new CPU, AI accelerator roadmap, inks deal with Meta*, 2026-06-24. [Link](https://www.constellationr.com/insights/news/qualcomm-outlines-new-cpu-ai-accelerator-roadmap-inks-deal-meta)
- [**S90067**](../../sources/bibliography.md#s90067) DatacenterDynamics, *Nvidia to purchase unsold compute capacity from CoreWeave for $6.3bn*, 2025-09-16. [Link](https://www.datacenterdynamics.com/en/news/nvidia-to-purchase-unsold-compute-capacity-from-coreweave-for-63bn/)
- [**S90072**](../../sources/bibliography.md#s90072) Unite.AI, *Nvidia's AI sector equity stakes grow, SEC filing shows*, 2026-08. [Link](https://unite.ai/nvidias-ai-sector-equity-stakes-grow-sec-filing-shows)
- [**S90073**](../../sources/bibliography.md#s90073) FourWeekMBA, *NVIDIA's $99 billion investment portfolio and the circular financing loop at the center of AI*, 2026-08. [Link](https://fourweekmba.com/ai-nvidia-99-billion-investment-portfolio-circular-financing-ai/)
- [**S91001**](../../sources/bibliography.md#s91001) NVIDIA Newsroom, *NVIDIA Announces Financial Results for Third Quarter Fiscal 2027*, 2026-11-17. [Link](https://nvidianews.nvidia.com/news/nvidia-announces-financial-results-for-third-quarter-fiscal-2027)
- [**S91002**](../../sources/bibliography.md#s91002) U.S. SEC (EDGAR), *NVIDIA Form 8-K exhibit: Q3 FY2027 press release*, 2026-11-17. [Link](https://www.sec.gov/Archives/edgar/data/0001045810/000104581026000088/q3fy27pr.htm)
- [**S91004**](../../sources/bibliography.md#s91004) Yahoo Finance, *NVIDIA (NVDA) Q3 2027 Earnings Call Transcript*, 2026-11-18. [Link](https://finance.yahoo.com/markets/stocks/articles/nvidia-nvda-q3-2027-earnings-152811353.html)
- [**S91007**](../../sources/bibliography.md#s91007) U.S. SEC (EDGAR), *NVIDIA Form 8-K: CEO transition (Jensen Huang resignation; Colette Kress interim CEO; Harvey C. Jones chair)*, 2026-11-12. [Link](https://www.sec.gov/Archives/edgar/data/0001045810/000104581026000082/nvidiaannouncesceotransiti.htm)
- [**S91008**](../../sources/bibliography.md#s91008) NVIDIA Newsroom, *NVIDIA Board Reinstates Jensen Huang as President and CEO and Board Director*, 2026-11-23. [Link](https://nvidianews.nvidia.com/news/nvidia-board-reinstates-jensen-huang-as-president-ceo-and-board-director)
- [**S91012**](../../sources/bibliography.md#s91012) CNN, *Tech stock sell-off deepens as AI fears outweigh Huang's Nvidia return*, 2026-11-25. [Link](https://us.cnn.com/2026/11/25/business/ai-sell-off-despite-huang-nvidia-return)
- [**S91013**](../../sources/bibliography.md#s91013) StockAnalysis, *NVDA stock price history*, 2026-12-02. [Link](https://stockanalysis.com/stocks/nvda/history/)
- [**S91014**](../../sources/bibliography.md#s91014) CNBC, *Nvidia lawyer Teter testified suspected Chinese spy asked CEO Jensen Huang for job: Meeks*, 2026-12-02. [Link](https://www.cnbc.com/2026/12/02/nvidia-tim-teter-jensen-huang-china-congress.html)
- [**S91017**](../../sources/bibliography.md#s91017) NVIDIA Blog, *NVIDIA's Ian Buck: America's AI Factories Are Being Built at Home and Headed to Orbit*, 2026-12-01. [Link](https://blogs.nvidia.com/blog/ian-buck-gtc-dc-26/)
- [**S91019**](../../sources/bibliography.md#s91019) AI Magazine, *NVIDIA GTC DC: Open Models, Cerebras and Agent Skills*, 2026-12-02. [Link](https://aimagazine.com/news/nvidia-gtc-dc-open-models-cerebras-and-agent-skills)
- [**S91020**](../../sources/bibliography.md#s91020) CNBC, *Huang jokes about his ouster on stage from GTC DC*, 2026-12-02. [Link](https://www.cnbc.com/2026/12/02/jensen-huang-nvidia-gtc.html)
- [**S91024**](../../sources/bibliography.md#s91024) Futurum Group, *Anthropic IPO makes its biggest suppliers shareholders*, 2026-11-19. [Link](https://futurumgroup.com/insights/anthropic-ipo-makes-its-biggest-suppliers-shareholders/)
- [**S91050**](../../sources/bibliography.md#s91050) U.S. SEC (EDGAR), *NVIDIA Form 8-K exhibit: board reinstates Jensen Huang; new board committees (2026-11-23 press release)*, 2026-11-23. [Link](https://www.sec.gov/Archives/edgar/data/0001045810/000104581026000090/nov23pressrelease.htm)
- [**S91096**](../../sources/bibliography.md#s91096) U.S. SEC (EDGAR), *Anthropic, PBC Form S-1/A (Amendment No. 3)*, 2026-11-17. [Link](https://www.sec.gov/Archives/edgar/data/2130357/000162828026074338/anthropicpbc-sx1ax3.htm)
- [**S92002**](../../sources/bibliography.md#s92002) U.S. SEC (EDGAR), *NVIDIA Form 10-Q for the quarter ended October 25, 2026 (Q3 FY2027)*, 2026-12-09. [Link](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000101/nvda-20261025.htm)
- [**S92003**](../../sources/bibliography.md#s92003) U.S. SEC (EDGAR), *NVIDIA 10-Q Q3 FY2027 - Note: Commitments and Contingencies (XBRL page R17)*, 2026-12-09. [Link](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000101/R17.htm)
- [**S92017**](../../sources/bibliography.md#s92017) GSM Global News, *Full text of Huang's statement to the House Intelligence Committee (headline shortened)*, 2026-12-10. [Link](https://gsmglobalnews.com/article/d20261210-huangintel2.html)
- [**S92030**](../../sources/bibliography.md#s92030) StockTitan, *Largest Companies by Market Cap (data through 2026-12-23)*, 2026-12-23. [Link](https://www.stocktitan.net/rankings/companies-market-cap)
- [**S92034**](../../sources/bibliography.md#s92034) Equibles (Colette Kress), *NVDA at UBS Global Technology and AI Conference 2026 (transcript)*, 2026-12-01. [Link](https://equibles.com/stocks/nvda/documents/12ff674f-aa4d-4834-bed1-478afd0d485b)
- [**S92038**](../../sources/bibliography.md#s92038) The Brussels Times, *EU Commission takes control of NVIDIA's AI deal with Hugging Face*, 2026-12-21. [Link](https://www.brusselstimes.com/2459809/eu-commission-takes-control-of-nvidias-ai-deal-with-hugging-face)
- [**S92039**](../../sources/bibliography.md#s92039) Startup Fortune, *Four senators ask DOJ to scrutinize Nvidia's $12.93 billion Hugging Face deal*, 2026-12-22. [Link](https://startupfortune.com/four-senators-ask-doj-to-scrutinize-nvidias-1293-billion-hugging-face-deal/)
- [**S92043**](../../sources/bibliography.md#s92043) NVIDIA, *NVIDIA GTC 2027 (event page)*, 2026-12. [Link](https://www.nvidia.com/gtc/)
- [**S92048**](../../sources/bibliography.md#s92048) Reuters via Yahoo Finance, *Anthropic in Talks to Raise $17 Billion for Nvidia AI Chip Purchases, Bloomberg Reports*, 2026-12-17. [Link](https://finance.yahoo.com/technology/ai/articles/anthropic-talks-raise-17-billion-111739973.html)
- [**S92052**](../../sources/bibliography.md#s92052) TrendForce, *NVIDIA Eyes Shift to AI Hardware Rentals for Regional Clouds: What's at Stake for Neoclouds*, 2026-12-11. [Link](https://www.trendforce.com/news/2026/12/11/news-nvidia-eyes-shift-to-ai-hardware-rentals-for-regional-clouds-whats-at-stake-for-neoclouds-and-team-green/)
- [**S92073**](../../sources/bibliography.md#s92073) Yahoo Finance, *NVIDIA could cover 25% of losses on an Anthropic chip loan*, 2026-12-16. [Link](https://finance.yahoo.com/markets/stocks/articles/nvidia-could-cover-25-losses-105046098.html)
- [**S92155**](../../sources/bibliography.md#s92155) Investing.com, *AMD at Barclays tech conference: AI demand outruns supply*, 2026-12-09. [Link](https://www.investing.com/news/transcripts/amd-at-barclays-tech-conference-ai-demand-outruns-supply-93CH-5077160)
- [**S92234**](../../sources/bibliography.md#s92234) TrendForce, *TrendForce: second cut to 2027 AI server growth forecast (press release 13370)*, 2026-12-23. [Link](https://www.trendforce.com/presscenter/news/20261223-13370.html)
- [**S92242**](../../sources/bibliography.md#s92242) Reuters via Investing.com, *S&P downgrades Nvidia by one notch amid governance concerns, export scrutiny*, 2026-12-22. [Link](https://www.investing.com/news/stock-market-news/sp-downgrades-nvidia-by-one-notch-amid-governance-concerns-export-scrutiny-5100827)
