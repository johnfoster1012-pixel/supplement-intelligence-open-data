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
---

# Supplement Intelligence Open Evidence & Label Benchmark (v1.0.0)

**The Supplement Intelligence Open Evidence & Label Benchmark is a small, source-checked dataset of human-study evidence records for supplement ingredients, plus a test set for parsing Supplement Facts labels.** It is published by [Supplement Intelligence](https://supplement-intelligence.com), an evidence-first supplement reference. It is the same data that powers the public Supplement Intelligence MCP server (`https://mcp.supplement-intelligence.com/mcp`, v1.4.1).

## What's inside

| Config | Rows | What one row is |
|---|---|---|
| `evidence_outcomes` | 7 | One outcome from one human study, checked against its primary study (the full paper, or only the abstract where `source_access` says so): preparation, studied daily amount **and its weight basis**, design, sample size, effect, limitations, safety findings, citation and DOI |
| `label_fixtures` | 25 | One synthetic Supplement Facts label (or label line) with gold parse values and the v1.4.1 analyzer's reference output |

| Ingredient | Preparation | Outcome | Design | n randomized | PubMed |
|---|---|---|---|---|---|
| ashwagandha | KSM-66 | serum cortisol | Single-center randomized, double-blind, placebo-controlled trial | 64 | [PMID:23439798](https://pubmed.ncbi.nlm.nih.gov/23439798/) |
| uva-ursi | Defined uva ursi extract tablets | Urinary symptom burden | Double-blind randomized comparison in primary care | 398 | [PMID:34111592](https://pubmed.ncbi.nlm.nih.gov/34111592/) |
| horsetail | Standardized dried Equisetum arvense extract | Short-term diuresis | Randomized double-blind crossover trial | 36 | [PMID:24723963](https://pubmed.ncbi.nlm.nih.gov/24723963/) |
| berberine | Berberine hydrochloride | HbA1c | Single-center randomized active-comparator pilot, Study A. | 36 | [PMID:18442638](https://pubmed.ncbi.nlm.nih.gov/18442638/) |
| creatine-monohydrate | Creatine monohydrate | Muscle total creatine | Group 3 before-and-after study. | not reported | [PMID:8828669](https://pubmed.ncbi.nlm.nih.gov/8828669/) |
| magnesium | Magnesium citrate | Systolic blood pressure | Randomized, double-blind, placebo-controlled, 4-arm parallel trial. Blood pressure was a secondary outcome. | 164 | [PMID:35253448](https://pubmed.ncbi.nlm.nih.gov/35253448/) |
| omega-3 | Omega-3-acid ethyl esters (prescription Lovaza) | Serum triglycerides | Randomized, double-blind, placebo-controlled, 3-period crossover (8-week periods, 6-week washouts). Triglycerides were not the stated primary outcome (flow-mediated dilation was). | 28 | [PMID:21159789](https://pubmed.ncbi.nlm.nih.gov/21159789/) |

## Why it exists

Most supplement datasets list ingredients. Few record **which preparation was studied, at what daily amount, and on what weight basis** (elemental, extract or salt). Without those, a label can't fairly be compared with a trial. Every record here keeps them, along with the trial's limitations.

## Intended uses

- Grounding/RAG evaluation: does an AI answer cite the right trial, preparation and outcome?
- Label-parsing benchmarks: units (mg, mcg, g, IU, CFU), % Daily Value, chemical forms, and proprietary blends with undisclosed amounts.
- Teaching evidence literacy: ingredient-level evidence vs finished-product claims.

## Not for

Ingredient-level study provenance only. **This is not medical or dosing advice, and not a claim about any finished product.** Studied amounts describe what a trial used, not a recommendation.

## Loading

```python
from datasets import load_dataset
evidence = load_dataset("jfoster1012/supplement-evidence-label-benchmark", "evidence_outcomes")
labels = load_dataset("jfoster1012/supplement-evidence-label-benchmark", "label_fixtures")
```

## Provenance & versioning

Exported from `johnfoster1012-pixel/supplement-intelligence` at commit `fac11db` (release v1.4.1). Only records with `editorial_status: "reviewed"` are included. Source verification dates are in `source_verified_at`. Corrections are logged in `CHANGELOG.md`. The canonical, human-readable page for each ingredient is in `canonical_url`.

## FAQ

**How is a record "reviewed"?** Each figure is checked against the primary study, with a locator (table or section) recorded in `source_locator`. `source_access` says whether the full paper or only the abstract was available. In this release that was the full paper for 6 records and only the abstract for 1 (PMID:34111592).
**Why so few records?** Each record takes a full source check. Records are added in reviewed batches, and v1.1 will add anonymized label-audit aggregates.
**Can I use it commercially?** Yes, under CC BY 4.0, with attribution.

## Citation

Please cite with the `CITATION.cff` in this repository, and link to https://supplement-intelligence.com.

- GitHub: https://github.com/johnfoster1012-pixel/supplement-intelligence-open-data · Kaggle: https://www.kaggle.com/datasets/jfoster1012/supplement-evidence-label-benchmark · Site: https://supplement-intelligence.com
