# Data Context

HARD CONTRACT: the datasets this project trains and evaluates on. `/review` checks the data
pipeline against it (gate 7). A change here is a developer decision, made before the code changes.

> Fill the TBD parts before the first feature that reads data is built.

## Sources

| Dataset | Where it comes from | Licence / consent | Contains personal data? | Allowed use |
| --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD |

A source with no recorded licence or consent is never used.

## Formats (one JSON object per line, UTF-8)

- `corpus` — pretraining text: `{"id": "…", "text": "…", "source": "…", "lang": "…"}`
- `sft` — optional instruction-tuning stage: `{"messages": [{"role": "system"|"user"|"assistant", "content": "…"}]}`

After tokenisation the corpus is stored as binary token shards (`uint16`/`uint32` memmap) with
an index; shards are listed in the manifest with their hashes.

Every dataset version has a `manifest.json`: schema version, record counts per split, source,
filters, creation date and a content hash (SHA-256 of the sorted record hashes).

## Splits

- `train` / `validation` / `test`, assigned by a hash of a stable group key (source document id), so one
  group never crosses splits. Ratios: TBD (default 90 / 5 / 5).
- The `test` split is never used for training, tuning or early stopping.

## Storage

- Raw and processed data live in TBD (object storage / DVC remote / private Hugging Face
  dataset) — **never in git**. Git holds only manifests and pointers.

## Quality rules (HARD)

- Records failing the schema are rejected and counted, never silently dropped or repaired.
- Exact and near duplicates are removed before splitting.
- Personal data is redacted or the record is excluded, per the source's consent: TBD.
