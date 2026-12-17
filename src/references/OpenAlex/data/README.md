# OpenAlex reference data

## Purpose

OpenAlex is an open catalog of scholarly entities; its **institutions** index provides canonical institution records (display names, alternatives, acronyms, cities, and ROR IDs) that serve as the candidate base for matching noisy CTG/CATS facility strings to canonical ROR identifiers. This folder holds the OpenAlex side of that workflow: the merged OpenAlex institutions dump (checked-in snapshot — see below). Collection happens in the sibling notebook `01_collect_openalex_dump.ipynb` (parent dir); the index build and candidate search live in `src/candidate_generation/01_elasticsearch_data.ipynb`, which reads the dump from this folder via `../references/OpenAlex/data/all_institutions.jsonl`.

## Files

| File | Format | Description |
|---|---|---|
| `all_institutions.jsonl` | JSONL | **Checked-in snapshot** of the merged OpenAlex institutions dump: one JSON institution record per line (120,658 records, ~183 MB). `01_collect_openalex_dump.ipynb` produces it: the download cell fetches the `.gz` parts from `s3://openalex/data/jsonl/institutions/` into `openalex_institutions/`, and the merge cell concatenates them (`.gz` parts are read directly as gzip-compressed JSONL — no separate decompression step). The checked-in file is a **snapshot** of the merged dump; run the notebook to refresh it or to regenerate it from a different OpenAlex export. It is the input of `src/candidate_generation/01_elasticsearch_data.ipynb` (`DUMP_PATH = "../references/OpenAlex/data/all_institutions.jsonl"`), which streams it line by line, keeps only German institutions (`geo.country_code == "DE"`), and bulk-loads them into the local Elasticsearch index `openalex_institutions_de`. |

## Pipeline context

- **Collection:** `01_collect_openalex_dump.ipynb` downloads the OpenAlex institutions dump (`.gz` files) from `s3://openalex/data/jsonl/institutions/` into a local `openalex_institutions/` directory, then merges the parts (`.gz` read directly as gzip-compressed JSONL) into `all_institutions.jsonl`. The checked-in `all_institutions.jsonl` is a snapshot that can be used as-is; run the notebook to refresh it.
- **Index build & candidate search:** `src/candidate_generation/01_elasticsearch_data.ipynb` streams `all_institutions.jsonl`, filters to `country_code == "DE"`, and bulk-loads a local Elasticsearch index `openalex_institutions_de` (text fields for `display_name`, alternatives, acronyms, associated institutions; keyword fields for `country_code`, `city`, `ror`). For each cleaned CATS facility (from `src/data_quality/before_pipeline/data/locations_clean.json`) it runs a fuzzy `multi_match` query (top-10) and classifies `city_relation` (`EQUAL`, `PREFIX`, `CONTAINED`, `MISSING`, `DIFFERENT`) after city normalization.
