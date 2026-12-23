# 生态、市场进入与资本：路线图

> [!NOTE]
> 本页为英文原文的简体中文参考译文，仅供参考；如有出入，以[英文原文](../../../layers/13-ecosystem-gtm-and-capital/roadmap.md "English original")为准。

<sub>第 13 层 · 生态、市场进入与资本 · 约 11 分钟阅读 · 最近核实：2026-12-23</sub>

## ⚡ 要点速览

- **最新节点：**在 GTC DC（2026-12-01 至 12-03）上，Ian Buck 代替黄仁勋发表主题演讲，展示了面向轨道数据中心的 Kyber Galaxy 机架（计划自 2027 年起发射 🔴）、Vera RTX PRO Server 以及与 Cerebras 的合作 [[S90047]](../../../sources/bibliography.md#s90047)[[S91017]](../../../sources/bibliography.md#s91017)[[S91019]](../../../sources/bibliography.md#s91019)[[S91020]](../../../sources/bibliography.md#s91020)。2026-12-10，英伟达表示区域性云服务商只能租用 Vera Rubin [[S92017]](../../../sources/bibliography.md#s92017)；2026-12-21，欧盟委员会受理了 Hugging Face 交易的审查 [[S92038]](../../../sources/bibliography.md#s92038)。
- **2026–2029 年是一份合同分期的日程表。** AMD 为 OpenAI 交付的首个 1 GW 于 2026 年下半年开始，博通的 10 GW 从 2026 年下半年持续到 2029 年，Anthropic 的下一批多吉瓦 TPU 于 2027 年开始，微软的 Maia 自 2027 年起达到多吉瓦规模 [[S13506]](../../../sources/bibliography.md#s13506)[[S174]](../../../sources/bibliography.md#s174)[[S655]](../../../sources/bibliography.md#s655)[[S90045]](../../../sources/bibliography.md#s90045)。
- **英伟达自身的承诺期限更长。** 对 CoreWeave 的[算力兜底承诺](../../glossary.md#capacity-backstop)持续到 2032-04-13，2026 年 8 月宣布的融资平台仍是有待签署最终协议的谅解备忘录 🟡 [[S90067]](../../../sources/bibliography.md#s90067)[[S12528]](../../../sources/bibliography.md#s12528)。其框架下的首笔贷款正在洽谈：为 Anthropic 提供约 ~$17B，由英伟达承担最多 25% 的损失 🟡 [[S92048]](../../../sources/bibliography.md#s92048)[[S92073]](../../../sources/bibliography.md#s92073)。
- **监管机构仍有未结案件。** 中国国家市场监督管理总局（SAMR）于 2025 年 9 月发布初步调查结果，认定英伟达违反了 Mellanox 收购的批准条件；美国司法部（DOJ）于 2024 年启动调查；两者均未在 2026 年公开结案 🔴 [[S9505]](../../../sources/bibliography.md#s9505)[[S9503]](../../../sources/bibliography.md#s9503)[[S9504]](../../../sources/bibliography.md#s9504)。此外，国会针对英伟达芯片涉嫌被转运至中国的调查仍在进行；在黄仁勋辞职（2026-11-12）并复职（2026-11-23）后，董事会成立了国家安全与出口管制委员会 🟡 [[S91014]](../../../sources/bibliography.md#s91014)[[S91007]](../../../sources/bibliography.md#s91007)[[S91008]](../../../sources/bibliography.md#s91008)[[S91050]](../../../sources/bibliography.md#s91050)。12 月的 10-Q 披露了四项内部控制重大缺陷（未重述财报），以及由独立董事另行开展的调查 🟢 [[S92002]](../../../sources/bibliography.md#s92002)；标普随后将其评级下调至 AA− 🟡 [[S92242]](../../../sources/bibliography.md#s92242)。
- **投资组合如今会影响利润。** 英伟达在 H1 FY2027 确认了 $23.7B 的股权投资净收益，主要来自[按市值计价（mark-to-market）](../../glossary.md#mark-to-market)；这些收益可能反转 [[S90072]](../../../sources/bibliography.md#s90072)。
- **[Q7 · 路线图与变数]** 三件事会改变格局：针对“以投资换配额”的反垄断行动、[超大规模云厂商](../../glossary.md#hyperscaler)资本开支周期的拐点，以及私有公司股权的减记。

```mermaid
gantt
    title 生态与资本路线图 2024-2029（🟢 已确认 · 🟡 有报道 · 🔴 推测）
    dateFormat YYYY-MM
    axisFormat %Y
    tickInterval 12month
    section 英伟达资本与生态
    CoreWeave 兜底承诺（持续至 2032 年 4 月）🟢   :2025-09, 2029-12
    Anthropic 最多 1 GW 🟢                      :2026-01, 2027-12
    OpenAI ~$30B 股权投资完成 🟡                :2026-02, 2026-04
    融资平台最终条款 🟡                          :2026-08, 2027-06
    GTC DC 主题演讲 🟢                           :2026-12, 2027-01
    Hugging Face 交割，须欧盟批准 🟡             :2026-12, 2027-06
    Vera Rubin 对区域性云服务商只租不售 🟢       :2026-12, 2029-12
    GTC 2027，圣何塞 🟢                          :2027-03, 2027-04
    HUMAIN 70 MW Vera Rubin 🟡                  :2027-06, 2028-06
    section 竞争对手生态交易
    AMD 向 OpenAI 交付首个 1 GW 🟢               :2026-07, 2027-06
    AMD 向 OpenAI 交付最多 6 GW 🟡               :2027-06, 2029-12
    AMD 向 Anthropic 交付 2 GW 🔴                :2026-10, 2028-06
    博通向 OpenAI 交付 10 GW 🟢                  :2026-07, 2029-12
    Anthropic 多吉瓦 TPU 🟢                      :2027-01, 2028-12
    微软 Maia 多吉瓦部署 🟡                       :2027-01, 2028-12
    高通 AI200 及后续 AI250 🟢                    :2026-01, 2027-12
    高通 C1000 落地 Meta 🟢                       :2028-07, 2029-06
    section 监管
    SAMR 对 Mellanox 的调查未结 🟡               :2024-12, 2026-12
    DOJ 调查状态不明 🔴                           :2024-08, 2026-12
    英特尔 14A 客户决策 🟡                        :2026-07, 2027-03
```

<sub>各行来源见下表；OpenAI 股权投资条目：约 ~$30B 的直接投资取代了意向书 [[S90015]](../../../sources/bibliography.md#s90015)[[S13526]](../../../sources/bibliography.md#s13526)。</sub>

| 事项 | 时间窗口 | 状态 | 置信度 | 来源 |
|---|---|---|---|---|
| GTC DC 主题演讲 | 2026-12-01 | 已举行；Ian Buck 代替黄仁勋发表主题演讲 | 🟢 | [[S90047]](../../../sources/bibliography.md#s90047)[[S91020]](../../../sources/bibliography.md#s91020) |
| 收购 Hugging Face，~$12.9B | 目标 2027 年上半年 | 欧盟于 2026-12-21 受理审查；获批前不能交割；四名美国参议员要求 DOJ 审查 | 🟢 / 🟡 | [[S92038]](../../../sources/bibliography.md#s92038)[[S92039]](../../../sources/bibliography.md#s92039) |
| Vera Rubin 对区域性云服务商只租不售 | 2026-12-10 起 | 已生效；“区域性”未作定义 | 🟢 / 🔴 | [[S92017]](../../../sources/bibliography.md#s92017)[[S92052]](../../../sources/bibliography.md#s92052) |
| GTC 2027，圣何塞 | 2027-03-15 至 03-18 | 日期已定 | 🟢 | [[S92043]](../../../sources/bibliography.md#s92043) |
| 英伟达–Anthropic 最多 1 GW，最多 $10B | 2026 年起 | 已宣布；据报道在 2026-11-18 IPO 时认购约 $10B N 类股 | 🟢 / 🟡 | [[S469]](../../../sources/bibliography.md#s469)[[S91024]](../../../sources/bibliography.md#s91024) |
| 与六家资产管理公司的融资平台（目标 >$500B） | 2026 年 8 月起 | 谅解备忘录；首笔贷款（~$17B，Anthropic）洽谈中 | 🟡 | [[S12528]](../../../sources/bibliography.md#s12528)[[S92048]](../../../sources/bibliography.md#s92048) |
| HUMAIN 84 MW（~27k 颗 GPU），随后 70 MW Vera Rubin | 当前；2027 年年中起 | 已宣布 | 🟡 | [[S13516]](../../../sources/bibliography.md#s13516) |
| CoreWeave 兜底承诺，最多 $6.3B | 至 2032-04-13 | 生效中 | 🟢 | [[S90067]](../../../sources/bibliography.md#s90067) |
| AMD–OpenAI 首个 1 GW 的 MI450，认股权证第 1 批 | 2026 年下半年 | 2026 年第三季度起发货；首个吉瓦尚未确认部署 | 🟢 / 🟡 | [[S13506]](../../../sources/bibliography.md#s13506)[[S92155]](../../../sources/bibliography.md#s92155) |
| AMD–Anthropic 最多 $5B，2 GW Helios | 2026 年起 | 已宣布；Anthropic 的 S-1 列出 Helios 供应，但未定金额 | 🟡 | [[S9538]](../../../sources/bibliography.md#s9538)[[S91096]](../../../sources/bibliography.md#s91096) |
| 博通–OpenAI 10 GW 定制加速器 | 2026 年下半年 – 2029 年 | 已宣布 | 🟢 | [[S174]](../../../sources/bibliography.md#s174) |
| Anthropic 多吉瓦 TPU 扩容 | 2027 年起 | 已宣布；S-1：博通 TPU 租赁 $161.2B，谷歌 ≥ $121.3B | 🟢 | [[S655]](../../../sources/bibliography.md#s655)[[S91096]](../../../sources/bibliography.md#s91096) |
| 高通–Modular | 2026-07-29 完成 | 已完成 | 🟢 | [[S9511]](../../../sources/bibliography.md#s9511) |
| 高通 C1000 落地 Meta | 2028 年下半年 | 已宣布 | 🟢 | [[S90058]](../../../sources/bibliography.md#s90058) |
| SAMR 对 Mellanox 的调查 | 2024 年 12 月起 | 初步调查结果 | 🟡 | [[S9505]](../../../sources/bibliography.md#s9505) |

## 如何在资本层解读路线图

在这里，路线图是一份**义务与期权**的时间表：按吉瓦归属的分期、在算力未售出时触发的兜底承诺、随融资轮次重新定价的股权。对每一项都要问：如果需求放缓，风险由谁承担？

![英伟达年初至今现金用途对比分组柱状图。H1 FY2026：回购与分红 $24.3B，股权购买 $1.2B（5%）。H1 FY2027：回购与分红 $46.0B，股权购买 $42.4B（92%），以约 $30B 的 OpenAI 股权投资为首。FY2027 前九个月：分别为 $74.1B 和 $58.1B（78%）。H1 FY2027 股权证券净收益为 $23.7B，大部分未实现；截至 2026 年 10 月，后续股权投资承诺为 $20B。](../../../assets/charts/13-equity-vs-shareholder-returns.svg)

> [!TIP]
> **算例 —— 私有公司股权减记 30% 会怎样。** 2026 年 10 月，英伟达持有 $65.5B 的非流通股权 🟢，7 月为 $51.2B [[S92002]](../../../sources/bibliography.md#s92002)[[S90072]](../../../sources/bibliography.md#s90072)。30% 的减记——一次降价融资或一家停滞的实验室就可能引发这种重估——将通过其他收益产生 ~$19.7B 的损失，约为 Q3 FY2027 $65.3B 净利润的 30% [[S92002]](../../../sources/bibliography.md#s92002)。会很痛，但不致命；更大的风险在于，同样的冲击会波及这些客户的 GPU 订单。

<details>
<summary>🔧 技术细节：这些事项在财报中的位置</summary>

私有公司股权列示为非流通股权证券，按成本计量并根据可观察的价格变动进行调整；上市公司股权（英特尔、诺基亚、Synopsys、CoreWeave）每季度按市值计价 [[S90072]](../../../sources/bibliography.md#s90072)[[S90073]](../../../sources/bibliography.md#s90073)。兜底承诺和多年期云协议列于承诺事项附注中，而非资产负债表：2026 年 10 月有 $28B 的云服务承诺、$32B 的 AI 云算力协议和最高 $118.0B 的担保 [[S92002]](../../../sources/bibliography.md#s92002)[[S92003]](../../../sources/bibliography.md#s92003)。像 AMD 这样的客户认股权证，通常在各批次很可能归属时作为收入的减项入账（应付客户对价），因此其成本体现在 AMD 报告的利润率中，而非现金中（🔴 本资料库对美国通用会计准则（US GAAP）通行做法的解读）。

</details>

## [Q7 · 路线图与变数]

**1. 针对“以投资换配额”的反垄断行动。** 调查人员表明的关切包括：使客户更难更换供应商，以及惩罚未独家使用英伟达的买方 [[S9503]](../../../sources/bibliography.md#s9503)。若认定股权投资与配额挂钩，将限制这一打法。SAMR 的罚款可能为上一年度中国销售额的 1% 至 10% [[S9505]](../../../sources/bibliography.md#s9505)；参议员也质疑 Groq 授权交易是在规避并购审查 [[S13511]](../../../sources/bibliography.md#s13511)。Hugging Face 是下一个考验：这是一笔须经欧盟委员会批准的整体收购 [[S92038]](../../../sources/bibliography.md#s92038)。

**2. 资本开支周期拐点。** 英伟达 Q3 FY2027 收入 $115.8B，超出指引，并将 Q4 收入指引定为 $130.0B ± 3%，同样不含中国数据中心计算业务；公司预计 FY2028 收入增长约 75%，最近一次重申是在 2026-12-01 [[S91001]](../../../sources/bibliography.md#s91001)[[S91004]](../../../sources/bibliography.md#s91004)[[S92034]](../../../sources/bibliography.md#s92034)。市场则没那么确定：2026 年 11 月的 AI 板块抛售部分源于对 AI 资本开支回报的疑虑，英伟达股价下跌约 25–27% 🟡 [[S91012]](../../../sources/bibliography.md#s91012)；2026-12-23 收于 $140.81，较 10 月的纪录高点低约 41% [[S92030]](../../../sources/bibliography.md#s92030)[[S91013]](../../../sources/bibliography.md#s91013)。TrendForce 将 2027 年 AI 服务器增速预测下调至 28–29% 🟡 [[S92234]](../../../sources/bibliography.md#s92234)。

> [!TIP]
> **算例 —— 超大规模云厂商暂停采购会削减多少收入。** 在英伟达 Q3 FY2027 $107.6B 的数据中心收入中，超大规模客户贡献了约 ~$60.1B [[S91002]](../../../sources/bibliography.md#s91002)。若其在英伟达上的支出削减 20%，每季度将减少 ~$12.0B，相当于英伟达指引中从 Q3（$115.8B）到 Q4（$130.0B）约 ~$14.2B 增量的大部分 [[S91001]](../../../sources/bibliography.md#s91001)。[新兴云服务商（neocloud）](../../glossary.md#neocloud)和主权买方可以起到缓冲作用，但其中许多正是由英伟达提供资金的。

![2022–2026 年超大规模云厂商资本开支折线图：Alphabet、亚马逊和 Meta 合计从 2022 年的 $127B 升至 2026 年首次指引中的约 $505B（亚马逊约 $200B，Alphabet 中值约 $180B，Meta 中值约 $125B），到 2026 年 10 月已上调至约 $560B；微软 FY2025 达到 $65B，甲骨文 FY2026 指引约 $50B。](../../../assets/charts/18-hyperscaler-capex-trend.svg)

**3. 按市值计价损失。** H1 FY2027 $23.7B 的股权投资净收益美化了其他收益；一旦反转，将在客户融资收紧之际冲击利润 [[S90072]](../../../sources/bibliography.md#s90072)。

**4. 定制芯片兑现。** SemiAnalysis 认为，OpenAI 由博通打造的推理芯片在单位[总拥有成本（TCO）](../../glossary.md#tco)性能上可与 Blackwell 竞争 🟡 [[S628]](../../../sources/bibliography.md#s628)。若按时交付，该联盟在每一家前沿实验室中的说服力都会增强。

**5. 哪些因素有利于英伟达。** >$500B 融资平台若签署最终协议，将把融资风险转移给第三方 [[S12528]](../../../sources/bibliography.md#s12528)；连续 17 个季度超越自身指引（见下图）也有助于赢得融资方的信任。

![英伟达 Q1FY23 至 Q3FY27 收入相对自身指引中值的超预期幅度柱状图：Q2 FY2023 游戏业务调整期间低于指引 -17%，随后连续 17 个季度超出指引，平均超出 7.1%，最大一次为 Q2FY24 的 +23%。](../../../assets/charts/13-guidance-beat-history.svg)

| 需关注的信号 | 领先指标 | 对英伟达的影响方向 |
|---|---|---|
| 反垄断 | DOJ/FTC 起诉、SAMR 罚款、欧盟对 Hugging Face 交易的决定 | ⬇ 负面 |
| 资本开支周期 | 超大规模云厂商 2027 年资本开支指引（2027 年 1–2 月） | ± |
| 私有股权估值 | 实验室或新兴云服务商的降价融资；CoreWeave 兜底承诺被动用；$118B 担保发生任何赔付 | ⬇ 负面 |
| 定制芯片 | OpenAI–博通首个吉瓦的时间；Anthropic 2027 年的 TPU 批次 | ⬇ 负面 |
| 融资平台 | 签署最终协议；~$17B 的 Anthropic 贷款完成 | ⬆ 正面 |

## 🎯 企业发展视角

1. 英伟达的哪些承诺（兜底承诺、云协议、股权投资承诺）会被算力买方视为价格底线？这一底线对新进入者的定价是有利还是不利？
2. 如果监管机构限制“以投资换配额”，由政府承担资本的主权合作是否会成为所有厂商的主要市场进入路径？
3. AMD 的认股权证分期自 2026 年下半年起按部署里程碑归属。合作伙伴在与 AMD 共同投入之前，应要求看到哪些按时交付的证据？
4. 如果私有 AI 资产估值重置，哪些资产（光器件供应商、软件团队、已授权知识产权）会变得更便宜、更易收购？又有谁拥有足以出手的资产负债表？

## 📚 来源（Sources）

<!-- Auto-generated from the [S…] citations on this page by `make build`. Edit sources/registry/*.csv, not this list. -->

- [**S174**](../../../sources/bibliography.md#s174) OpenAI, *OpenAI and Broadcom announce strategic collaboration to deploy 10 gigawatts of OpenAI-designed AI accelerators*, 2025-10-13. [Link](https://openai.com/index/openai-and-broadcom-announce-strategic-collaboration/)
- [**S469**](../../../sources/bibliography.md#s469) Microsoft Official Blog, *Microsoft, NVIDIA and Anthropic announce strategic partnerships*, 2025-11-18. [Link](https://blogs.microsoft.com/blog/2025/11/18/microsoft-nvidia-and-anthropic-announce-strategic-partnerships/)
- [**S628**](../../../sources/bibliography.md#s628) SemiAnalysis, *OpenAI Jalapeño: Better Than Nvidia Blackwell*, 2026-08-25. [Link](https://github.com/SemiAnalysisAI/InferenceX-app/blob/main/packages/app/content/blog/openai-jalapeno-better-than-nvidia.mdx)
- [**S655**](../../../sources/bibliography.md#s655) Anthropic, *Anthropic expands partnership with Google and Broadcom for multiple gigawatts of next-generation compute*, 2026-04-06. [Link](https://www.anthropic.com/news/google-broadcom-partnership-compute)
- [**S9503**](../../../sources/bibliography.md#s9503) Business Standard (Bloomberg), *Nvidia gets subpoena from US Justice Dept as antitrust probe deepens*, 2024-09-04. [Link](https://www.business-standard.com/world-news/nvidia-gets-subpoena-from-us-justice-dept-as-antitrust-probe-deepens-124090400121_1.html)
- [**S9504**](../../../sources/bibliography.md#s9504) Business Standard, *US launches antitrust investigation into Nvidia over sales practices*, 2024-08-02. [Link](https://www.business-standard.com/world-news/us-launches-antitrust-investigation-into-nvidia-over-sales-practices-124080201689_1.html)
- [**S9505**](../../../sources/bibliography.md#s9505) JURIST, *China finds Nvidia violated antimonopoly law in preliminary probe*, 2025-09-15. [Link](https://www.jurist.org/news/2025/09/china-finds-nvidia-violated-antimonopoly-law-in-preliminary-probe/)
- [**S9511**](../../../sources/bibliography.md#s9511) Nasdaq (Qualcomm press release), *Qualcomm Completes Acquisition of Modular*, 2026-07-29. [Link](https://www.nasdaq.com/press-release/qualcomm-completes-acquisition-modular-2026-07-29)
- [**S9538**](../../../sources/bibliography.md#s9538) The Next Web, *AMD is investing $5 billion in Anthropic and deploying 2 gigawatts of Helios GPUs to run Claude*, 2026. [Link](https://thenextweb.com/news/amd-anthropic-5-billion-investment-2gw-helios-mi450)
- [**S12528**](../../../sources/bibliography.md#s12528) NVIDIA Newsroom, *NVIDIA Partners With Apollo, BlackRock, Blackstone, Brookfield, Goldman Sachs and KKR to Establish AI Compute Infrastructure Financing Platforms to Mobilize Over $500 Billion of Third-Party Capital*, 2026-08-10. [Link](https://nvidianews.nvidia.com/news/nvidia-partners-with-apollo-blackrock-blackstone-brookfield-goldman-sachs-and-kkr-to-establish-ai-compute-infrastructure-financing-platforms-to-mobilize-over-500-billion-of-third-party-capital)
- [**S13506**](../../../sources/bibliography.md#s13506) Tom's Hardware, *OpenAI signs 6 GW AMD GPU deal*, 2025-10-06. [Link](https://www.tomshardware.com/pc-components/gpus/openai-signs-6gw-amd-gpu-deal)
- [**S13511**](../../../sources/bibliography.md#s13511) Kavout, *Is Nvidia's Groq deal a masterstroke or an antitrust minefield?*, 2026. [Link](https://www.kavout.com/market-lens/is-nvidia-s-groq-deal-a-masterstroke-or-an-antitrust-minefield)
- [**S13516**](../../../sources/bibliography.md#s13516) The National, *Saudi Arabia's Humain expands Nvidia deal with 84 MW AI computing plan*, 2026-10-22. [Link](https://www.thenationalnews.com/future/technology/2026/10/22/saudi-arabias-humain-expands-nvidia-deal-with-84mw-ai-computing-plan/)
- [**S13526**](../../../sources/bibliography.md#s13526) Storyboard18, *Nvidia CEO Jensen Huang hints no further investments in OpenAI, Anthropic*, 2026. [Link](https://www.storyboard18.com/brand-makers/nvidia-ceo-jensen-huang-hints-no-further-investments-in-openai-anthropic-heres-why-91280.htm)
- [**S90015**](../../../sources/bibliography.md#s90015) DatacenterDynamics, *Nvidia plans $30bn investment in upcoming OpenAI funding round*, 2026-02. [Link](https://www.datacenterdynamics.com/en/news/nvidia-plans-30bn-investment-in-upcoming-openai-funding-round/)
- [**S90045**](../../../sources/bibliography.md#s90045) Pulse 2.0, *Microsoft to expand Azure Maia AI infrastructure to multi-gigawatt deployments starting in 2027*, 2026-10. [Link](https://pulse2.com/microsoft-to-expand-azure-maia-ai-infrastructure/)
- [**S90047**](../../../sources/bibliography.md#s90047) NVIDIA, *NVIDIA GTC DC 2026 (November 30 – December 3, 2026)*, 2026. [Link](https://www.nvidia.com/en-us/gtc-dc/topics/ai-policy/)
- [**S90058**](../../../sources/bibliography.md#s90058) Constellation Research, *Qualcomm outlines new CPU, AI accelerator roadmap, inks deal with Meta*, 2026-06-24. [Link](https://www.constellationr.com/insights/news/qualcomm-outlines-new-cpu-ai-accelerator-roadmap-inks-deal-meta)
- [**S90067**](../../../sources/bibliography.md#s90067) DatacenterDynamics, *Nvidia to purchase unsold compute capacity from CoreWeave for $6.3bn*, 2025-09-16. [Link](https://www.datacenterdynamics.com/en/news/nvidia-to-purchase-unsold-compute-capacity-from-coreweave-for-63bn/)
- [**S90072**](../../../sources/bibliography.md#s90072) Unite.AI, *Nvidia's AI sector equity stakes grow, SEC filing shows*, 2026-08. [Link](https://unite.ai/nvidias-ai-sector-equity-stakes-grow-sec-filing-shows)
- [**S90073**](../../../sources/bibliography.md#s90073) FourWeekMBA, *NVIDIA's $99 billion investment portfolio and the circular financing loop at the center of AI*, 2026-08. [Link](https://fourweekmba.com/ai-nvidia-99-billion-investment-portfolio-circular-financing-ai/)
- [**S91001**](../../../sources/bibliography.md#s91001) NVIDIA Newsroom, *NVIDIA Announces Financial Results for Third Quarter Fiscal 2027*, 2026-11-17. [Link](https://nvidianews.nvidia.com/news/nvidia-announces-financial-results-for-third-quarter-fiscal-2027)
- [**S91002**](../../../sources/bibliography.md#s91002) U.S. SEC (EDGAR), *NVIDIA Form 8-K exhibit: Q3 FY2027 press release*, 2026-11-17. [Link](https://www.sec.gov/Archives/edgar/data/0001045810/000104581026000088/q3fy27pr.htm)
- [**S91004**](../../../sources/bibliography.md#s91004) Yahoo Finance, *NVIDIA (NVDA) Q3 2027 Earnings Call Transcript*, 2026-11-18. [Link](https://finance.yahoo.com/markets/stocks/articles/nvidia-nvda-q3-2027-earnings-152811353.html)
- [**S91007**](../../../sources/bibliography.md#s91007) U.S. SEC (EDGAR), *NVIDIA Form 8-K: CEO transition (Jensen Huang resignation; Colette Kress interim CEO; Harvey C. Jones chair)*, 2026-11-12. [Link](https://www.sec.gov/Archives/edgar/data/0001045810/000104581026000082/nvidiaannouncesceotransiti.htm)
- [**S91008**](../../../sources/bibliography.md#s91008) NVIDIA Newsroom, *NVIDIA Board Reinstates Jensen Huang as President and CEO and Board Director*, 2026-11-23. [Link](https://nvidianews.nvidia.com/news/nvidia-board-reinstates-jensen-huang-as-president-ceo-and-board-director)
- [**S91012**](../../../sources/bibliography.md#s91012) CNN, *Tech stock sell-off deepens as AI fears outweigh Huang's Nvidia return*, 2026-11-25. [Link](https://us.cnn.com/2026/11/25/business/ai-sell-off-despite-huang-nvidia-return)
- [**S91013**](../../../sources/bibliography.md#s91013) StockAnalysis, *NVDA stock price history*, 2026-12-02. [Link](https://stockanalysis.com/stocks/nvda/history/)
- [**S91014**](../../../sources/bibliography.md#s91014) CNBC, *Nvidia lawyer Teter testified suspected Chinese spy asked CEO Jensen Huang for job: Meeks*, 2026-12-02. [Link](https://www.cnbc.com/2026/12/02/nvidia-tim-teter-jensen-huang-china-congress.html)
- [**S91017**](../../../sources/bibliography.md#s91017) NVIDIA Blog, *NVIDIA's Ian Buck: America's AI Factories Are Being Built at Home and Headed to Orbit*, 2026-12-01. [Link](https://blogs.nvidia.com/blog/ian-buck-gtc-dc-26/)
- [**S91019**](../../../sources/bibliography.md#s91019) AI Magazine, *NVIDIA GTC DC: Open Models, Cerebras and Agent Skills*, 2026-12-02. [Link](https://aimagazine.com/news/nvidia-gtc-dc-open-models-cerebras-and-agent-skills)
- [**S91020**](../../../sources/bibliography.md#s91020) CNBC, *Huang jokes about his ouster on stage from GTC DC*, 2026-12-02. [Link](https://www.cnbc.com/2026/12/02/jensen-huang-nvidia-gtc.html)
- [**S91024**](../../../sources/bibliography.md#s91024) Futurum Group, *Anthropic IPO makes its biggest suppliers shareholders*, 2026-11-19. [Link](https://futurumgroup.com/insights/anthropic-ipo-makes-its-biggest-suppliers-shareholders/)
- [**S91050**](../../../sources/bibliography.md#s91050) U.S. SEC (EDGAR), *NVIDIA Form 8-K exhibit: board reinstates Jensen Huang; new board committees (2026-11-23 press release)*, 2026-11-23. [Link](https://www.sec.gov/Archives/edgar/data/0001045810/000104581026000090/nov23pressrelease.htm)
- [**S91096**](../../../sources/bibliography.md#s91096) U.S. SEC (EDGAR), *Anthropic, PBC Form S-1/A (Amendment No. 3)*, 2026-11-17. [Link](https://www.sec.gov/Archives/edgar/data/2130357/000162828026074338/anthropicpbc-sx1ax3.htm)
- [**S92002**](../../../sources/bibliography.md#s92002) U.S. SEC (EDGAR), *NVIDIA Form 10-Q for the quarter ended October 25, 2026 (Q3 FY2027)*, 2026-12-09. [Link](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000101/nvda-20261025.htm)
- [**S92003**](../../../sources/bibliography.md#s92003) U.S. SEC (EDGAR), *NVIDIA 10-Q Q3 FY2027 - Note: Commitments and Contingencies (XBRL page R17)*, 2026-12-09. [Link](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000101/R17.htm)
- [**S92017**](../../../sources/bibliography.md#s92017) GSM Global News, *Full text of Huang's statement to the House Intelligence Committee (headline shortened)*, 2026-12-10. [Link](https://gsmglobalnews.com/article/d20261210-huangintel2.html)
- [**S92030**](../../../sources/bibliography.md#s92030) StockTitan, *Largest Companies by Market Cap (data through 2026-12-23)*, 2026-12-23. [Link](https://www.stocktitan.net/rankings/companies-market-cap)
- [**S92034**](../../../sources/bibliography.md#s92034) Equibles (Colette Kress), *NVDA at UBS Global Technology and AI Conference 2026 (transcript)*, 2026-12-01. [Link](https://equibles.com/stocks/nvda/documents/12ff674f-aa4d-4834-bed1-478afd0d485b)
- [**S92038**](../../../sources/bibliography.md#s92038) The Brussels Times, *EU Commission takes control of NVIDIA's AI deal with Hugging Face*, 2026-12-21. [Link](https://www.brusselstimes.com/2459809/eu-commission-takes-control-of-nvidias-ai-deal-with-hugging-face)
- [**S92039**](../../../sources/bibliography.md#s92039) Startup Fortune, *Four senators ask DOJ to scrutinize Nvidia's $12.93 billion Hugging Face deal*, 2026-12-22. [Link](https://startupfortune.com/four-senators-ask-doj-to-scrutinize-nvidias-1293-billion-hugging-face-deal/)
- [**S92043**](../../../sources/bibliography.md#s92043) NVIDIA, *NVIDIA GTC 2027 (event page)*, 2026-12. [Link](https://www.nvidia.com/gtc/)
- [**S92048**](../../../sources/bibliography.md#s92048) Reuters via Yahoo Finance, *Anthropic in Talks to Raise $17 Billion for Nvidia AI Chip Purchases, Bloomberg Reports*, 2026-12-17. [Link](https://finance.yahoo.com/technology/ai/articles/anthropic-talks-raise-17-billion-111739973.html)
- [**S92052**](../../../sources/bibliography.md#s92052) TrendForce, *NVIDIA Eyes Shift to AI Hardware Rentals for Regional Clouds: What's at Stake for Neoclouds*, 2026-12-11. [Link](https://www.trendforce.com/news/2026/12/11/news-nvidia-eyes-shift-to-ai-hardware-rentals-for-regional-clouds-whats-at-stake-for-neoclouds-and-team-green/)
- [**S92073**](../../../sources/bibliography.md#s92073) Yahoo Finance, *NVIDIA could cover 25% of losses on an Anthropic chip loan*, 2026-12-16. [Link](https://finance.yahoo.com/markets/stocks/articles/nvidia-could-cover-25-losses-105046098.html)
- [**S92155**](../../../sources/bibliography.md#s92155) Investing.com, *AMD at Barclays tech conference: AI demand outruns supply*, 2026-12-09. [Link](https://www.investing.com/news/transcripts/amd-at-barclays-tech-conference-ai-demand-outruns-supply-93CH-5077160)
- [**S92234**](../../../sources/bibliography.md#s92234) TrendForce, *TrendForce: second cut to 2027 AI server growth forecast (press release 13370)*, 2026-12-23. [Link](https://www.trendforce.com/presscenter/news/20261223-13370.html)
- [**S92242**](../../../sources/bibliography.md#s92242) Reuters via Investing.com, *S&P downgrades Nvidia by one notch amid governance concerns, export scrutiny*, 2026-12-22. [Link](https://www.investing.com/news/stock-market-news/sp-downgrades-nvidia-by-one-notch-amid-governance-concerns-export-scrutiny-5100827)
