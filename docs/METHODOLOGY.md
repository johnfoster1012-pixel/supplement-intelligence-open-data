# Methodology

## What a record is
Each row of `evidence_outcomes` is **one outcome from one human study** of a supplement ingredient. It records the preparation studied, the daily amount and the weight basis of that amount (`elemental`, `extract`, `salt`, `EPA+DHA`, or `unverified`), the design and size, the effect as reported, the study's limitations and safety findings, and the primary citation.

## What "reviewed" means
Only records with `editorial_status: "reviewed"` in the Supplement Intelligence evidence file are exported. For each one, figures were checked against the primary study, and `source_locator` names the table or section they came from. `source_access` records whether the full text or only the abstract was available. In this release that was the full paper for 6 records and only the abstract for 1 (PMID:34111592). `source_verified_at` and `last_evidence_review` give the dates. Where a value could not be verified it stays `null` (for example `amount_mg_per_day` when the weight basis is unresolved). It is never estimated.

## Assessments
Where present, `assessment_verdict` and `assessment_grade` rate the evidence for **that study outcome only**. They are not a rating of any product and not a treatment claim. Some records carry no assessment; those columns are blank.

## Ingredient evidence is not product evidence
A study of one preparation at one daily amount says nothing direct about a finished product that uses a different form, amount or combination. Studied amounts describe what a trial used. They are not a recommendation.

> Ingredient-level study provenance only; not personalized medical or dosing advice and not a finished-product claim.

## Label fixtures
`label_fixtures` are synthetic Supplement Facts labels taken verbatim from the analyzer's own regression tests. `gold` lists only the values those tests assert. `engine_output_v1_4_1` is the output of the Supplement Intelligence MCP tool `analyze_supplement_label` (v1.4.1, the version the public server runs), cached with its `snapshot_revision`. `obtained_via` says how each output was obtained. Tests labelled `fixture` were sent to the tool as `text` (the tool accepts only `text` or `ocr`). Line-level amount cases were sent wrapped in a minimal label (`input_wrapper`). Every gold value matches the cached engine output, and the upstream test suite passed in CI at the source commit.

## Provenance
- Source: https://github.com/johnfoster1012-pixel/supplement-intelligence at commit `fac11db` (MCP server v1.4.1)
- Dataset version: 1.0.0 (2026-12-02)
- Corrections: see `CHANGELOG.md`
