# 超大规模云厂商与新兴云服务商：谁在出租英伟达的 GPU

> [!NOTE]
> 本页为英文原文的简体中文参考译文，仅供参考；如有出入，以[英文原文](../../../layers/12-orchestration-and-cloud-services/hyperscalers-vs-neoclouds.md "English original")为准。

<sub>第 12 层 · 编排与云服务 · 约 8 分钟阅读 · 最后核实：2026-12-23</sub>

## ⚡ 要点速览

- **[超大规模云厂商](../../glossary.md#hyperscaler)既是英伟达最大的客户，也是最有实力的对手。** 在 Q3 FY2027 数据中心收入中，超大规模云厂商约贡献 $60.1B [[S91002]](../../../sources/bibliography.md#s91002)；2024 年，微软、亚马逊和谷歌在约 173 万颗可追踪的 Hopper GPU 中买下了约 85 万颗（Omdia 估计）[[S12014]](../../../sources/bibliography.md#s12014)。每家也都在自研加速器：TPU、Trainium、Maia、MTIA [[S90026]](../../../sources/bibliography.md#s90026)[[S90035]](../../../sources/bibliography.md#s90035)[[S90044]](../../../sources/bibliography.md#s90044)[[S160]](../../../sources/bibliography.md#s160)。
- **[新兴云服务商（neocloud）](../../glossary.md#neocloud)以英伟达为先。** 截至 2026 年 8 月，CoreWeave 在运行功率约 1.5 GW，[签约功率](../../glossary.md#contracted-power) 4.2 GW [[S12010]](../../../sources/bibliography.md#s12010)；Nebius 的目标是到 2026 年底签约约 5 GW [[S12010]](../../../sources/bibliography.md#s12010)。Synergy 估计 2025 年新兴云服务商收入超过 $25B，到 2030 年将达到约 $180B（二手引用）[[S12022]](../../../sources/bibliography.md#s12022)。
- **甲骨文是准新兴云服务商：** 其 Zettascale10 集群目标最多容纳 800,000 颗英伟达 GPU [[S6008]](../../../sources/bibliography.md#s6008)，但它同时也订购了 50,000 颗 AMD MI450 [[S90022]](../../../sources/bibliography.md#s90022)。2026 年 12 月，甲骨文公布的积压订单为 $638B（已剔除受远程访问规则影响的合同），给出 $90–95B 的 FY2027 资本开支指引，并已建成 Abilene 园区（IT 负载 832 MW）[[S92230]](../../../sources/bibliography.md#s92230)[[S92231]](../../../sources/bibliography.md#s92231)。它还计划在 2027 年提供谷歌 TPU 🟡 [[S92183]](../../../sources/bibliography.md#s92183)。
- **英伟达用资本引导需求，如今还动用所有权：** 对 CoreWeave 的 $2B 入股（2026 年 1 月）[[S472]](../../../sources/bibliography.md#s472)，对 Nebius、Crusoe、Lambda、Together AI 和 Nscale 的持股 [[S481]](../../../sources/bibliography.md#s481)，$6.3B 的 CoreWeave 兜底承诺 [[S90067]](../../../sources/bibliography.md#s90067)，以及 Lepton 的需求路由 [[S598]](../../../sources/bibliography.md#s598)。自 2026-12-10 起，“区域性云服务商”只能以**英伟达保留所有权并对外出租的系统**形式获得 Vera Rubin [[S92017]](../../../sources/bibliography.md#s92017)[[S92016]](../../../sources/bibliography.md#s92016)；美国的新兴云服务商是否在内尚不明确 🔴 [[S92052]](../../../sources/bibliography.md#s92052)。
- **客户结构正在变化，但并不均衡：** [主权 AI](../../glossary.md#sovereign-ai) 在 FY2026 超过约 $30B；Q1 FY2027 中 [ACIE](../../glossary.md#acie)（约 $37B）与超大规模云厂商大致持平；Q2 FY2027 区域性新兴云服务商环比增长 35% [[S90071]](../../../sources/bibliography.md#s90071)。然而超大规模云厂商占数据中心收入的比例却从 Q1 的约 51% 升至 Q2 的约 55% 和 Q3 FY2027 的约 56% [[S403]](../../../sources/bibliography.md#s403)[[S90011]](../../../sources/bibliography.md#s90011)[[S91002]](../../../sources/bibliography.md#s91002)。
- **弱点：** 新兴云服务商最大的租户正是超大规模云厂商和 AI 实验室（微软签下了超过 $60B 的新兴云服务商合同 [[S12526]](../../../sources/bibliography.md#s12526)；Meta 与 CoreWeave 签约 $14.2B [[S12527]](../../../sources/bibliography.md#s12527)），因此许多所谓“多元化”的需求其实是超大规模云厂商的溢出需求。微软如今计划减少合作的新兴云服务商数量 🟡 [[S91093]](../../../sources/bibliography.md#s91093)。

![2024 年 Hopper GPU 采购量估计（Omdia）水平柱状图：微软 485,000；字节跳动和腾讯各约 230,000（主要为中国特供的 H20/H800）；Meta 224,000；xAI/特斯拉约 200,000；亚马逊 196,000；谷歌 169,000。三大超大规模云厂商合计约 85 万颗，占可追踪的 173 万颗的 49%。作为对比，CoreWeave 报告 2024 年底已安装各代 GPU 超过 25 万颗。](../../../assets/charts/12-gpu-purchases-by-buyer-2024.svg)

## 既是伙伴又是对手：与超大规模云厂商的关系

超大规模云厂商就像一家连锁超市，既售卖知名品牌，也卖自有品牌。它今天需要知名品牌来填满货架，明天则要靠自有品牌来保护利润率。谷歌向 Anthropic（最多 100 万颗 TPU）[[S90026]](../../../sources/bibliography.md#s90026)和 Meta [[S90025]](../../../sources/bibliography.md#s90025)出租 TPU 容量；AWS 用约 500,000 颗 Trainium2 芯片搭建了 Project Rainier [[S90034]](../../../sources/bibliography.md#s90034)，Claude 如今运行在超过 100 万颗 Trainium2 上 [[S91077]](../../../sources/bibliography.md#s91077)；微软在 Maia 200 上运行 Copilot [[S90044]](../../../sources/bibliography.md#s90044)。知名品牌仍在填满货架：AWS 于 2026-12-01 正式推出 Vera Rubin（P7）实例，并计划与英伟达在 2027–2028 年再部署约 200 万颗英伟达 GPU [[S91079]](../../../sources/bibliography.md#s91079)[[S91080]](../../../sources/bibliography.md#s91080)。

| 维度 | 超大规模云厂商 | 新兴云服务商 | 主权 / 企业 | 英伟达（DGX Cloud、Lepton） |
|---|---|---|---|---|
| 机群中英伟达的占比 | 🟨 占多数，但随自研芯片而下降 | 🟩 接近 100% | 🟩 以英伟达为主 | 🟩 100% |
| 是否掌握终端客户 | 🟩 是 | 🟨 往往是超大规模云厂商或 AI 实验室 | 🟩 是 | 🟥 很少 |
| 自研加速器 | 🟦 TPU、Trainium、Maia、MTIA | 🟥 无 | 🟥 无 | 🟦 销售 GPU |
| 资本成本 | 🟩 投资级 | 🟥 高；依赖债务融资 | 🟨 国家背书 | 🟩 现金充裕 |
| 与英伟达的股权关系 | 🟥 无 | 🟩 常见 | 🟨 部分有 | 不适用 |

> [!TIP]
> **算例 —— Q1 → Q3 FY2027 的客户结构。** Q1：在 $75.2B 数据中心收入中，超大规模云厂商约 $38B（约 51%），ACIE 约 $37B [[S403]](../../../sources/bibliography.md#s403)。Q2：在约 $89.0B 中，超大规模云厂商约 $48.7B（约 55%），ACIE 约 $40.3B [[S90011]](../../../sources/bibliography.md#s90011)[[S90013]](../../../sources/bibliography.md#s90013)[[S406]](../../../sources/bibliography.md#s406)。超大规模云厂商环比增长约 28%，ACIE 约 9%。Q3：在 $107.6B 中，超大规模云厂商约 $60.1B（约 56%），ACIE 约 $47.5B；超大规模云厂商环比增长约 23%，ACIE 约 18% [[S91002]](../../../sources/bibliography.md#s91002)。**结论：** 多元化是真实的（主权客户、新兴云服务商），但超大规模云厂商一个季度的追赶就逆转了占比的变化，Q3 也维持了这一格局。

## 新兴云服务商：借助外部资产负债表的纯 GPU 云

新兴云服务商购买英伟达系统（常以举债方式），并以多年期合同出租：CoreWeave（客户包括微软、OpenAI、Meta）、Lambda、Nebius、Crusoe、Together AI、Nscale 和 Fluidstack。它们的优势在于速度：由于不运行其他任何业务，英伟达的新一代产品能很快进入它们的机架。按照 2026 年 12 月的租赁政策，其中一部分公司将向英伟达租用而非购买 Vera Rubin 机架（详见下文）。

![两个面板。左图为 CoreWeave：在运行功率 2024 年底 0.36 GW、2025 年底 0.85 GW、2026 年中 1.5 GW，2026 年底目标约 1.85 GW；签约功率从 1.3 GW 升至 3.1 GW，到 2026 年 8 月达 4.2 GW。右图为签约与在运行功率对比：CoreWeave 4.2 GW 对 1.5 GW；Nebius 目标到 2026 年底签约约 5 GW；Crusoe 在 Abilene 签约约 4.9 GW，已通电 0.2 GW（二手估计）。](../../../assets/charts/12-neocloud-power-active-vs-contracted.svg)

> [!TIP]
> **算例 —— 1.5 GW 相当于多少颗 GPU？** 2024 年底，CoreWeave 以超过 360 MW 的功率运行超过 250,000 颗 GPU，全口径约每 GPU 1.4 kW [[S12011]](../../../sources/bibliography.md#s12011)。一颗 GB300 的机架 IT 功耗约 1.83 kW（132 kW ÷ 72）[[S337]](../../../sources/bibliography.md#s337)，计入散热开销后约 2.1 kW。因此，视产品组合不同，1.5 GW 约合 **70 万至 100 万颗 GPU**（🔴 本资料库估计）。**结论：** 如今单家新兴云服务商运营的机群规模，已相当于微软 2024 年一到两年的 Hopper 采购量 [[S12014]](../../../sources/bibliography.md#s12014)。

```mermaid
quadrantChart
  title 谁掌握客户 vs 对英伟达的依赖度（本资料库判断）
  x-axis 英伟达占机群比例低 --> 英伟达占比高
  y-axis 批发容量 --> 掌握终端客户
  quadrant-1 重度依赖英伟达且掌握客户
  quadrant-2 自研芯片且掌握客户
  quadrant-3 细分市场
  quadrant-4 依赖英伟达的批发商
  AWS: [0.3, 0.92]
  Google Cloud: [0.25, 0.88]
  Microsoft Azure: [0.68, 0.9]
  Oracle OCI: [0.78, 0.62]
  CoreWeave: [0.94, 0.42]
  Nebius: [0.93, 0.36]
  Lambda: [0.96, 0.5]
  小型 Lepton 合作伙伴: [0.97, 0.15]
```

<details>
<summary>🔧 技术细节：供应紧张时英伟达如何分配</summary>

英伟达不公布其供货分配规则。可观察到的杠杆包括：股权（以每股 $87.20 向 CoreWeave 投资 $2B [[S472]](../../../sources/bibliography.md#s472)）、容量担保（兜底承诺 [[S90067]](../../../sources/bibliography.md#s90067)）、需求路由（Lepton [[S598]](../../../sources/bibliography.md#s598)）以及优先获得参考设计。供应依然紧张，首席财务官称 FY2028 将“受供应约束” [[S90012]](../../../sources/bibliography.md#s90012)，因此供货分配是一种战略工具，而不仅仅是接单。

**Vera Rubin 只租不卖（自 2026-12-10 起）。** 英伟达在整机系统的使用寿命内保留所有权；云服务商必须披露最终用户、在需要时持有美国商务部许可证、接受实地检查，并运行英伟达的 Fleet Intelligence 软件 [[S92017]](../../../sources/bibliography.md#s92017)。“区域性”没有定义，对于美国新兴云服务商是否在内，各方报道不一 🔴 [[S92052]](../../../sources/bibliography.md#s92052)[[S92093]](../../../sources/bibliography.md#s92093)。据报道，美国以外的条款尚未最终确定：每 GPU 小时约前 $5 归英伟达，其后约 $3 归云服务商，再往上由双方分成 🟡 [[S92036]](../../../sources/bibliography.md#s92036)[[S92053]](../../../sources/bibliography.md#s92053)。黄仁勋称，受信任的合作伙伴仍可购买 [[S92053]](../../../sources/bibliography.md#s92053)。

关于股权、兜底承诺与[循环融资](../../glossary.md#circular-financing)的问题，详见[价值链与企业发展视角](value-chain-and-corp-dev.md)。

</details>

## 租来的一个 GPU 小时能买到什么：逐代对比

**[Q3 · 代际进步]**（云端视角）。2023 年短缺之后，每 [GPU 小时](../../glossary.md#gpu-hour)的目录价快速下跌：H100 从新兴云服务商的约 $8 和 AWS 的 $12.29，降至 2025 年的约 $2–3 [[S393]](../../../sources/bibliography.md#s393)[[S391]](../../../sources/bibliography.md#s391)[[S395]](../../../sources/bibliography.md#s395)；2026 年 12 月，H100 按需价中位数回升至 $3.57 🟡 [[S92079]](../../../sources/bibliography.md#s92079)。首批 Rubin 价格为：AWS 短期容量块每 GPU 小时 $28.93，24–60 个月的报价为 $6.15–11.67 [[S92076]](../../../sources/bibliography.md#s92076)[[S92080]](../../../sources/bibliography.md#s92080)。按单位算力计，每一代 Blackwell 都更便宜。

![GPU 租赁价格随时间变化的散点图。H100：AWS p5 按需价格在 2023 年 7 月上市时为每 GPU 小时 $12.29，2025 年 6 月降价后为 $6.88；新兴云服务商 H100 在 2023 年约 $8，到 2024 年底交易平台价格低于 $2，2025 年 Lambda 标价 $2.99、CoreWeave 标价 $6.16。2025 年 Blackwell 标价：B200 从 $4.99（Lambda）到 $8.60（CoreWeave），GB200 为 $10.50（CoreWeave）。2026 年 12 月：按需价格中位数为 H100 $3.57、B200 $8.34、GB200 $13.25；AWS 容量块（Capacity Blocks）价格依次为 $5.97、$14.21 和 $10.58。](../../../assets/charts/14-gpu-rental-price-trend.svg)

![每稠密 PFLOPS 小时租赁价格的分组水平柱状图（2025 年目录价）。CoreWeave：H100 $6.16/GPU 小时 = 每 FP8 PFLOPS 小时 $3.11；B200 $8.60 = FP8 下 $1.91、FP4 下 $0.96；GB200 $10.50 = FP8 下 $2.10、FP4 下 $1.05。Lambda：H100 $2.99 = $1.51；B200 $4.99 = FP8 下 $1.11、FP4 下 $0.55。在相同精度下，Blackwell 每 FLOP 便宜 1.4-1.6 倍，使用 FP4 则便宜 2.7-3.3 倍。](../../../assets/charts/12-rental-cost-per-pflops-hour.svg)

> [!TIP]
> **算例 —— 同一服务商的 B200 与 H100。** CoreWeave 的 H100 目录价为 $6.16/GPU 小时，B200 为 $8.60 [[S394]](../../../sources/bibliography.md#s394)：多花 40% 的钱，换来 2.27 倍的稠密 [FP8](../../glossary.md#fp8) 算力（4.5 对 1.98 [PFLOPS](../../glossary.md#flops)）[[S33003]](../../../sources/bibliography.md#s33003)[[S33002]](../../../sources/bibliography.md#s33002)，因此每 FP8 PFLOPS 小时便宜 1.6 倍。若使用 H100 不支持的 [FP4](../../glossary.md#fp4)，则便宜 3.3 倍。**结论：** 只有当租户的软件采用新的数值格式时，大部分代际收益才能真正惠及租户。旧 GPU 也并非单纯贬值：由于推理需求超过供给，H100 一年期合同价从 $1.70（2025 年 10 月）反弹约 38% 至 $2.35（2026 年 3 月）[[S12516]](../../../sources/bibliography.md#s12516)。2026 年 12 月，Silicon Data 指数为 $3.19，Ornn 的实际成交价为 $2.79；两者方法不同，不能拼接比较 🟡 [[S92077]](../../../sources/bibliography.md#s92077)[[S92078]](../../../sources/bibliography.md#s92078)。

> [!NOTE]
> **🐂 看多观点：** 更多类型的买方（主权客户、新兴云服务商、企业）稀释了四大超大规模云厂商的议价能力，使英伟达的定价得以维持。

> [!WARNING]
> **🐻 看空观点：** 新兴云服务商高杠杆、由英伟达提供融资，且依赖超大规模云厂商的溢出需求。如果超大规模云厂商转向自研芯片，新兴云服务商的需求会首先走弱，而英伟达的持股与兜底承诺正处在这条路径上。

## 🎯 企业发展视角

1. **客户质量与客户数量同样重要。** 应追踪新兴云服务商的积压订单中有多少最终来自微软、OpenAI 和 Meta [[S12526]](../../../sources/bibliography.md#s12526)[[S12527]](../../../sources/bibliography.md#s12527)。
2. **甲骨文的多源采购（英伟达、AMD MI450，以及 2027 年起的谷歌 TPU 🟡）[[S6008]](../../../sources/bibliography.md#s6008)[[S90022]](../../../sources/bibliography.md#s90022)[[S92183]](../../../sources/bibliography.md#s92183)是一个范本**，其他准新兴云服务商可能会效仿；MI450 系列已于 2026 年第三季度开始量产出货 🟡 [[S92155]](../../../sources/bibliography.md#s92155)。
3. **新兴云服务商的股权是对利用率和融资利差的看涨期权**，而非对技术的押注；私营公司（Crusoe、Lambda、Nscale）在高估值下承担着这一风险。Nscale 已于 2026 年 12 月暂停其位于西弗吉尼亚州的 Monarch 园区 [[S92254]](../../../sources/bibliography.md#s92254)。
4. **高通的问题（仅基于公开信息）：** HUMAIN 计划部署的 200 MW AI200/AI250 [[S90030]](../../../sources/bibliography.md#s90030)是一个主权型锚定客户；哪些新兴云服务商或主权买方足够重视第二推理供应源，从而愿意双源采购？

## 📚 来源（Sources）

<!-- Auto-generated from the [S…] citations on this page by `make build`. Edit sources/registry/*.csv, not this list. -->

- [**S160**](../../../sources/bibliography.md#s160) Meta AI Blog, *Our next-generation Meta Training and Inference Accelerator*, 2024-04-10. [Link](https://ai.meta.com/blog/next-generation-meta-training-inference-accelerator-AI-MTIA/)
- [**S337**](../../../sources/bibliography.md#s337) Spheron, *NVIDIA GB300 (rental and specifications)*, 2026. [Link](https://spheron.network/gpu-rental/gb300/)
- [**S391**](../../../sources/bibliography.md#s391) AWS, *Amazon EC2 P5 instances (NVIDIA H100) - product and on-demand pricing*, 2023-07-26. [Link](https://aws.amazon.com/ec2/instance-types/p5/)
- [**S393**](../../../sources/bibliography.md#s393) Latent Space (Eugene Cheah), *$2 H100s: how the GPU bubble burst*, 2024-10. [Link](https://www.latent.space/p/gpu-bubble)
- [**S394**](../../../sources/bibliography.md#s394) CoreWeave, *CoreWeave GPU cloud pricing*, 2025. [Link](https://www.coreweave.com/pricing)
- [**S395**](../../../sources/bibliography.md#s395) Lambda, *Lambda GPU cloud pricing*, 2025. [Link](https://lambda.ai/pricing)
- [**S403**](../../../sources/bibliography.md#s403) NVIDIA Corporation via SEC EDGAR, *NVIDIA Announces Financial Results for First Quarter Fiscal 2027 (Form 8-K exhibit 99.1)*, 2026-05-20. [Link](https://www.sec.gov/Archives/edgar/data/0001045810/000104581026000051/q1fy27pr.htm)
- [**S406**](../../../sources/bibliography.md#s406) NVIDIA Corporation (Colette Kress), *CFO Commentary on Second Quarter Fiscal 2027 Results*, 2026-08-26. [Link](https://s201.q4cdn.com/141608511/files/doc_financials/2027/Q227/Q2FY27-CFO-Commentary.pdf)
- [**S472**](../../../sources/bibliography.md#s472) CoreWeave Newsroom, *CoreWeave and NVIDIA expand partnership; NVIDIA invests $2B in CoreWeave Class A stock*, 2026-01-26. [Link](https://www.coreweave.com/news)
- [**S481**](../../../sources/bibliography.md#s481) Various (company announcements; Reuters, Bloomberg, TechCrunch), *Reporting on NVIDIA participation in AI-lab and neocloud funding rounds 2023–2025 (Inflection, Cohere, Hugging Face, Databricks, Mistral, xAI, Perplexity, Crusoe, Lambda, Nebius, Nscale, Together AI, Poolside, Reflection AI, Thinking Machines, Cursor)*, 2025-11. [Link](https://techcrunch.com/)
- [**S598**](../../../sources/bibliography.md#s598) NVIDIA Newsroom, *NVIDIA Announces DGX Cloud Lepton to Connect Developers to NVIDIA's Global Compute Ecosystem*, 2025-05-18. [Link](https://nvidianews.nvidia.com/news/nvidia-announces-dgx-cloud-lepton-to-connect-developers-to-nvidias-global-compute-ecosystem)
- [**S6008**](../../../sources/bibliography.md#s6008) Oracle, *Oracle Unveils Next-Generation Oracle Cloud Infrastructure Zettascale10 Cluster for AI*, 2025-10-14. [Link](https://www.oracle.com/news/announcement/ai-world-oracle-unveils-next-generation-oci-zettascale10-cluster-for-ai-2025-10-14/)
- [**S12010**](../../../sources/bibliography.md#s12010) DatacenterDynamics, *Neocloud results Q2 2026: CoreWeave, Nebius, Cerebras*, 2026-08. [Link](https://www.datacenterdynamics.com/en/news/neocloud-results-q2-2026-coreweave-nebius-cerebras/)
- [**S12011**](../../../sources/bibliography.md#s12011) DatacenterDynamics, *CoreWeave files for IPO on Nasdaq stock market*, 2025-03. [Link](https://www.datacenterdynamics.com/en/news/coreweave-files-for-ipo-on-nasdaq-stock-market/)
- [**S12014**](../../../sources/bibliography.md#s12014) DatacenterDynamics, *Microsoft bought twice as many Nvidia Hopper GPUs as other big tech companies - report*, 2024-12. [Link](https://www.datacenterdynamics.com/en/news/microsoft-bought-twice-as-many-nvidia-hopper-gpus-as-other-big-tech-companies-report)
- [**S12022**](../../../sources/bibliography.md#s12022) Trending Topics, *Neoclouds challenge the hyperscalers in big bets on AI infrastructure*, 2026. [Link](https://www.trendingtopics.eu/neoclouds-challenge-the-hyperscalers-in-big-bets-on-ai-infrastructure/)
- [**S12516**](../../../sources/bibliography.md#s12516) SemiAnalysis, *The Great GPU Shortage - Rental Capacity - Launching our H100 1 Year Rental Price Index*, 2026-03. [Link](https://newsletter.semianalysis.com/p/the-great-gpu-shortage-rental-capacity)
- [**S12526**](../../../sources/bibliography.md#s12526) Introl, *Microsoft's $60B neocloud bet: buying time in the AI capacity crisis*, 2025-12. [Link](https://introl.com/blog/microsoft-60-billion-neocloud-spending-2025)
- [**S12527**](../../../sources/bibliography.md#s12527) TechRepublic, *Meta inks $14.2B AI infrastructure deal with CoreWeave*, 2025-09-30. [Link](https://www.techrepublic.com/article/news-coreweave-meta-deal/)
- [**S33002**](../../../sources/bibliography.md#s33002) NVIDIA, *NVIDIA H100 Tensor Core GPU (product page and datasheet)*, 2022-03-22. [Link](https://www.nvidia.com/en-us/data-center/h100/)
- [**S33003**](../../../sources/bibliography.md#s33003) Lenovo Press, *ThinkSystem NVIDIA B200 180GB 1000W GPU product guide*, 2025. [Link](https://lenovopress.lenovo.com/lp2226-thinksystem-nvidia-b200-180gb-1000w-gpu)
- [**S90011**](../../../sources/bibliography.md#s90011) Nasdaq (Zacks), *NVIDIA Q2 earnings beat on Blackwell Ultra and Data Center strength*, 2026-08-27. [Link](https://www.nasdaq.com/articles/nvidia-q2-earnings-beat-blackwell-ultra-data-center-strength)
- [**S90012**](../../../sources/bibliography.md#s90012) Tomasz Tunguz (Tomasz Tunguz), *Nvidia Q2 FY27 earnings*, 2026-08. [Link](https://www.tomtunguz.com/nvidia-q2-fy27-earnings/index.md)
- [**S90013**](../../../sources/bibliography.md#s90013) Quartr, *NVIDIA (NVDA) Q2 2027 earnings summary*, 2026-08-26. [Link](https://quartr.com/events/nvidia-corporation-nvda-q2-2027_33dRoFp6)
- [**S90022**](../../../sources/bibliography.md#s90022) Tom's Hardware, *AMD and Oracle partner to deploy 50,000 MI450 Instinct GPUs*, 2025-10. [Link](https://www.tomshardware.com/tech-industry/artificial-intelligence/amd-and-oracle-partner-to-deploy-50-000-mi450-instinct-gpus-in-new-ai-superclusters-deployment-of-expansion-set-for-2026-powered-by-amds-helios-rack)
- [**S90025**](../../../sources/bibliography.md#s90025) SiliconANGLE, *Google and Meta reportedly strike new multibillion-dollar AI chip deal*, 2026-02-26. [Link](https://siliconangle.com/2026/02/26/google-meta-reportedly-strike-new-multibillion-dollar-ai-chip-deal/)
- [**S90026**](../../../sources/bibliography.md#s90026) Maginative, *Anthropic secures 1M Google TPUs while keeping Amazon as primary training partner*, 2025-10. [Link](https://www.maginative.com/anthropic-secures-1m-google-tpus-while-keeping-amazon-as-primary-training-partner)
- [**S90030**](../../../sources/bibliography.md#s90030) Morningstar, *Qualcomm: Humain deal provides some AI upside*, 2025-10. [Link](https://www.morningstar.com/stocks/qualcomm-humain-deal-provides-some-ai-upside)
- [**S90034**](../../../sources/bibliography.md#s90034) NAND Research, *AWS releases Trainium3, teases Trainium4*, 2025-12. [Link](https://nand-research.com/research-note-aws-releases-trainium3-teases-trainium4/4/)
- [**S90035**](../../../sources/bibliography.md#s90035) Business Today ME, *Trainium3 UltraServers now available*, 2025-12. [Link](https://businesstoday.me/tech-news/trainium3-ultraservers-now-available-enabling-customers-to-train-and-deploy-ai-models-fasterat-lower-cost/)
- [**S90044**](../../../sources/bibliography.md#s90044) eWeek, *Microsoft introduces Maia 200, its most powerful AI chip yet*, 2026-01-27. [Link](https://www.eweek.com/news/microsoft-maia-200-ai-chip/)
- [**S90067**](../../../sources/bibliography.md#s90067) DatacenterDynamics, *Nvidia to purchase unsold compute capacity from CoreWeave for $6.3bn*, 2025-09-16. [Link](https://www.datacenterdynamics.com/en/news/nvidia-to-purchase-unsold-compute-capacity-from-coreweave-for-63bn/)
- [**S90071**](../../../sources/bibliography.md#s90071) Crypto Briefing, *Nvidia CFO emphasizes neutral partnership with AI customers as company diversifies beyond hyperscalers*, 2026. [Link](https://cryptobriefing.com/nvidia-cfo-neutral-ai-partnership/)
- [**S91002**](../../../sources/bibliography.md#s91002) U.S. SEC (EDGAR), *NVIDIA Form 8-K exhibit: Q3 FY2027 press release*, 2026-11-17. [Link](https://www.sec.gov/Archives/edgar/data/0001045810/000104581026000088/q3fy27pr.htm)
- [**S91077**](../../../sources/bibliography.md#s91077) Amazon, *AWS Trainium3SR AI inference chip (re:Invent 2026 explainer)*, 2026-12-01. [Link](https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip)
- [**S91079**](../../../sources/bibliography.md#s91079) AWS What's New, *Amazon EC2 P7-VeraRubin and P7-Rubin now available*, 2026-12-01. [Link](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ec2-p7-verarubin-rubin-available/)
- [**S91080**](../../../sources/bibliography.md#s91080) NVIDIA Newsroom, *AWS and NVIDIA to deliver 2 million additional GPUs…*, 2026-08-26. [Link](https://nvidianews.nvidia.com/news/aws-and-nvidia-to-deliver-2-million-additional-gpus-and-next-generation-infrastructure-for-agentic-and-physical-ai)
- [**S91093**](../../../sources/bibliography.md#s91093) CNBC, *Microsoft plans to use fewer neoclouds as AI buildout shows signs of strain*, 2026-11-06. [Link](https://www.cnbc.com/2026/11/06/microsoft-moves-to-consolidate-its-relationships-with-neoclouds-in-ai.html)
- [**S92016**](../../../sources/bibliography.md#s92016) CNBC, *Lawmakers slam Nvidia CEO Jensen Huang after closed-door hearing*, 2026-12-10. [Link](https://www.cnbc.com/2026/12/10/nvidia-jensen-huang-capitol-hill-classified.html)
- [**S92017**](../../../sources/bibliography.md#s92017) GSM Global News, *Full text of Huang's statement to the House Intelligence Committee (headline shortened)*, 2026-12-10. [Link](https://gsmglobalnews.com/article/d20261210-huangintel2.html)
- [**S92036**](../../../sources/bibliography.md#s92036) Yahoo Finance (TIKR), *Nvidia Reportedly Wants the First $5 an Hour From Cloud Partners' GPUs*, 2026-12-19. [Link](https://finance.yahoo.com/technology/articles/nvidia-reportedly-wants-first-5-133625484.html)
- [**S92052**](../../../sources/bibliography.md#s92052) TrendForce, *NVIDIA Eyes Shift to AI Hardware Rentals for Regional Clouds: What's at Stake for Neoclouds*, 2026-12-11. [Link](https://www.trendforce.com/news/2026/12/11/news-nvidia-eyes-shift-to-ai-hardware-rentals-for-regional-clouds-whats-at-stake-for-neoclouds-and-team-green/)
- [**S92053**](../../../sources/bibliography.md#s92053) Yahoo Finance / Investing.com, *NVIDIA got rich selling AI chips; now it wants to rent them*, 2026-12-22. [Link](https://finance.yahoo.com/technology/ai/articles/nvidia-got-rich-selling-ai-173553525.html)
- [**S92076**](../../../sources/bibliography.md#s92076) Amazon Web Services, *Amazon EC2 Capacity Blocks for ML pricing*, 2026-12-23. [Link](https://aws.amazon.com/ec2/capacityblocks/pricing/)
- [**S92077**](../../../sources/bibliography.md#s92077) Silicon Data, *Silicon Index (GPU rental indices)*, 2026-12-23. [Link](https://www.silicondata.com/products/silicon-index)
- [**S92078**](../../../sources/bibliography.md#s92078) Ornn, *Ornn Compute Price Index comparison*, 2026-12-22. [Link](https://data.ornn.com/gpu-cloud-price-comparison)
- [**S92079**](../../../sources/bibliography.md#s92079) Compute Census, *GPU prices: median on-demand and reserved rates*, 2026-12-16. [Link](https://computecensus.com/gpu-prices/)
- [**S92080**](../../../sources/bibliography.md#s92080) GetDeploying, *NVIDIA Vera Rubin cloud pricing*, 2026-12-23. [Link](https://getdeploying.com/gpus/nvidia-vera-rubin)
- [**S92093**](../../../sources/bibliography.md#s92093) Yahoo Finance (Wiltone Asuncion), *Core Scientific has more to lose than CoreWeave as NVIDIA leases Vera Rubin directly*, 2026-12-14. [Link](https://finance.yahoo.com/markets/stocks/articles/forget-coreweave-core-scientific-more-130445799.html)
- [**S92155**](../../../sources/bibliography.md#s92155) Investing.com, *AMD at Barclays tech conference: AI demand outruns supply*, 2026-12-09. [Link](https://www.investing.com/news/transcripts/amd-at-barclays-tech-conference-ai-demand-outruns-supply-93CH-5077160)
- [**S92183**](../../../sources/bibliography.md#s92183) N Global News, *Google expects to sign more partners to sell its homegrown AI chip, the TPU*, 2026-12-03. [Link](https://nglobenews.com/en/article/us-google-tpu-more-partners-distribution-2026-12-03)
- [**S92230**](../../../sources/bibliography.md#s92230) Oracle via Finviz, *Oracle Announces Fiscal Year 2027 Second Quarter Financial Results (release copy)*, 2026-12-14. [Link](https://finviz.com/news/433350/oracle-announces-strong-q2-results-beating-revenue-guidance-by-nearly-1-billion)
- [**S92231**](../../../sources/bibliography.md#s92231) Investing.com, *Earnings call transcript: Oracle tops Q2 2027 estimates as cloud growth accelerates*, 2026-12-15. [Link](https://uk.investing.com/news/stock-market-news/earnings-call-transcript-oracle-tops-q2-2027-estimates-as-cloud-growth-accelerates-93CH-5036031)
- [**S92254**](../../../sources/bibliography.md#s92254) Yahoo Finance, *Nscale begins managed ramp-down at data center Anthropic promised $45B toward*, 2026-12-10. [Link](https://finance.yahoo.com/technology/article/nscale-begins-managed-ramp-down-at-data-center-anthropic-promised-45b-toward-160310846.html)
