**Source-checked evidence records for supplement ingredients, a Supplement Facts label-parsing test set and totals from a 50-label ashwagandha audit, from [Supplement Intelligence](https://supplement-intelligence.com).**

### Files
- `evidence_outcomes.csv` — 7 human-study outcomes. Each records the preparation, studied daily amount + weight basis, design, sample size, effect, limitations, safety findings, DOI and PubMed link. Each was checked against its primary study; `source_access` says whether the full paper or only the abstract was available.
- `label_fixtures.csv` — synthetic Supplement Facts labels with gold parse values and reference outputs from the Supplement Intelligence label analyzer (v1.4.1).
- `ashwagandha_audit_aggregates_v1_1.csv` — totals from an audit of 50 ashwagandha labels in the NIH label database, pulled December 2, 2026. Counts below five are hidden, and no brand or product is named.
- `CITATIONS.md` — the full citation index.

### Good first notebooks
1. Group studied amounts by weight basis (elemental vs extract vs salt) and see why a label "mg" isn't always comparable with a trial "mg".
2. Score your own label parser on `label_fixtures.csv`: units, % DV, chemical forms, proprietary blends.
3. Use the records as a grounding set and check whether an LLM cites the right trial for a question.

### Important
Ingredient-level study provenance only. Not medical or dosing advice, and not a claim about any finished product.

### License & citation
CC BY 4.0. Please cite "Supplement Intelligence Open Evidence & Label Benchmark (v1.1.0)" and link https://supplement-intelligence.com. Source and changelog: https://github.com/johnfoster1012-pixel/supplement-intelligence-open-data
