# Methodology: State of the Label, ashwagandha supplements (ashwagandha-2026-12)

## Question

How do US ashwagandha supplement labels disclose what is inside, and how do the labeled preparation and amount compare with the preparation studied in the reviewed evidence set?

## Sample frame and selection

- **Source** — NIH Office of Dietary Supplements, Dietary Supplement Label Database (DSLD), API v9. The on-market search used `ingredient_name=ashwagandha` and `date_start=2023`. The returned pool included labels whose DSLD entry dates precede that year. Entry date was not an eligibility cutoff. DSLD reported 1586 search hits, from which 1586 IDs were retrieved. Pull date 2026-12-02.
- **Order** — Numeric DSLD IDs were shuffled with seed `20261202` using Python `random.Random`. Screening stopped when both strata filled (578 screened). The first eligible record encountered per brand was retained. Newer versions may exist.
- **Strata** — 25 single-ingredient ashwagandha products and 25 multi-ingredient products with cortisol, stress, adrenal, calm, relax or mood wording in the product name or label statement. The keyword match also covered precautions, so at least one product qualified only through a word in its warning text. At least one other stress/cortisol product lists only ashwagandha, as a blend of two forms. The selection rule counted every printed line, so a single-ingredient label that prints its withanolides on a separate line was treated as multi-ingredient. At least one label was screened out for that reason.
- **Exclusions** — Off-market products, kits or bundles, unknown physical form, products without an adult user group, labels without an ashwagandha row, multi-ingredient labels without the stress keywords, affiliate brands, and additional products from a brand already sampled. When the sample was drawn, Supplement Intelligence earned referral commissions on some products it listed. Those listings were removed on December 23, 2026. John Foster, who runs Supplement Intelligence, is an affiliate of several supplement companies ([details](https://supplement-intelligence.com/about)).

## Measurement

- The DSLD records were rendered as Supplement Facts text, with blend components below the blend header. The audit replayed the actual `analyze_supplement_label` tool through the MCP worker transport at v1.4.1, site commit `fac11dba3493b57ef3a3815d71bf9ba06cc1fe85` and snapshot `823a34946a4f2fcf5a7040d824dd8da0613e462caa4646d8a35672288a5965b6`.
- **Blend disclosure** — The report pairs the engine's proprietary-blend result with DSLD's structured blend entry and at least one component without an amount. A label that prints one combined amount for several components, without a structured blend entry, isn't counted, so the count is a minimum.
- **Extract** — The label-side classification uses the DSLD row name, forms and notes, including alternate names that can be absent from rendered text. Multiple ashwagandha components leave the whole-label extract and amount unresolved. A unique KSM-66 component that the engine compares with the study can still count as an engine comparison. Blend-header totals stay outside component amounts.
- **Amount** — The study used 600 mg/day of KSM-66 extract for 60 days in one small, single-center trial with 64 randomized adults with chronic stress. It measured serum cortisol (PMID:23439798). Ratios divide disclosed mass per labeled serving by the studied daily amount. Some KSM-66 labels direct more than one serving a day. Form and amount comparisons describe that ingredient preparation.
- **Review flags** — The audit reports the engine's review flag on the rendered input. The renderer marks rows that lack a numeric Daily Value with its own footnote. The printed label may use different wording.
- **Formulation** — Counts of active ingredients and co-ingredients omit Nutrition Facts entries such as calories, sugars and sodium. A line printed under an ingredient, such as its withanolide content, is part of that ingredient and isn't counted again.

## Reporting rules

- Aggregate outputs omit product identifiers and individual label rows.
- Positive counts below 5 are suppressed. Related cells and some stratum breakdowns are also withheld when a total or another cell could reveal a suppressed count.
- Proprietary blends are permitted under FDA labeling rules (21 CFR 101.36) when the total blend weight is listed. The audit describes label disclosure and makes no regulatory findings, finished-product claims, or medical or dosing recommendations.

## Limitations

- DSLD transcriptions can lag behind current packaging. The rendering represents the structured transcription.
- Extract classification relies on the names available in that transcription. A label may use an extract whose name does not appear in the record. At least one label counted as root powder or unspecified prints "extract" on the package, so that count may be high.
- AI agents checked the audit and compared the 17 flagged records with their label images. John Foster, who runs Supplement Intelligence, reviewed those 17 labels and signed off on December 26, 2026. AI agents alone checked the other 33.
- Results represent the recorded pull date.
