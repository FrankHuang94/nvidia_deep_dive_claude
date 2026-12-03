# Refresh edit brief — 2026-12 (working notes for editors)

This brief is for anyone updating pages in the **refresh-2026-12** pass (as-of date moves from **2026-11-05** to
**2026-12-03**). The facts to use are in [2026-12-refresh.md](2026-12-refresh.md); every new fact must cite the
`S91xxx` id given there. Do not add facts that are not in the fact sheet or already in the repo.

## What to change on a page

1. **Stale facts → current facts.** Replace numbers and statements that the fact sheet supersedes, for example:
   - Latest quarter: Q2 FY2027 ($96.2B revenue, $89.0B Data Center, 75.0% GM) → **Q3 FY2027** ($115.8B, $107.6B,
     74.8%); guidance: "$108B Q3 guide" → **$130B ± 3 % Q4 guide**, GM trough 71–72 % in Q4, FY2028 ~**75 %**
     growth (was ~70 %).
   - Supply commitments $279B → **$390B** (🟡 until the 10-Q is checked); inventory $39.7B.
   - Non-marketable stakes $51.2B → **~$65.5B** (🟡); Naver $1B; Anthropic IPO and Class N placement.
   - Market value: anything built on **~$5.5T** → **~$3.8T** (2026-12-01 close $156.67); the November selloff.
   - Events that were "upcoming" on 2026-11-05 (Q3 results on 2026-11-17, GTC DC on 2026-12-01) are now past:
     rewrite in the past tense with what actually happened (Kyber Galaxy orbital rack, Vera RTX PRO Server, Groq 3
     LPX, Cerebras partnership, Nemotron 4; Huang did not give the keynote).
   - Governance: Huang resigned 2026-11-12 and was reinstated 2026-11-23; Kress was interim CEO; Harvey C. Jones
     became Chair. The congressional China-diversion inquiry is open (🟡); the 2026-12-03 Senate hearing outcome
     is after the as-of date.
2. **Keep history honest.** A sentence that is explicitly about an earlier quarter ("in Q2 FY2027 one buyer was
   16 %") can stay; add the newer figure only where the page claims to be current.
3. **Confidence tags.** Keep 🟢/🟡/🔴 on forward-looking or disputed claims, following the fact-sheet tag. Where
   two sources conflict, say so in one clause.
4. **Last verified.** Change `Last verified: 2026-11-05` to `Last verified: 2026-12-03` **only on pages you
   actually updated and checked**.
5. **Charts.** Several chart titles and numbers changed (see `assets/charts/CATALOG.md`). If prose quotes a
   chart's numbers, make it match the catalog. Do not edit image alt text in English pages (`sync_alt.py` syncs it).

## Rules that do not change

- Public information only. Qualcomm content is framed as questions and options, never recommendations.
- Direct quotes under 15 words and rare. No copied images.
- **Privacy:** never name the private individual connected to the CEO resignation reports, or the Singapore-based
  firm linked to those reports (it was added to the Entity List on 2026-11-23; describe it without its name). Use: "a person US officials reportedly suspect of involvement in diverting NVIDIA chips
  to China" (or "a Singapore-based cloud firm US officials suspect of diversion").
- Citation format in body text: `[[S91001]](<relative path to>/sources/bibliography.md#s91001)` — copy the
  relative prefix used by the page's existing citations. Do **not** edit the `## 📚 Sources` list; `make build`
  regenerates it.
- Keep each page's structure: do not add or remove headings, tables, images, Mermaid blocks, `<details>` blocks or
  admonitions unless necessary — the Chinese mirror must keep the same skeleton.

## Chinese mirror (zh-CN/)

For every English page you edit, make the same change in `zh-CN/<same path>` following
`zh-CN/TRANSLATION_NOTES.md` (terminology §2–§5, punctuation §6). Keep numbers and `[[S…]]` tokens identical to the
English (link targets may be copied verbatim from the English — `zh_links.py` rewrites them). Update
`最近核实：2026-12-03` on the same pages. Chinese image alt text for the charts regenerated so far has already been
updated centrally — do not change image alt text. Do not
edit the `## 📚 来源（Sources）` list — `zh_sources.py` copies it from the English.

## Checks before you hand back (read-only; do not run `make build`, other editors work in parallel)

```bash
python3 scripts/validate/check_zh.py | grep -E "<your pages>|check_zh"
grep -n "2026-11-05\|\$279B\|\$96.2B\|\$108B\|5.5T" <your pages>
```

`check_zh.py` will report a citation-set mismatch on pages whose English Sources list has not been regenerated
yet — that is expected; only the body-skeleton and body-citation results matter.
