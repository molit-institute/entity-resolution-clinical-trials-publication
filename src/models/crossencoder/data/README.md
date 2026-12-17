# crossencoder data

## Purpose

This folder holds the generated training and validation sets for the **cross-encoder track** (runtime artifacts, not checked in — see below) — a sentence-transformers `CrossEncoder` (base `cross-encoder/ms-marco-MiniLM-L-6-v2`, a `BertForSequenceClassification`) fine-tuned for binary institution matching. Given a query institution (name + city) and a candidate institution (name + city), the model scores whether they refer to the same real-world facility (label `1`) or not (label `0`).

The gold-standard training pairs live in the shared main input folder **`src/data/goldstandard_training.csv`** (see `src/data/README.md`).

The folder is used by the four sibling notebooks: `01_prepare_dataset.ipynb` (data prep: CSV → JSONL + validation dataset), `03_train_cross_encoder.ipynb` (fine-tuning, loads the JSONL), `02_cross_baseline.ipynb` (pretrained baseline evaluation), and `04_evaluation.ipynb` (evaluation of the fine-tuned model, loaded from `data/institutions_crossencoder` — a runtime artifact written by `03_train_cross_encoder.ipynb`, not checked in).

## Files

| File | Format | Description |
|---|---|---|
| `dataset_cross_encoder.jsonl` | JSONL | Cross-encoder **training** set generated from `src/data/goldstandard_training.csv` (850 rows, no dedup) by **`01_prepare_dataset.ipynb`**. Each record: `{"text1", "text2", "label"}` where `text1 = "<query_name> in <query_city>"` and `text2 = "<candidate_name> in <candidate_city>"`. **Runtime artifact, not checked in** — run `01_prepare_dataset.ipynb` once after cloning (no GPU needed); loaded as the training set by `03_train_cross_encoder.ipynb`. |
| `testData_val/` | HuggingFace dataset on disk (Arrow; **runtime artifact, not checked in**) | **Validation / test** set generated from `src/data/goldstandard_testing.csv` (911 rows, semicolon-separated) by **`01_prepare_dataset.ipynb`** and saved via `save_to_disk`. Features `text1, text2, label` (`label` float32); a single `train` split with **911 examples**. Contains `data-00000-of-00001.arrow`, `dataset_info.json`, `state.json`. Run `01_prepare_dataset.ipynb` once after cloning (no GPU needed) to generate it. Loaded with `load_from_disk` by `02_cross_baseline.ipynb` and `04_evaluation.ipynb`. |
