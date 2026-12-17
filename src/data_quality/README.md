# Data quality

This track measures **whether the facility data improves before vs. after the matching pipeline**. It is the *measurement* track of the thesis: it establishes a baseline data-quality picture on the raw registry data (before any model is applied), and then re-measures quality after the pipeline has assigned ROR IDs, so the pipeline's effect can be quantified.

It has two phases in two subfolders:

| Phase | Folder | When it runs | Input | Question it answers |
|---|---|---|---|---|
| **Before** | `before_pipeline/` | *before* any model/matching | raw location list (`before_pipeline/data/locations.json`) | What is the quality of the raw data — duplicates, garbage entries, missing fields? |
| **After** | `after_pipeline/` | *after* the phi14b ROR assignment | LLM ROR predictions + candidate list | What is the quality of the ROR assignment on real CATS data? |

The two phases are independent of each other — no data flows from one to the other. They are two "measurements" taken at different points of the overall workflow.

## before_pipeline/ — baseline quality on the raw locations

Run top to bottom (the `NN_` prefix is the order). Input is the raw facility list `before_pipeline/data/locations.json` (checked in; extracted from the clinical-trial registries — not produced by any notebook).

1. **`01_cleaning_and_deduplication.ipynb`**
   - *Why:* the raw registry data is noisy — placeholders (`Investigational Site`, `Local Institution`), site codes, bare region names, and spelling variants of the same institution.
   - *What:* (a) garbage-filters and exact-dedups the list → `data/locations_clean.json` (11,302 facilities) — this clean list is the input for **candidate generation**; (b) clusters spelling variants via an Elasticsearch fuzzy search + a final merge pass → `data/merged_clusters.json` — the deduplicated base for the sampling step.
2. **`02_sampling.ipynb`**
   - *Why:* the ~11k clusters are too many to review by hand.
   - *What:* draws a statistically representative sample via Cochran's formula (95% confidence, ±5% margin, p = 0.5, finite-population correction, fixed seed 42 for reproducibility) → `data/sampling_95_5.json`.
3. **`03_data_quality_analysis.ipynb`**
   - *Why:* quantify the baseline data-quality issues on that sample.
   - *What:* computes the quality criteria step by step (consistency / exact-duplicate rate, and the other dimensions) on `sampling_95_5.json`.

## after_pipeline/ — quality of the ROR assignment on real CATS data

1. **`01_data_quality_cats.ipynb`**
   - *Why:* measure how well the LLM-based ROR assignment actually works on the full CATS dataset.
   - *What:* evaluates the matching along the data-quality dimensions — coverage, validity, consistency, completeness, conformity, variability, uniqueness — plus a "facilities with multiple ROR IDs" analysis and a statistical analysis of the manually labeled sample.

## Cross-track dependencies

- `before_pipeline/` needs `locations.json` plus a **local Elasticsearch** at `http://localhost:9200` — `01_cleaning_and_deduplication.ipynb` builds its `locations` index there for the fuzzy-clustering step (setup: see `src/candidate_generation/README.md`).
- `after_pipeline/01_data_quality_cats.ipynb` is the one step that depends on other tracks. It reads:
  - `after_pipeline/data/predictions.csv` + `predictions_with_ror.csv` — the LLM ROR-assignment outputs of the **phi14b** track (`models/phi14b/`), checked in here;
  - `candidate_generation/data/cats_es_candidates.csv` — the candidate list from **candidate generation**;
  - `after_pipeline/data/manual_sampling.csv` — a manually labeled sample for the statistical analysis.

See [`before_pipeline/data/README.md`](before_pipeline/data/README.md) and [`after_pipeline/data/README.md`](after_pipeline/data/README.md) for file-level details.
