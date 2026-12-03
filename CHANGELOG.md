# Changelog

## refresh-2026-12 — 2026-12-03

Monthly refresh. As-of date for data, charts and the pages listed below moves from 2026-11-05 to **2026-12-03**.
New facts are in [`docs/research/2026-12-refresh.md`](docs/research/2026-12-refresh.md) (which wins over the
2026-11-05 fact sheet where they differ) and cite 104 new sources, `S91001`–`S91104`
(`sources/registry/S91000-refresh-2026-12.csv`).

- **NVIDIA Q3 FY2027 (reported 2026-11-17):** revenue $115.8B, Data Center $107.6B, GAAP gross margin 74.8 %;
  Q4 guide $130B ± 3 % with a 71–72 % margin trough; FY2028 growth ~75 %. Supply and capacity commitments
  ~$390B (🟡 until the 10-Q is checked), inventory $39.7B, non-marketable equity stakes ~$65.5B (🟡). Market value
  ~$3.8T at the 2026-12-01 close after the November selloff; chapter 18's valuation scenarios re-based.
- **Governance:** Huang resigned on 2026-11-12 and was reinstated on 2026-11-23 (Kress interim CEO; Harvey C. Jones
  Chair; new board committees). The congressional China-diversion inquiry is open (🟡); the 2026-12-03 Senate
  hearing falls after the as-of date.
- **GTC DC (2026-12-01):** Kyber Galaxy orbital rack, Vera RTX PRO Server, Groq 3 LPX, Cerebras partnership,
  Nemotron 4 — "upcoming" text rewritten as past.
- **China:** $2.4B of licensed Hopper sales in Q3 then a halt; BIS remote-access rule (2026-11-19); TSMC order
  halt for Chinese designers; Entity List additions (2026-11-23); NVIDIA's pause of server shipments to four
  Southeast Asian countries.
- **Competitors and ecosystem:** AMD Q3 as reported ($8.5B data center) and ROCm 10.2; Intel Crescent Island D270
  specs and Microsoft as first EMIB customer; Qualcomm Dragonfly AI200 in customer evaluation; Marvell's ~$115B
  bid for Lumentum; Trainium3SR and Trainium4 timing; TPU 8i Max / 8tx and the reversed 8t/8i design split;
  hyperscaler capex guides (big three ~$560B); start-up marks (Etched $21B, Groq ~$3.5B own mark, Fractile ~$7B);
  HBM4, DRAM and CoWoS pricing; MLPerf Training and InferenceX results.
- **Data and charts:** 26 data files updated; 37 charts changed (30 with new titles), chart "today" markers moved to
  2026-12-03 via `CHART_ASOF`; several hard-coded alt texts made data-driven.
- **Pages:** 113 of 143 content pages updated and re-verified (Last verified 2026-12-03): executive summary, flywheel,
  README and cheat sheet; chapters 14 and 16–19 (chapter 18's valuation, governance and China risks rewritten);
  every chapter-15 competitor page; all seven case studies (CS6 corrected: China H200/Hopper revenue was booked in
  Q3, then halted); layers 02–13; primer P5. The other 30 pages were reviewed with nothing stale or are evergreen.
  A worked-example error in layer 02 (weeks of Data Center revenue) was fixed.
- **Chinese mirror:** every edited page mirrored in `zh-CN/`; Chinese alt text re-translated for the 37 changed
  charts; new `scripts/build/zh_sources.py` (run by `make build`) copies regenerated Sources lists into the
  Chinese pages (the build now runs it after `normalize.py`, which regenerates the English lists); PDFs rebuilt.

## zh-CN — 2026-11-05

Simplified-Chinese reference translation (参考译文，仅供参考；以英文原文为准).

- `zh-CN/` mirrors every content page (143 pages + glossary) with the same file names; each page opens with a
  note linking to its English original. Numbers, citations and Sources lists are kept verbatim; charts stay in
  English with Chinese alt text; Mermaid labels are translated (four sankey diagrams keep English labels).
- Print-ready A4 PDFs in five volumes in `zh-CN/pdf/` (`make zh-pdf`), with cover, table of contents with page
  numbers, running headers and a bibliography appendix.
- Tooling: `scripts/build/zh_links.py` (link rewriting, run by `make build`), `scripts/validate/check_zh.py`
  (structural parity with the English, `make zh-check`), `scripts/build/zh_pdf.py`, `mermaid_render.mjs`,
  `print_pdf.cjs`. Conventions and terminology: `zh-CN/TRANSLATION_NOTES.md`.

## v1.0 — 2026-11-05

First complete release. As-of date for data and charts: 2026-11-05.

- 12 stack layers (02–13), 5 primers, the flywheel chapter, 6 cross-cutting chapters (14–19, chapter 15 in
  11 pages), 7 case studies, executive summary, README and cheat sheet — ~221k words.
- 357 charts generated from 100+ CSVs in `data/` (`make charts`); 220 Mermaid diagrams; 15 D2/Graphviz diagrams;
  1,082 counted visuals; 1,757 registered sources.
- Transparent TCO model in `scripts/tco/` (`make tco`).
- Validation (`make validate`): citations, 30k+ links and anchors, alt text and visual quotas, Mermaid render.
- Independent QA (Phase 9): 89 numerical claims spot-checked; AMD MI455X HBM4 bandwidth corrected to 23.3 TB/s
  across the repo; chart, roadmap, glossary and consistency fixes — see `QA_LOG.md` and `docs/qa/`.
- Known limitations: 811 data rows flagged for re-verification (`docs/VERIFY_QUEUE.md`); GTC DC (2026-12-01)
  and NVIDIA Q3 FY2027 results (2026-11-17) fall after the as-of date.
