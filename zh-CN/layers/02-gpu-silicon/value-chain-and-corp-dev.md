# GPU 芯片：价值链与企业发展视角

> [!NOTE]
> 本页为英文原文的简体中文参考译文，仅供参考；如有出入，以[英文原文](../../../layers/02-gpu-silicon/value-chain-and-corp-dev.md "English original")为准。

<sub>第 02 层 · GPU 芯片 · 约 11 分钟阅读 · 最后核实：2026-12-23</sub>

## ⚡ 要点速览

- **每一美元 GPU 收入，英伟达（NVIDIA）留下了大部分。** Epoch AI 估计，一颗 B200 的制造成本约为 $6.4K，售价为 $30–40K：
  芯片级[毛利率](../../glossary.md#gross-margin)接近 80%（估计）[[S35020]](../../../sources/bibliography.md#s35020)[[S35026]](../../../sources/bibliography.md#s35026)。公司层面 GAAP
  毛利率在 Q2 FY2027 为 75.0%，Q3 为 74.8%，随着内存成本上升，Q4 指引为 71–72% [[S405]](../../../sources/bibliography.md#s405)[[S91001]](../../../sources/bibliography.md#s91001)[[S91004]](../../../sources/bibliography.md#s91004)。
- **内存是最大的供应商份额，且仍在扩大：** [HBM](../../glossary.md#hbm) 约占 B200 制造成本的 45%（估计）[[S35020]](../../../sources/bibliography.md#s35020)；
  Bernstein 预计 2027 年 [HBM4](../../glossary.md#hbm4) 价格约为 $53/GB，约为 B200 所假设的约 $15/GB 的 3.5 倍 [[S333]](../../../sources/bibliography.md#s333)[[S35020]](../../../sources/bibliography.md#s35020)；TrendForce 预测为 $3.00–5.50/Gb（约 $24–44/GB），低于该值 🟡 [[S91063]](../../../sources/bibliography.md#s91063)。
- **台积电（TSMC）从每块 GPU 上拿到的钱不多，却掌握着最稀缺的产能：** 每颗 B200 的逻辑裸片和 CoWoS-L 约 $1.95K，
  另有约 $1K 的部件在封装中报废（估计）[[S35022]](../../../sources/bibliography.md#s35022)[[S35039]](../../../sources/bibliography.md#s35039)；英伟达预订了 2026 年约 60% 的 CoWoS 产能（估计）[[S379]](../../../sources/bibliography.md#s379)，据报道台积电正考虑将 CoWoS 价格上调最多 20% 🔴 [[S91067]](../../../sources/bibliography.md#s91067)。
- **增长最快的价值池是定制芯片：** 截至 2026 年 11 月 1 日的季度，博通（Broadcom）AI 收入达 $22.3B（同比 +245%）
  [[S92150]](../../../sources/bibliography.md#s92150)；联发科预计仅 2026 年第四季度 AI ASIC 收入就约 $2.5B（🟡）[[S92177]](../../../sources/bibliography.md#s92177)；美满电子（Marvell）截至 10 月的季度数据中心收入增长 75%，达 $2.65B [[S91075]](../../../sources/bibliography.md#s91075)。
- **英伟达通过授权和参股、而非大型并购来获取能力：** Groq（约 $20B 的授权及团队交易，价格为 🟡）
  [[S90019]](../../../sources/bibliography.md#s90019)，入股英特尔（Intel）$5B [[S468]](../../../sources/bibliography.md#s468)、新思科技（Synopsys）$2B [[S471]](../../../sources/bibliography.md#s471)，据报道入股美满电子（Marvell）$2B [[S90037]](../../../sources/bibliography.md#s90037)；$40B 收购 Arm 的交易
  则被否决 [[S466]](../../../sources/bibliography.md#s466)。
- **初创公司估值两极分化：** Cerebras 于 2026 年 5 月 IPO 募资 $5.55B [[S2504]](../../../sources/bibliography.md#s2504)，据报道 Etched 估值达
  $21B（🟡）[[S2507]](../../../sources/bibliography.md#s2507)[[S91058]](../../../sources/bibliography.md#s91058)；而 Groq 的估值被重置为约 $3.5B [[S91056]](../../../sources/bibliography.md#s91056)，SambaNova 最新一轮的报道估值则从约 $2.4B 到约 $11B 不等 🟡 [[S92196]](../../../sources/bibliography.md#s92196)[[S15518]](../../../sources/bibliography.md#s15518)。

![瀑布图：B200 成本构成估计：逻辑裸片约 $850，HBM3E 约 $2,880，CoWoS-L 封装约 $1,100，封装良率损失约 $1,000，其他约 $570，合计约 $6,400；对比约 $35,000 的售价，意味着芯片级毛利率接近 82%。](../../../assets/charts/P5-gpu-cost-build-up-waterfall.svg)

## 谁拿走了利润

具体机制见[入门 P5 —— 芯片经济学](../../primers/P5-chip-economics-101.md)：台积电制造逻辑裸片，
并将其与 HBM 一起封装在 [CoWoS](../../glossary.md#cowos) 中介层上；内存厂商销售 HBM；英伟达销售
最终产品。下图依据 Epoch AI 和 Silicon Analysts 的估计，拆分一颗约 $35K 的 B200（单 GPU 美元，估计）
[[S35020]](../../../sources/bibliography.md#s35020)[[S35022]](../../../sources/bibliography.md#s35022)[[S35039]](../../../sources/bibliography.md#s35039)。

```mermaid
sankey-beta
B200 price,NVIDIA gross profit,28600
B200 price,HBM makers,2880
B200 price,TSMC CoWoS-L packaging,1100
B200 price,Packaging yield loss,1000
B200 price,TSMC logic dies,850
B200 price,Substrate test and other,570
```

> [!TIP]
> **算例 —— 为什么芯片毛利率（约 80%）高于报告毛利率（约 75%）。** 一颗售价 $35K 的 B200，约 $6.4K 的
> 成本后剩余约 82% [[S35020]](../../../sources/bibliography.md#s35020)。英伟达报告的毛利率更低，因为它还销售含较低毛利成分的主板和机架，
> 并计提存货减值：$4.5B 的 H20 减值使 Q1 FY2026 的 GAAP 毛利率降至 60.5% [[S444]](../../../sources/bibliography.md#s444)[[S414]](../../../sources/bibliography.md#s414)。

![英伟达季度毛利率折线图：GAAP 毛利率在 Q2FY23 触底于 43.5%（游戏库存费用），在 Hopper 爬坡期间升至 75% 以上，Q1 FY2026 因 $4.5B 的 H20 出口管制费用降至 60.5%（剔除该项的非 GAAP 毛利率为 71.3%），Q3FY27 约为 75%。](../../../assets/charts/13-gross-margin-trend.svg)

> [!TIP]
> **算例 —— 内存厂商分得的份额不断上升。** B200：192 GB × 约 $15/GB ≈ $2.9K 的 HBM [[S35020]](../../../sources/bibliography.md#s35020)。Rubin：288 GB
> × Bernstein 估计的约 $53/GB ≈ **每块 GPU $15.3K**（估计）[[S333]](../../../sources/bibliography.md#s333)，约为前者的 5 倍。除非售价随之上调，否则利润将转移至
> SK 海力士、三星和美光（Micron）；从 GB300 到 Vera Rubin，内存在一个 [NVL72](../../glossary.md#nvl72) 机架估计成本中的占比将从约 9% 升至约 26%
> [[S332]](../../../sources/bibliography.md#s332)[[S331]](../../../sources/bibliography.md#s331)（见[第 03 层](../03-memory-packaging-supply-chain/index.md)）。

## 供应商、赋能者与定制芯片产业链

| 环节 | 参与者 | 获取的价值或提供的服务 | 为何重要 | 来源 |
|---|---|---|---|---|
| 晶圆代工 | 台积电 | 每颗 B200 约 $850 的逻辑裸片（估计） | 占全球前十大晶圆代工厂收入的 74%（2026 年第三季度） | [[S35022]](../../../sources/bibliography.md#s35022)[[S92263]](../../../sources/bibliography.md#s92263) |
| 封装 | 台积电 CoWoS-L | 约 $1.1K，另加约 $1K 良率损失（估计） | 英伟达约占 2026 年预订量的 60%（估计）；据报道约占 2027 年的 50–60% 🔴 | [[S35040]](../../../sources/bibliography.md#s35040)[[S35039]](../../../sources/bibliography.md#s35039)[[S379]](../../../sources/bibliography.md#s379)[[S91067]](../../../sources/bibliography.md#s91067) |
| 内存 | SK 海力士、三星、美光 | 每颗 B200 约 $2.9K 的 HBM3E（估计） | SK 海力士供应英伟达 2026 年 HBM 的 50% 以上 | [[S35020]](../../../sources/bibliography.md#s35020)[[S90039]](../../../sources/bibliography.md#s90039) |
| [EDA](../../glossary.md#eda) 与 IP | 新思科技、Cadence、Arm | 设计工具、接口 IP、CPU 核心 | 英伟达持有新思科技 $2B 股份；三家均支持 NVLink Fusion | [[S471]](../../../sources/bibliography.md#s471)[[S90031]](../../../sources/bibliography.md#s90031)[[S90036]](../../../sources/bibliography.md#s90036) |
| 设计服务 | 博通、美满电子、联发科、世芯（Alchip）、创意电子（GUC） | 把超大规模云厂商的设计转化为定制 [XPU](../../glossary.md#xpu) | 对手的赋能者；据报道英伟达向美满电子投资 $2B | [[S2516]](../../../sources/bibliography.md#s2516)[[S2517]](../../../sources/bibliography.md#s2517)[[S90037]](../../../sources/bibliography.md#s90037) |

```mermaid
flowchart LR
  H["超大规模云厂商或 AI 实验室<br/>架构与软件"] --> D["设计合作方<br/>博通 · 美满电子 · 联发科 · 世芯 · 创意电子"]
  E["EDA 与 IP<br/>新思科技 · Cadence · Arm"] --> D
  E --> N["英伟达<br/>自研 GPU 设计"]
  D --> T["台积电<br/>N3 / N2 晶圆与 CoWoS"]
  N --> T
  M["HBM 厂商<br/>SK 海力士 · 三星 · 美光"] --> T
  T --> O["ODM 与机架"]
  N --> F["NVLink Fusion<br/>芯粒与 IP"]
  F -.-> D
  classDef nvidia fill:#5F9E00,color:#ffffff,stroke:#3F6B00
  class N,F nvidia
```

[ASIC 设计合作方](../../glossary.md#asic-design-partner)提供物理设计、[SerDes](../../glossary.md#serdes) 和封装服务（世芯
拿下了 Trainium3 订单）[[S2517]](../../../sources/bibliography.md#s2517)；[NVLink Fusion](../../glossary.md#nvlink-fusion) 则把英伟达的互连架构植入了 Trainium4 [[S90034]](../../../sources/bibliography.md#s90034)。

> [!TIP]
> **算例 —— 设计服务价值池的增速快于英伟达。** 截至 2026 年 11 月 1 日的季度，
> 博通 AI 收入同比增长 245% 至 $22.3B，而英伟达截至 10 月的季度数据中心收入增长 110% 至 $107.6B
> [[S92150]](../../../sources/bibliography.md#s92150)[[S91001]](../../../sources/bibliography.md#s91001)。博通下季 $26.0B 的指引意味着单季再增约 17% [[S92151]](../../../sources/bibliography.md#s92151)：定制芯片价值池从较小的基数
> 开始复利增长——份额转移正是这样开始的。

![柱状图：2024-Q1 至 2026-Q1，博通季度 AI 半导体收入一直维持在英伟达数据中心收入的约 11-14%，随后在 2026-Q2 升至 14%（推算），2026-Q3 升至 19%，2026-Q4 升至 21%，当季博通录得 $22.3B，而英伟达为 $107.6B。博通对下一季度的指引为 $26.0B。](../../../assets/charts/02-broadcom-ai-vs-nvidia-dc.svg)

## 值得关注的私营公司

仅基于公开信息；各项估值口径不尽相同。

| 公司 | 业务 | 阶段 / 最近一次公开融资 | 为何重要 | 来源 |
|---|---|---|---|---|
| Cerebras | [晶圆级](../../glossary.md#wafer-scale)引擎，44 GB SRAM | 2026 年 5 月 IPO，募资 $5.55B；据报道估值约 $40–56B；剩余履约义务（RPO）$26.1B（2026 年第三季度）[[S91055]](../../../sources/bibliography.md#s91055) | 一种成功上市的非 GPU 架构 | [[S2504]](../../../sources/bibliography.md#s2504)[[S2505]](../../../sources/bibliography.md#s2505)[[S166]](../../../sources/bibliography.md#s166) |
| Groq | 基于 SRAM 的 [LPU](../../glossary.md#lpu) | 英伟达授权及团队交易，约 $20B（2025 年 12 月）；上一轮估值约 $6.9B；2026 年 8 月重置为投后约 $3.5B，后寻求 $8B 投前估值，截至 2026-12-23 尚未完成 🟡 [[S91056]](../../../sources/bibliography.md#s91056) | 在位者付出约 3 倍溢价将其吸纳 | [[S90018]](../../../sources/bibliography.md#s90018)[[S90019]](../../../sources/bibliography.md#s90019) |
| Etched | 仅支持 Transformer 的 ASIC（Sohu） | $300M C 轮，估值 $10.3B（2026 年 7 月），随后 $700M D 轮，估值 $21B（2026 年 8 月，🟡）；据报道 Jane Street 为首个量产客户 | 极致专用化 | [[S2507]](../../../sources/bibliography.md#s2507)[[S171]](../../../sources/bibliography.md#s171)[[S91058]](../../../sources/bibliography.md#s91058) |
| MatX | 专注 LLM 的加速器 | $500M B 轮（2026 年 2 月，🟡）；2027 年出货 | 在台积电投片、资金充裕的新进入者 | [[S2508]](../../../sources/bibliography.md#s2508) |
| Tenstorrent | RISC-V AI 芯片及可授权 IP | $1.5B E 轮，估值 $6.2B（2026 年 10 月，🟡）；D 轮为 $693M，投前估值 $2B（2024 年 12 月） | 开放 IP 模式，而不只是卖芯片 | [[S15516]](../../../sources/bibliography.md#s15516)[[S2509]](../../../sources/bibliography.md#s2509)[[S169]](../../../sources/bibliography.md#s169) |
| d-Matrix | 数字存内计算 | $275M C 轮，估值 $2B（2025 年 11 月）；Raptor（2027 年第四季度推出机架）通过 NVLink Fusion 接入 🟡 | 攻克内存墙 | [[S2511]](../../../sources/bibliography.md#s2511)[[S170]](../../../sources/bibliography.md#s170)[[S91059]](../../../sources/bibliography.md#s91059) |
| Fractile | 逻辑芯片上堆叠 DRAM | $720M C 轮，估值约 $7B（2026 年 11 月，🟡）；首批芯片 2027 年 | 尚未出货即获定价 | [[S91057]](../../../sources/bibliography.md#s91057) |
| Lightmatter | 光子互连 | $400M D 轮，估值 $4.4B（2024 年 10 月） | 光学纵向扩展链路 | [[S2510]](../../../sources/bibliography.md#s2510) |
| SambaNova | 可重构数据流芯片 | F 轮已售出 $969.5M（2026 年 12 月）；报道估值为约 $11B 或约 $2.4B 🟡，2021 年为 $5B；SN50 将搭载于 Supermicro 系统出货 | 与英特尔约 $1.6B（含债务）的洽谈停滞后获得新融资 | [[S92196]](../../../sources/bibliography.md#s92196)[[S15518]](../../../sources/bibliography.md#s15518)[[S2512]](../../../sources/bibliography.md#s2512)[[S91061]](../../../sources/bibliography.md#s91061) |

> [!TIP]
> **算例 —— 如何解读一轮融资。** Tenstorrent 以 $2B 的*投前*估值融资约 $693M [[S2509]](../../../sources/bibliography.md#s2509)，因此
> 投后估值约为 $2.7B，新投资者持股约 26%（0.693 ÷ 2.693）。据报道，Etched 的估值从 >$5B（2026 年 1 月）
> 升至 $10.3B（2026 年 7 月），六个月内翻倍，依据的是预订单而非实际出货量 [[S2506]](../../../sources/bibliography.md#s2506)[[S2507]](../../../sources/bibliography.md#s2507)；
> 一个月后又升至 $21B（🟡），再次翻倍 [[S91058]](../../../sources/bibliography.md#s91058)。

![AI 芯片初创企业估值横向柱状图：Cerebras 在 2026 年 5 月 IPO 时约 $40B（有报道称完全稀释后最高约 $56B）；Etched $21B（D 轮，2026 年 8 月，有报道）；Groq 与英伟达约 $20B 的授权与团队交易（2025 年 12 月）；Lightmatter $4.4B（2024 年 10 月）；Celestial AI 获美满电子 $3.25B 预付对价（2026 年 2 月）；Fractile 约 $7B（2026 年 11 月，尚无芯片）；Tenstorrent $6.2B（2026 年 10 月）；Taalas 约 $2.9B，被 AMD 收购（2026 年 11 月）；d-Matrix $2.0B（2025 年 11 月）；SambaNova 据报道 2026 年 F 轮估值约 $11B，但另一家媒体对此提出异议，称约为 $2.4B。](../../../assets/charts/02-chip-startup-valuations.svg)

## 本层的并购历史

| 年份 | 交易 | 金额 | 结果 | 来源 |
|---|---|---|---|---|
| 2000 | 英伟达收购 3dfx 图形资产 | $70M | 整合了 PC 图形市场 | [[S400]](../../../sources/bibliography.md#s400)[[S484]](../../../sources/bibliography.md#s484) |
| 2006 | 英伟达收购 PortalPlayer | $357M | 为 Tegra SoC 产品线奠定基础 | [[S400]](../../../sources/bibliography.md#s400)[[S484]](../../../sources/bibliography.md#s484) |
| 2011 | 英伟达收购 Icera（调制解调器） | $367M | 2015 年关停 | [[S400]](../../../sources/bibliography.md#s400)[[S484]](../../../sources/bibliography.md#s484) |
| 2019 | 英特尔收购 Habana Labs | 约 $2B | Gaudi 未达成 2024 年目标 | [[S2514]](../../../sources/bibliography.md#s2514)[[S668]](../../../sources/bibliography.md#s668) |
| 2020–22 | 英伟达竞购 Arm | $40B | 遭否决；交易终止 | [[S465]](../../../sources/bibliography.md#s465)[[S466]](../../../sources/bibliography.md#s466) |
| 2025 | 英伟达授权 Groq 技术并招揽其团队 | 约 $20B（据报道） | Groq 3 LPU 进入 Vera Rubin 平台 | [[S90019]](../../../sources/bibliography.md#s90019)[[S113]](../../../sources/bibliography.md#s113) |
| 2025 | 英伟达入股英特尔和新思科技 | $5B 和 $2B | x86 + NVLink CPU；加速 EDA | [[S468]](../../../sources/bibliography.md#s468)[[S471]](../../../sources/bibliography.md#s471) |
| 2026 | 美满电子收购 Celestial AI | 预付 $3.25B，另加[或有对价（earn-out）](../../glossary.md#earn-out) | 光子内存互连架构 | [[S2513]](../../../sources/bibliography.md#s2513) |
| 2026 | AMD 收购 Taalas | 约 $2.9B，其中至多约 $1.4B 为或有对价 | 11 月完成交割；面向特定模型的推理芯片 | [[S92160]](../../../sources/bibliography.md#s92160)[[S92161]](../../../sources/bibliography.md#s92161) |

> [!TIP]
> **算例 —— 以英伟达自己的“货币”衡量它为 Groq 付出的代价。** 约 $20B（🟡 据报道）约为 Groq 上一轮私募
> 估值（约 $6.9B）的 2.9 倍 [[S90019]](../../../sources/bibliography.md#s90019)，约相当于英伟达 Q2 FY2027 数据中心收入的 **3 周**（$89.0B ÷ 13 周
> ≈ 每周 $6.8B）[[S405]](../../../sources/bibliography.md#s405)，按 Q3 的 $107.6B 计约为 2.4 周 [[S91001]](../../../sources/bibliography.md#s91001)。“授权 + [收购式招聘（acquihire）](../../glossary.md#acquihire)”的结构规避了并购审查，但
> Groq 前员工已起诉其董事会 [[S118]](../../../sources/bibliography.md#s118)。

**[Q8 · 价值池与并购机会]** 最大的价值池仍是英伟达约 75–80% 的芯片毛利
[[S405]](../../../sources/bibliography.md#s405)[[S35020]](../../../sources/bibliography.md#s35020)。有两个价值池增长更快：一是**内存**，因为 HBM 正朝着占芯片成本过半的方向发展；二是**定制
芯片设计服务**，博通 AI 收入相当于英伟达数据中心收入的比例已从约 12% 升至约 21%
[[S333]](../../../sources/bibliography.md#s333)[[S92150]](../../../sources/bibliography.md#s92150)。英伟达的模式是通过授权、收购式招聘和少数股权投资，把合作伙伴拉入其
生态；而大型芯片收购要么被否决（Arm），要么令人失望（英特尔收购的 Habana）。

<details>
<summary>🔧 技术细节：为什么对在位者而言授权优于收购</summary>

- **监管路径。** 非独家授权加人员招聘，使 Groq 仍作为持续经营的实体存在（GroqCloud 继续运营）[[S90018]](../../../sources/bibliography.md#s90018)。
- **速度。** 交易完成约八个月后，Groq 3 LPU 即在三星 4 nm 上投产 [[S506]](../../../sources/bibliography.md#s506)。
- **杠杆。** 入股英特尔、新思科技和美满电子，无需收购即可把 CPU、EDA 和定制 XPU 与 [NVLink](../../glossary.md#nvlink) 绑定
  [[S468]](../../../sources/bibliography.md#s468)[[S471]](../../../sources/bibliography.md#s471)[[S90037]](../../../sources/bibliography.md#s90037)。

</details>

## 🎯 企业发展视角

1. 高通（Qualcomm）是服务器 CPU 领域的 NVLink Fusion 合作伙伴 [[S90031]](../../../sources/bibliography.md#s90031)，同时销售 AI200/AI250 推理产品线
   [[S173]](../../../sources/bibliography.md#s173)。这两项押注各自瞄准哪个价值池：英伟达的生态，还是定制与推理价值池？
2. 博通 AI 收入约为英伟达数据中心收入的 21%，联发科 2027 年目标约 $16B 并指向区间上沿 🟡
   [[S92150]](../../../sources/bibliography.md#s92150)[[S92177]](../../../sources/bibliography.md#s92177)；另据报道，联发科是 TPU 8t 的设计方，郭明錤称其从博通手中获得了 2027 年的部分出货量 🔴 [[S91087]](../../../sources/bibliography.md#s91087)[[S91088]](../../../sources/bibliography.md#s91088)。一家移动 SoC 公司的 SerDes、封装和能效能力能否迁移到设计
   服务上？哪些锚定客户仍未敲定合作方？
3. Groq 以约为上一轮估值 3 倍的价格出售，而 SambaNova 与英特尔的洽谈停滞于其 2021 年估值的零头，之后才有新投资者入场 [[S92196]](../../../sources/bibliography.md#s92196)。哪些尽调
   信号（量产客户、软件、团队留存）把两者区分开来？
4. HBM 是最稀缺、涨价最快的投入要素。在 Celestial AI 已归入美满电子之后，还有哪些独立的“内存墙”
   解决方案（存内计算、光子技术、重 LPDDR 设计）可作为合作对象？
5. “授权 + 收购式招聘”的结构推进迅速，但容易招致诉讼 [[S118]](../../../sources/bibliography.md#s118)。如果买方与标的公司的客户存在竞争，监管机构、员工和
   客户将如何看待这样的交易？

## 📚 来源（Sources）

<!-- Auto-generated from the [S…] citations on this page by `make build`. Edit sources/registry/*.csv, not this list. -->

- [**S113**](../../../sources/bibliography.md#s113) Tom's Hardware, *How Nvidia's $20 billion Groq 3 LPU deal reshapes the Nvidia Vera Rubin Platform*, 2026-03. [Link](https://www.tomshardware.com/tech-industry/semiconductors/nvidias-20-billion-groq-deal-produces-its-first-chip)
- [**S118**](../../../sources/bibliography.md#s118) Tom's Hardware, *Former Groq engineers sue board over $20 billion Nvidia deal*, 2026. [Link](https://www.tomshardware.com/tech-industry/semiconductors/former-groq-engineers-sue-board-over-usd20-billion-nvidia-deal-saying-it-handed-nvidia-the-lpu-and-the-team-that-built-it-plaintiffs-allege-the-board-kept-billions-from-other-shareholders)
- [**S166**](../../../sources/bibliography.md#s166) Cerebras, *Cerebras Systems Unveils World's Fastest AI Chip with 4 Trillion Transistors (WSE-3)*, 2024-03-13. [Link](https://www.cerebras.ai/press-release/cerebras-announces-third-generation-wafer-scale-engine)
- [**S169**](../../../sources/bibliography.md#s169) Tenstorrent, *Tenstorrent Blackhole*, 2025. [Link](https://tenstorrent.com/hardware/blackhole)
- [**S170**](../../../sources/bibliography.md#s170) d-Matrix, *d-Matrix Corsair inference platform*, 2024-11-19. [Link](https://www.d-matrix.ai/product/)
- [**S171**](../../../sources/bibliography.md#s171) Etched, *Etched is Making the Biggest Bet in AI (Sohu announcement)*, 2024-06-25. [Link](https://www.etched.com/announcing-etched)
- [**S173**](../../../sources/bibliography.md#s173) Qualcomm, *Qualcomm Unveils AI200 and AI250 - Redefining Rack-Scale Data Center Inference*, 2025-10-27. [Link](https://www.qualcomm.com/news/releases/2025/10/qualcomm-unveils-ai200-and-ai250-redefining-rack-scale-data-cent)
- [**S331**](../../../sources/bibliography.md#s331) Wccftech, *NVIDIA's Vera Rubin rack hit with 435% memory price surge, pushing HBM4 & LPDDR5X bill to $2M of $7.8M total*, 2026-05. [Link](https://wccftech.com/nvidia-vera-rubin-rack-hit-with-memory-price-surge-pushing-hbm4-lpddr5x-bill-to-2m-of-7-8m-total/)
- [**S332**](../../../sources/bibliography.md#s332) Tiger Brokers (iTiger), *Morgan Stanley's BOM analysis of NVIDIA's Rubin: GPU share declines; PCB, MLCC and ABF substrate values soar*, 2026-05-20. [Link](https://www.itiger.com/news/1188068712)
- [**S333**](../../../sources/bibliography.md#s333) Wccftech, *Bernstein warns NVIDIA's Vera Rubin racks will hit $9.1 million as HBM4 prices triple to $53 per gigabyte*, 2026-07. [Link](https://wccftech.com/bernstein-warns-nvidias-vera-rubin-racks-will-hit-9-1-million-as-hbm4-prices-triple-to-53-per-gigabyte/)
- [**S379**](../../../sources/bibliography.md#s379) TrendForce News, *TSMC CoWoS capacity and customer allocation estimates (TrendForce / Morgan Stanley, as reported)*, 2025. [Link](https://www.trendforce.com/news/)
- [**S400**](../../../sources/bibliography.md#s400) U.S. Securities and Exchange Commission (EDGAR), *NVIDIA Corporation Form 10-K annual reports FY2001–FY2019 (EDGAR filing index)*, 2019-02-21. [Link](https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0001045810&type=10-K&dateb=&owner=include&count=40)
- [**S405**](../../../sources/bibliography.md#s405) NVIDIA Corporation via SEC EDGAR, *NVIDIA Announces Financial Results for Second Quarter Fiscal 2027 (Form 8-K exhibit 99.1)*, 2026-08-26. [Link](https://www.sec.gov/Archives/edgar/data/0001045810/000104581026000073/q2fy27pr.htm)
- [**S414**](../../../sources/bibliography.md#s414) NVIDIA Corporation via SEC EDGAR, *NVIDIA Corporation Form 10-Q for quarter ended April 27, 2025*, 2025-05-28. [Link](https://www.sec.gov/Archives/edgar/data/1045810/000104581025000116/nvda-20250427.htm)
- [**S444**](../../../sources/bibliography.md#s444) NVIDIA Corporation, *NVIDIA Announces Financial Results for First Quarter Fiscal 2026 (press release with CFO commentary)*, 2025-05-28. [Link](https://nvidianews.nvidia.com/news/nvidia-announces-financial-results-for-first-quarter-fiscal-2026)
- [**S465**](../../../sources/bibliography.md#s465) NVIDIA Newsroom, *NVIDIA to Acquire Arm for $40 Billion, Creating World's Premier Computing Company for the Age of AI*, 2020-09-13. [Link](https://nvidianews.nvidia.com/news/nvidia-to-acquire-arm-for-40-billion-creating-worlds-premier-computing-company-for-the-age-of-ai)
- [**S466**](../../../sources/bibliography.md#s466) NVIDIA Newsroom, *NVIDIA and SoftBank Group Announce Termination of NVIDIA's Acquisition of Arm Limited*, 2022-02-08. [Link](https://nvidianews.nvidia.com/news/nvidia-and-softbank-group-announce-termination-of-nvidias-acquisition-of-arm-limited)
- [**S468**](../../../sources/bibliography.md#s468) NVIDIA Newsroom, *NVIDIA and Intel to Develop AI Infrastructure and Personal Computing Products*, 2025-09-18. [Link](https://nvidianews.nvidia.com/news/nvidia-and-intel-to-develop-ai-infrastructure-and-personal-computing-products)
- [**S471**](../../../sources/bibliography.md#s471) NVIDIA Newsroom, *NVIDIA and Synopsys strategic partnership; NVIDIA $2B investment in Synopsys common stock*, 2025-12-01. [Link](https://nvidianews.nvidia.com/)
- [**S484**](../../../sources/bibliography.md#s484) NVIDIA press releases as summarised in NVIDIA 10-K filings and contemporaneous press, *History of NVIDIA acquisitions 2000–2013 (3dfx assets, MediaQ, ULi, Hybrid Graphics, PortalPlayer, mental images, Ageia, Icera, The Portland Group)*, 2013-07. [Link](https://en.wikipedia.org/wiki/Nvidia)
- [**S506**](../../../sources/bibliography.md#s506) SamMobile, *Samsung Foundry begins mass production of NVIDIA Groq 3 LPX chip*, 2026-08-25. [Link](https://www.sammobile.com/news/samsung-foundry-mass-production-nvidia-groq-3-lpx-chip/)
- [**S668**](../../../sources/bibliography.md#s668) Reuters (as reported), *Intel says it will not hit $500 million Gaudi 3 revenue target for 2024*, 2024-10-31. [Link](https://www.reuters.com/technology/)
- [**S2504**](../../../sources/bibliography.md#s2504) TechCrunch, *Cerebras raises $5.5B kicking off 2026's IPO season with a bang*, 2026-05-14. [Link](https://techcrunch.com/2026/05/14/cerebras-raises-5-5b-kicking-off-2026s-ipo-season-with-a-bang)
- [**S2505**](../../../sources/bibliography.md#s2505) Dealroom, *Cerebras raises $5.55B in biggest US IPO of 2026*, 2026-05. [Link](https://dealroom.co/news/128936-cerebras-raises-5-55b-in-biggest-us-ipo-of-2026/)
- [**S2506**](../../../sources/bibliography.md#s2506) DatacenterDynamics, *Etched raises $500m for a $5bn valuation - report*, 2026-01. [Link](https://www.datacenterdynamics.com/en/news/etchedai-raises-500m-for-a-5bn-valuation-report/)
- [**S2507**](../../../sources/bibliography.md#s2507) AI Weekly, *Etched closes $300M Series C at $10.3B led by Sequoia, books ~$1B in pre-orders for Sohu*, 2026-07. [Link](https://aiweekly.co/alerts/etched-closes-300m-series-c-at-103b-led-by-sequoia-books-1b-in-pre-orders-for)
- [**S2508**](../../../sources/bibliography.md#s2508) AI2.Work, *MatX raises $500M to build AI chips*, 2026-02-24. [Link](https://ai2.work/blog/matx-raises-500m-to-build-ai-chips-that-beat-nvidia-by-10x)
- [**S2509**](../../../sources/bibliography.md#s2509) TechPowerUp, *Tenstorrent closes $693M+ of Series D funding led by Samsung Securities and AFW Partners*, 2024-12-02. [Link](https://techpowerup.com/329396/tenstorrent-closes-usd-693m-of-series-d-funding-led-by-samsung-securities-and-afw-partners)
- [**S2510**](../../../sources/bibliography.md#s2510) Bloomberg, *Photonic Computing Startup Lightmatter Reaches $4.4 Billion Valuation*, 2024-10-16. [Link](https://www.bloomberg.com/news/articles/2024-10-16/photonic-computing-startup-lightmatter-reaches-4-4-billion-valuation)
- [**S2511**](../../../sources/bibliography.md#s2511) Converge Digest, *d-Matrix raises $275 million to accelerate the age of AI inference*, 2025-11-12. [Link](https://convergedigest.com/d-matrix-raises-275-million-to-accelerate-the-age-of-ai-inference/)
- [**S2512**](../../../sources/bibliography.md#s2512) Verdict, *Intel pursues SambaNova acquisition amid AI expansion plans*, 2025-12. [Link](https://www.verdict.co.uk/intel-sambanova-acquisition/)
- [**S2513**](../../../sources/bibliography.md#s2513) Business Wire (Marvell), *Marvell Completes Acquisition of Celestial AI*, 2026-02-02. [Link](https://www.businesswire.com/news/home/20260201331090/en/marvell-completes-acquisition-of-celestial-ai)
- [**S2514**](../../../sources/bibliography.md#s2514) bit-tech, *Intel acquires AI chipmaker, Habana Labs*, 2019-12-16. [Link](https://www.bit-tech.net/news/tech/cpus/intel-acquires-ai-chipmaker-habana-labs/1/)
- [**S2516**](../../../sources/bibliography.md#s2516) Broadcom Inc. via SEC EDGAR, *Broadcom Inc. Announces Third Quarter Fiscal Year 2026 Financial Results (Form 8-K exhibit 99.1)*, 2026-09. [Link](https://www.sec.gov/Archives/edgar/data/0001730168/000173016826000076/avgo-08022026x8kxex99.htm)
- [**S2517**](../../../sources/bibliography.md#s2517) TrendForce, *CSPs accelerate ASIC push in 2H26, challenging NVIDIA as MediaTek, GUC, Alchip benefit*, 2026-03-20. [Link](https://www.trendforce.com/news/2026/03/20/news-csps-accelerate-asic-push-in-2h26-challenging-nvidia-as-mediatek-guc-alchip-benefit/)
- [**S15516**](../../../sources/bibliography.md#s15516) DatacenterDynamics, *AI chip start-up Tenstorrent raises $1.5bn at $6.2bn valuation*, 2026-10-19. [Link](https://datacenterdynamics.com/en/news/ai-chip-startup-tenstorrent-raises-15bn-at-62bn-valuation)
- [**S15518**](../../../sources/bibliography.md#s15518) Cadena 3, *SambaNova capta 1.000 millones y alcanza una valoracion de 11.000 millones*, 2026-07. [Link](https://www.cadena3.com/noticia/tecnologia/sambanova-capta-1000-millones-y-alcanza-una-valoracion-de-11000-millones_570907)
- [**S35020**](../../../sources/bibliography.md#s35020) Epoch AI, *NVIDIA's B200 costs around $6,400 to produce, with memory accounting for half*, 2025-12. [Link](https://epoch.ai/data-insights/b200-cost-breakdown)
- [**S35022**](../../../sources/bibliography.md#s35022) Silicon Analysts, *NVIDIA B200 (Blackwell) cost breakdown*, 2026. [Link](https://siliconanalysts.com/analysis/nvidia-b200-blackwell-cost-breakdown)
- [**S35026**](../../../sources/bibliography.md#s35026) Tom's Hardware, *Nvidia's Jensen Huang says Blackwell GPU to cost $30,000-$40,000, later clarifies that pricing will vary as they won't sell just the chip*, 2024-03-19. [Link](https://www.tomshardware.com/pc-components/gpus/nvidias-jensen-huang-says-blackwell-gpu-to-cost-dollar30000-dollar40000-later-clarifies-that-pricing-will-vary-as-they-wont-sell-just-the-chip)
- [**S35039**](../../../sources/bibliography.md#s35039) FourWeekMBA, *The 14% Paradox: Why Nvidia's GPU Silicon Costs Less Than Its Packaging*, 2026. [Link](https://fourweekmba.com/the-14-paradox-why-nvidias-gpu-silicon-costs-less-than-its-packaging)
- [**S35040**](../../../sources/bibliography.md#s35040) Silicon Analysts, *CoWoS packaging cost: chiplet vs monolithic (2026)*, 2026. [Link](https://siliconanalysts.com/analysis/cowos-packaging-cost-chiplet-vs-monolithic-2026)
- [**S90018**](../../../sources/bibliography.md#s90018) Constellation Research, *Nvidia's Groq deal: acquisition, acquihire or creative licensing deal?*, 2025-12. [Link](https://www.constellationr.com/insights/news/nvidias-groq-deal-acquisition-acquihire-or-creative-licensing-deal)
- [**S90019**](../../../sources/bibliography.md#s90019) TechSpot, *Nvidia's $20 billion Groq deal looks a lot like an acquisition*, 2025-12. [Link](https://www.techspot.com/news/110723-nvidia-20-billion-groq-deal-looks-lot-like.html)
- [**S90031**](../../../sources/bibliography.md#s90031) ServeTheHome, *NVIDIA announces NVLink Fusion bringing NVLink to third-party CPUs and accelerators*, 2025-05-19. [Link](https://www.servethehome.com/nvidia-announces-nvlink-fusion-bringing-nvlink-to-third-party-cpus-and-accelerators/nvlink-fusion-partners/)
- [**S90034**](../../../sources/bibliography.md#s90034) NAND Research, *AWS releases Trainium3, teases Trainium4*, 2025-12. [Link](https://nand-research.com/research-note-aws-releases-trainium3-teases-trainium4/4/)
- [**S90036**](../../../sources/bibliography.md#s90036) Converge Digest, *Arm extends Neoverse with NVIDIA NVLink Fusion*, 2025-11. [Link](https://convergedigest.com/arm-extends-neoverse-with-nvidia-nvlink-fusion/)
- [**S90037**](../../../sources/bibliography.md#s90037) Converge Digest, *NVIDIA invests $2B in Marvell to extend NVLink Fusion AI ecosystem*, 2026-03. [Link](https://convergedigest.com/nvidia-invests-2b-in-marvell-to-extend-nvlink-fusion-ai-ecosystem/)
- [**S90039**](../../../sources/bibliography.md#s90039) TrendForce, *Samsung, SK hynix reportedly tapped as NVIDIA Rubin HBM4 suppliers; shipments could start in March*, 2026-03-09. [Link](https://www.trendforce.com/news/2026/03/09/news-samsung-sk%E2%80%AFhynix-reportedly-tapped-as-nvidia-rubin-hbm4-suppliers-shipments-could-start-in-march/)
- [**S91001**](../../../sources/bibliography.md#s91001) NVIDIA Newsroom, *NVIDIA Announces Financial Results for Third Quarter Fiscal 2027*, 2026-11-17. [Link](https://nvidianews.nvidia.com/news/nvidia-announces-financial-results-for-third-quarter-fiscal-2027)
- [**S91004**](../../../sources/bibliography.md#s91004) Yahoo Finance, *NVIDIA (NVDA) Q3 2027 Earnings Call Transcript*, 2026-11-18. [Link](https://finance.yahoo.com/markets/stocks/articles/nvidia-nvda-q3-2027-earnings-152811353.html)
- [**S91055**](../../../sources/bibliography.md#s91055) U.S. SEC (EDGAR), *Cerebras Systems Form 8-K: third quarter 2026 financial results*, 2026-11-12. [Link](https://www.sec.gov/Archives/edgar/data/0002021728/000162828026073366/cbrsannouncesfinancialresu.htm)
- [**S91056**](../../../sources/bibliography.md#s91056) Bloomberg, *Neocloud Groq Aims to Double Value to $8 Billion Amid AI Selloff*, 2026-11-06. [Link](https://www.bloomberg.com/news/articles/2026-11-06/neocloud-groq-aims-to-double-value-to-8-billion-amid-ai-selloff)
- [**S91057**](../../../sources/bibliography.md#s91057) DatacenterDynamics, *UK chip startup Fractile valued at $7bn following $720m Series C funding round*, 2026-11-11. [Link](https://www.datacenterdynamics.com/en/news/uk-chip-startup-fractile-valued-at-7bn-following-720m-series-c-funding-round/)
- [**S91058**](../../../sources/bibliography.md#s91058) TechCrunch, *Etched's valuation doubles to $21B in a month*, 2026-08-18. [Link](https://techcrunch.com/2026/08/18/etcheds-valuation-doubles-to-21b-in-a-month/)
- [**S91059**](../../../sources/bibliography.md#s91059) SiliconANGLE, *Raptor chip stacks 3D DRAM to tackle inference memory limits*, 2026-11-19. [Link](https://siliconangle.com/2026/11/19/raptor-chip-stacks-3d-dram-tackle-inference-memory-limits-sc26/)
- [**S91061**](../../../sources/bibliography.md#s91061) DatacenterDynamics, *SambaNova partners with Supermicro for SN50 RDU deployments*, 2026-11-03. [Link](https://www.datacenterdynamics.com/en/news/sambanova-partners-with-supermicro-for-sn50-rdu-deployments/)
- [**S91063**](../../../sources/bibliography.md#s91063) Tech Times, *HBM4 Memory Price Forecast: TrendForce Sees $3 to $5.50 Per Gigabit Next Year*, 2026-11-18. [Link](https://www.techtimes.com/articles/331031/20261118/hbm4-memory-price-forecast-trendforce-sees-3-550-per-gigabit-next-year-205-now.htm)
- [**S91067**](../../../sources/bibliography.md#s91067) TrendForce, *TSMC Reportedly Eyes 20% CoWoS Price Hike…*, 2026-10-27. [Link](https://www.trendforce.com/news/2026/10/27/news-tsmc-reportedly-eyes-20-cowos-price-hike-skips-equipment-price-renegotiations-amid-ai-demand-surge/)
- [**S91075**](../../../sources/bibliography.md#s91075) Marvell IR, *Marvell Technology, Inc. Reports Third Quarter of Fiscal Year 2027 Financial Results…*, 2026-12-01. [Link](https://investor.marvell.com/news-events/press-releases/detail/1045/marvell-technology-inc-reports-third-quarter-of-fiscal-year-2027-financial-results-and-provides-update-on-lumentum-transaction)
- [**S91087**](../../../sources/bibliography.md#s91087) Investing.com (via Yahoo Finance), *Google reportedly cuts Broadcom-designed TPU plans, eyes more MediaTek chips*, 2026-11-20. [Link](https://finance.yahoo.com/technology/ai/articles/google-reportedly-cuts-broadcom-designed-165518878.html)
- [**S91088**](../../../sources/bibliography.md#s91088) StockAnalysis, *Broadcom falls 11% after an analyst says Google cut 2027 orders for its TPU 8i chips*, 2026-11-20. [Link](https://stockanalysis.com/news/broadcom-falls-google-tpu-cut-mediatek/)
- [**S92150**](../../../sources/bibliography.md#s92150) U.S. SEC (EDGAR), *Broadcom Form 8-K exhibit 99.1: fourth quarter and fiscal year 2026 results*, 2026-12-09. [Link](https://www.sec.gov/Archives/edgar/data/0001730168/000173016826000089/avgo-11012026x8kxex99.htm)
- [**S92151**](../../../sources/bibliography.md#s92151) Motley Fool (via Yahoo Finance), *Broadcom (AVGO) Q4 2026 Earnings Call Transcript*, 2026-12-09. [Link](https://finance.yahoo.com/markets/stocks/articles/broadcom-avgo-q4-2026-earnings-153026247.html)
- [**S92160**](../../../sources/bibliography.md#s92160) AMD Newsroom, *AMD completes acquisition of Taalas to advance AI inference innovation*, 2026-11-17. [Link](https://newsroom.amd.com/news/amd-completes-acquisition-taalas-advance-ai-inference-innovation/)
- [**S92161**](../../../sources/bibliography.md#s92161) U.S. SEC (EDGAR), *AMD Form 10-Q for the quarter ended 2026-09-26*, 2026-11-03. [Link](https://www.sec.gov/Archives/edgar/data/0000002488/000000248826000191/amd-20260926.htm)
- [**S92177**](../../../sources/bibliography.md#s92177) TrendForce, *MediaTek Confirms Second AI ASIC Customer for 2028 Production; First ASIC Shipments Begin in Sept.*, 2026-10-30. [Link](https://www.trendforce.com/news/2026/10/30/news-mediatek-confirms-second-ai-asic-customer-for-2028-production-first-asic-shipments-begin-in-sept/)
- [**S92196**](../../../sources/bibliography.md#s92196) U.S. SEC (EDGAR), *SambaNova Systems Form D (Series F)*, 2026-12-04. [Link](https://www.sec.gov/Archives/edgar/data/1733073/000173307326000002/primary_doc.xml)
- [**S92263**](../../../sources/bibliography.md#s92263) TrendForce, *TrendForce: top ten foundry revenue 3Q26 (press release 13349)*, 2026-12-10. [Link](https://www.trendforce.com/presscenter/news/20261210-13349.html)
