# Refresh edit brief — 2026-12-23 (working notes for editors)

This brief is for anyone updating pages in the **refresh-2026-12-23** pass (as-of date moves from **2026-12-03** to
**2026-12-23**). The facts to use are in [2026-12-23-refresh.md](2026-12-23-refresh.md); every new fact must cite the
`S92xxx` id given there. Do not add facts that are not in the fact sheet or already in the repo.

## What to change on a page

1. **Stale facts → current facts.** Replace numbers and statements that the fact sheet supersedes:

   | Topic | On the page now | Current |
   |---|---|---|
   | Q3 FY2027 10-Q | late, not found, "could not confirm" | filed **2026-12-09**; controls not effective, four material weaknesses, **no restatement** |
   | Supply commitments | $390B 🟡 | **$390B 🟢** ($203B of it in FY2028); total future commitments **$518B**; guarantees up to **$118B** |
   | Q3 net income, operating income | missing or ~ | **$65.3B**, **$77.5B** |
   | Private stakes | ~$65.5B 🟡 | **$65.5B 🟢**; all equity ~$114B; purchases **$58.1B** in nine months (was $42.4B in H1) |
   | Share price, value | ~$156.67, ~$3.8T | **$140.81** (2026-12-23), **~$3.38T**, fourth-largest; S&P rating **AA−**, negative |
   | China share of revenue | 5.6–8.2 % in FY2027 | Q3 **9.5 %** ($11.05B), so 5.6–9.5 %; H200 shipments ended in November |
   | Largest direct customers | 16 % (Q2) | Q3 **14 % / 11 % / 11 %** (36 % together) |
   | Broadcom AI | $16.7B a quarter, ~19 % of NVIDIA DC, $115B FY2027 | **$22.3B**, **~21 %**, **$125B**; FY2026 ~$58B; $230B for FY2028 not reaffirmed |
   | Senate hearing of 2026-12-03 | after the as-of date | happened; see section 1 |
   | Export law | pending in the NDAA | **S. 6088** passed both chambers, **unsigned**; President has until 2027-01-01 |
   | BIS remote-access rule | dates conflict | in force since **2026-11-19** |
   | Vera Rubin sales model | sold to clouds | regional clouds get it **only as NVIDIA-owned rentals** (2026-12-10); say the scope is unclear |
   | Marvell–Lumentum close | H1 2028 | goal **end of 2027**; FTC second request |
   | CUDA developers, downloads | ~6M, ~40M | **11M**, >900M (definition not stated) |
   | CoWoS end-2028 | ~260k wafers a month | **~240k** midpoint (220–260k) |
   | HBM share | Q2 2026 split | Q3 2026: SK hynix 44, **Samsung 35**, Micron 21 |
   | 2027 AI-server growth (TrendForce) | 36 % | **28–29 %** |
   | Micron | earlier quarter | FQ1: $63.6B revenue, **86.7 %** gross margin, HBM sold out for 2027 |
   | Oracle | earlier RPO and capex | RPO **$638B**, FY2027 capex **$90–95B**; Abilene complete (832 MW IT) |
   | CoreWeave, Nebius | earlier backlog and capex | backlog **$132.5B**; Nebius 2026 capex ~$27B |
   | H100 rental | rebound to early-2026 levels | Silicon Data index $3.19, Ornn trades $2.79 (down in December): **do not splice** |
   | PJM | three auctions at the cap | **four**; 2029/30 at $337.83, 16.3 GW short |
   | Hugging Face deal | possible EU review | European Commission **will** review it; cannot close before clearance |
   | Software versions | early-December versions | CUDA 13.5.1, Dynamo 1.8.0, TensorRT-LLM 1.3.0, Megatron Core 0.21, SGLang 1.0, vLLM 0.35.0 |

2. **Charts.** Prose that quotes a chart must match `assets/charts/CATALOG.md`. Chart messages that changed:
   - Ch. 05: 15 NVLink Fusion partners; NVIDIA networking ≥$21.0B a quarter, ~5× three suppliers together.
   - Ch. 08: NVIDIA's quarterly profit is 6–7× four system vendors together; Dell AI servers $78B guide, $22.0B in Q3,
     backlog $132.3B; Supermicro $72–82B; cooling and rack-hardware deals ~$32.8B.
   - Ch. 11: Baseten $30B vs Etched $21B; Data Center revenue over four quarters $334.1B.
   - Ch. 12: CoreWeave backlog 4.4× in 15 months; capex ÷ revenue 2.9 and 8.4; cloud commitments $28B; NVIDIA's
     stakes, pledges and guarantees up to ~$312B = 86 % of four-quarter revenue (now **includes guarantees**, so it
     is not comparable with the earlier 62 %).
   - Ch. 13: one deal log everywhere: **71 deals since 2023, 87 in total**; 18 % acquisitions; 47 stakes in customers
     and suppliers (55 on the timeline's wider definition); cash $53.5B vs ~$47B for three peers; equity purchases
     78 % of shareholder payouts over nine months.
   - Ch. 14: median on-demand H100 $3.57 (December 2026).
   - Ch. 15: Broadcom's AI year ~17× Marvell's AI revenue, ~5× Marvell's data-centre run-rate; FY2027 goal ~65 % of
     NVIDIA's FY2026 Data Center; custom ASICs ~13 % of 2026E revenue; NVIDIA 2026E share 84 % of $470B; Intel's
     data-centre segment ~7 % of NVIDIA's and ~33 % of Broadcom's AI revenue.
   - Ch. 18: P/E on FY2028 paths 8.1 / 9.8 / 16.7 / 40.2; implied growth −3.3 / −1.2 / 3.0 / 6.5 %; equity buying
     20 % of nine-month revenue vs Lucent's 24 %; PJM ~11.7× 2024/25.
   - CS1: nine-month FY2027 networking ~$53.3B; cumulative gross profit $37B / $51B / $84B. CS6: 6–10 % in FY2027.
     CS7: 0.35–0.83 GW in use; Abilene 832 MW; Pike County ~4.25 GW added.
3. **Keep history honest.** A sentence explicitly about an earlier quarter can stay; add the newer figure only where
   the page claims to be current. Some charts keep Q2 FY2027 for like-for-like quarters and say so.
4. **Confidence tags.** Follow the fact-sheet tag. Where two sources conflict, say so in one clause.
5. **Proportion.** Change a sentence or a table cell, not a section. Add at most a short sentence for something new,
   and only on the page where a reader would look for it. Do not repeat the investigation story on product pages.
6. **Last verified.** Change `Last verified:` to `2026-12-23` **only on pages you actually updated and checked**.
7. Do not edit image alt text: `sync_alt.py` syncs English, and the Chinese alt text is handled centrally.

## Rules that do not change

- Public information only. Qualcomm content is framed as questions and options, never recommendations.
- Direct quotes under 15 words and rare. No copied images.
- **Privacy:** never name private individuals or the Singapore-based cloud firm linked to the diversion reports. Use
  "a person US officials reportedly suspect of involvement in diverting NVIDIA chips to China" or "a Singapore-based
  cloud firm US officials suspect of diversion". Leave out personal-life details. NVIDIA itself is not accused: say so
  where charges are mentioned.
- Citation format in body text: `[[S92002]](<relative path to>/sources/bibliography.md#s92002)`; copy the relative
  prefix used by the page's existing citations. Do **not** edit the `## 📚 Sources` list; `make build` regenerates it.
- Keep each page's structure: do not add or remove headings, tables, images, Mermaid blocks, `<details>` blocks or
  admonitions. The Chinese mirror must keep the same skeleton.

## Chinese mirror (zh-CN/)

For every English page you edit, make the same change in `zh-CN/<same path>` following
`zh-CN/TRANSLATION_NOTES.md` (terminology §2–§5, punctuation §6). Keep numbers and `[[S…]]` tokens identical to the
English (link targets may be copied verbatim: `zh_links.py` rewrites them). Update the page's verification date, keeping
its existing form (`最近核实` or `最后核实`). Do not change image alt text or the `## 📚 来源（Sources）` list.

## Checks before you hand back (read-only; do not run `make build` or git commands that write)

```bash
python3 scripts/validate/check_zh.py | grep -E "<your pages>|check_zh"
grep -nE "2026-12-03|3\.8T|156\.67|16\.7B|\\\$115B|42\.4B|8\.2 ?%|~6M|260k" <your pages>
```

`check_zh.py` may report a citation-set mismatch on pages whose English Sources list has not been regenerated yet. That
is expected; only the body-skeleton and body-citation results matter.
