---
license: cc-by-4.0
language:
- en
pretty_name: Supplement Intelligence Open Evidence & Label Benchmark
size_categories:
- n<1K
task_categories:
- text-classification
- token-classification
tags:
- dietary-supplements
- nutrition
- evidence-based-medicine
- clinical-trials
- pubmed
- supplement-labels
- proprietary-blends
- benchmark
- rag
- mcp
configs:
- config_name: evidence_outcomes
  data_files:
  - split: train
    path: data/evidence_outcomes.jsonl
- config_name: label_fixtures
  data_files:
  - split: test
    path: data/label_fixtures.jsonl
- config_name: ashwagandha_audit_aggregates
  data_files:
  - split: train
    path: ashwagandha_audit_aggregates_v1_1.csv
---

# Supplement Intelligence Open Evidence & Label Benchmark (v1.1.0)

This release provides anonymized, stratum-level aggregates for the `ashwagandha-2026-12` label audit (`n=50`, 25 single-ingredient labels in stratum `A_single` and 25 stress/cortisol multi-ingredient labels in stratum `B_stress_formula`) sourced from the NIH ODS Dietary Supplement Label Database (pulled `2026-12-02`).

The seven reviewed evidence records and 25 synthetic label fixtures carry forward byte-for-byte from v1.0.0. The evidence records preserve the names of studied preparations. The label audit adds only aggregate results.

## Provenance & Engine Pin

- **Dataset version:** `1.1.0`
- **Audit status:** Checked by AI agents. John Foster, who runs Supplement Intelligence, reviewed the 17 flagged labels and signed off on December 26, 2026. Aggregate statistics only
- **Engine version:** `1.4.1`
- **Engine commit:** `fac11dba3493b57ef3a3815d71bf9ba06cc1fe85`
- **Snapshot revision:** `823a34946a4f2fcf5a7040d824dd8da0613e462caa4646d8a35672288a5965b6`
- **Canonical ingredient page:** `https://supplement-intelligence.com/ingredients/ashwagandha`
- **Trial reference:** `PMID:23439798` (see Study reference below)

## Sample

- **Source:** NIH Office of Dietary Supplements, Dietary Supplement Label Database (DSLD), API v9, pulled 2026-12-02. The search used `ingredient_name=ashwagandha` and `date_start=2023` and returned 1,586 records. Entry date was not an eligibility cutoff, so the pool includes labels first entered before 2023.
- **Selection:** DSLD IDs were shuffled with seed `20261202`. Screening stopped once both strata were full, after 578 records. One product per brand was kept.
- **Strata:** `A_single` has 25 labels where ashwagandha is the only active row. `B_stress_formula` has 25 labels with two or more active rows and cortisol, stress, adrenal, calm, relax or mood wording in the product name or label statement.
- **Exclusions:** off-market products, kits, unknown physical form, products without an adult user group, labels without an ashwagandha row, further products from a brand already sampled, and brands with a commercial relationship to Supplement Intelligence. When the sample was drawn, Supplement Intelligence earned referral commissions on some products it listed. Those listings were removed on December 23, 2026. John Foster, who runs Supplement Intelligence, is an affiliate of several supplement companies.

## Study reference (ingredient-level only)

The amount comparison uses one reviewed trial, PMID:23439798. It studied KSM-66 ashwagandha root extract at 600 mg/day (extract weight basis) for 60 days in a single-center, randomized, double-blind, placebo-controlled trial of 64 adults with chronic stress, and measured serum cortisol. It is one small trial of one preparation and says nothing about any finished product in the sample. Label amounts are per labeled serving and the trial amount is per day, so the ratio bins only describe how the two numbers compare. Some KSM-66 labels direct more than one serving a day.

## Key Notes & Suppression Rules

- **KSM-66 comparison note:** Of the nine engine comparisons, eight came from the 12 labels classified as KSM-66, and one came from a label classified as ambiguous overall because it lists both a comparable KSM-66 component and plain ashwagandha powder.
- **Small-cell suppression (`<5`):** Positive counts below five appear as `<5` without percentages. Zero counts can be reported. When a total or sibling could reveal a small count, related cells or stratum breakdowns are withheld. Withheld values use `—` in CSV and the summary and `null` in JSON. The approved KSM-66 comparison note above is the sole exception for a count of one.
- **Audit privacy:** The audit files omit sampled brand and product names, UPCs, DSLD IDs, referral links and individual label rows.
- **Evidence & compliance:** This is not medical or dosing advice and not a claim about any finished product. The audit describes label disclosure, makes no regulatory findings and does not rate brands or products. Proprietary blends are permitted under FDA labeling rules (21 CFR 101.36) when total blend weight is disclosed.

## Limitations

- DSLD transcriptions can lag behind current packaging, and the results reflect the 2026-12-02 pull.
- Extract classification relies on the names in the DSLD record. A label may use an extract whose name the record doesn't show. At least one label counted as root powder or unspecified prints "extract" on the package, so that count may be high.
- Active ingredient counts leave out lines printed under an ingredient, such as its withanolide content. The sample rule did count those lines, so a single-ingredient label that prints one was treated as multi-ingredient. The JSON and CSV names `active_ingredient_rows_median` and `active_ingredient_rows_iqr` now hold ingredient counts.
- The engine's review flags apply to the rendered Supplement Facts text, which can word footnotes differently from the printed label.
- The blend counts cover structured blend entries in DSLD. Some other labels print one combined amount for several components, so read the counts as a minimum.
- 50 labels from one database search is a small, structured sample and doesn't estimate the whole US market.

## Files

| Path | Contents |
|---|---|
| [`data/`](data/) | v1.0.0 evidence outcomes and synthetic label fixtures in JSONL and CSV, with their schemas |
| [`docs/`](docs/) | v1.0.0 citations and evidence methodology |
| [`label_audit/ashwagandha-2026-12/`](label_audit/ashwagandha-2026-12/) | Audit [aggregate JSON](label_audit/ashwagandha-2026-12/aggregate.json), [summary](label_audit/ashwagandha-2026-12/summary.md) and [audit methodology](label_audit/ashwagandha-2026-12/METHODOLOGY.md) |
| [`ashwagandha_audit_aggregates_v1_1.json`](ashwagandha_audit_aggregates_v1_1.json) | The same aggregate results with dataset metadata |
| [`ashwagandha_audit_aggregates_v1_1.csv`](ashwagandha_audit_aggregates_v1_1.csv) | One row per published or withheld aggregate cell or statistic |
| [`kaggle/`](kaggle/) | Kaggle description and settings |
| [`CHANGELOG.md`](CHANGELOG.md), [`CITATION.cff`](CITATION.cff), [`LICENSE`](LICENSE) | Changes, citation metadata and CC BY 4.0 license |

## Aggregate schema

The JSON export has a `meta` object and `results` keyed by `overall`, `A_single` and `B_stress_formula`. Each group has its sample size (`n`), count cells and their breakdowns, and formulation statistics. Count cells have `count`, `of` (denominator) and `pct` fields. Counts are integers, `"<5"` or `null`. Denominators are integers or `null`, and percentages are numbers or `null`. A wholly withheld cell has all three fields set to `null`.

The CSV starts with `dataset_version`, `audit_id`, `engine_version`, `engine_commit` and `snapshot_revision`. The `stratum` and `metric_path` together identify each row. The `value`, `denominator` and `pct` columns preserve the JSON count cell, with `—` for null fields. For sample size, median and IQR rows, only `value` is populated. The IQR is a two-number JSON array.

## Citation

Use [`CITATION.cff`](CITATION.cff) to cite the dataset. The [citation index](docs/CITATIONS.md) links to the primary studies. Report confirmed corrections through the process in [`CHANGELOG.md`](CHANGELOG.md).
