# after_pipeline data

## Purpose

This folder holds the artifacts of the **after-pipeline evaluation** step: the LLM-based matching results (candidate-pair predictions and the ROR join) together with a manually labeled sample, which the sibling notebook `01_data_quality_cats.ipynb` uses to evaluate the quality of the ROR assignment along data-quality dimensions (coverage, validity, consistency, …) and to compute baseline metrics on the manual sample.

## Files

| File | Format | Description |
| --- | --- | --- |
| `predictions.csv` | CSV (comma-separated) | **Input** (32,165 data rows, matching the "32165 Einträge" log of the producing notebook). LLM predictions on candidate pairs, produced by `src/models/phi14b/05_cats_data_usage_new_prompt.ipynb` (Phi-4 with LoRA `loraNew`, run over the candidate file in `src/candidate_generation/data/`). Columns: `institution_a` (query facility), `institution_b` (candidate), `pred` (0/1), `prediction_text` (`yes`/`no`), `raw_output` (raw model output). Read by `01_data_quality_cats.ipynb` (`predictions_all`). |
| `predictions_with_ror.csv` | CSV (comma-separated) | **Input** (6,188 data rows). Produced by `src/models/phi14b/06_join_to_ror.ipynb`, which reads `predictions.csv` and `src/candidate_generation/data/cats_es_candidates.csv` and joins the predictions to the candidate details. Contains only the matched pairs (all `pred = 1`) plus the extra columns `candidate_name_clean`, `candidate_name`, `candidate_city` and `ror`. Read by `01_data_quality_cats.ipynb` (`predictions`). |
| `manual_sampling.csv` | CSV (semicolon-separated, UTF-8 with BOM) | **Input** (200 data rows). Manually labeled sample of matched pairs used as ground truth for the statistical analysis. Columns: `institution_a`, `institution_b`, `ror`, `correct` (1 = correct match, 0 = false match). No notebook in the repo writes this file — it is hand-annotated. Read by `01_data_quality_cats.ipynb` (baseline accuracy/precision/recall/F1 with a constant-Yes predictor, and the false-match list). |
| `facilities_with_multiple_ror_ids.csv` | CSV (comma-separated) | **Output** of `01_data_quality_cats.ipynb` ("Complete List saved … (339 entries)"). Facilities (`institution_a`) whose matched pairs point to more than one distinct ROR ID. Columns: `institution_a`, `anzahl_ror` (number of distinct RORs), `ror_ids` (comma-joined ROR URLs), `kandidaten` (pipe-joined candidate names). |