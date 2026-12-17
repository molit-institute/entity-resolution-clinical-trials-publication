# Candidate generation

This track produces the **full candidate list** for the whole matching task. For every cleaned CATS facility it retrieves the most likely OpenAlex institution matches — each carrying a ROR ID — from a local Elasticsearch index. The result is the large, *unlabeled* dataset that the trained model is **applied to** in order to assign ROR IDs at scale.

> **Not to be confused with `src/data/`:** `src/data/` is the small, manually *labeled* gold standard (850 train + 911 test pairs) used to *train and evaluate* the models. This folder holds the large, *unlabeled* candidate list for the cleaned facilities that have at least one OpenAlex match (8,415 of the 11,302 cleaned facility–city pairs; pairs without a match are absent) — the data the trained model is *applied to* in order to assign ROR IDs at scale.

## Notebook

There is a single notebook in this track:

1. `01_elasticsearch_data.ipynb` — builds the Elasticsearch index (`openalex_institutions_de`) from the OpenAlex dump and queries it for every cleaned facility, writing `data/cats_es_candidates.csv` and `data/cats_es_candidates.json`.

## Inputs (dependencies)

This track needs three things produced elsewhere (all checked in except Elasticsearch itself):

- **Cleaned locations** — `src/data_quality/before_pipeline/data/locations_clean.json`, produced by `src/data_quality/before_pipeline/01_cleaning_and_deduplication.ipynb`.
- **OpenAlex institution dump** — `src/references/OpenAlex/data/all_institutions.jsonl`, produced by `src/references/OpenAlex/01_collect_openalex_dump.ipynb` (re-run only if the dump is missing/stale).
- **A local Elasticsearch** running at `http://localhost:9200`. The notebook deletes/recreates its `openalex_institutions_de` index on every run, so no manual index setup is needed — only a running server. Setup (as done by the author): download the Elasticsearch distribution from <https://www.elastic.co/downloads/elasticsearch>, extract it, and start it — on Windows: `bin\elasticsearch.bat`, on Linux/macOS: `bin/elasticsearch` — then wait until `http://localhost:9200` responds. The repo pins the Python client `elasticsearch==9.5.1` (`src/requirements.txt`), so use a compatible ES 9.x server.

## Outputs (and who consumes them)

- `data/cats_es_candidates.csv` — the full candidate list, 32,165 pairs, one row per (facility, candidate) with the ES score and the candidate's ROR ID. Consumed by:
  - `src/models/phi14b/06_join_to_ror.ipynb` (ROR lookup for the matched pairs)
  - `src/data_quality/after_pipeline/01_data_quality_cats.ipynb` (quality evaluation)
- `data/cats_es_candidates.json` — the raw Elasticsearch hits, kept for inspection.
- The same candidate pairs are also available, prompt-formatted, as `src/models/phi14b/data/cats_es_candidates.jsonl` (runtime artifact, not checked in — generated from `data/cats_es_candidates.csv` by the `PREPARE CANDIDATE LIST (CSV -> JSONL)` cell in `src/models/phi14b/05_cats_data_usage_new_prompt.ipynb`), which that notebook reads for LLM scoring over all pairs.

See [`data/README.md`](data/README.md) for file-level details (columns, formats).
