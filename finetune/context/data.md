# Data Context

HARD CONTRACT: the datasets this project trains and evaluates on. `/review` checks the data
pipeline against it (gate 7). A change here is a developer decision, made before the code changes.

> Fill the TBD parts before the first feature that reads data is built.

## Sources

| Dataset | Where it comes from | Licence / consent | Contains personal data? | Allowed use |
| --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD |

A source with no recorded licence or consent is never used.

- The code cannot read this table. Each data config in `configs/data/` repeats the row as
  required keys (`source`, `licence`, `consent`, `contains_personal_data`, `allowed_use`); an
  empty or `TBD` value stops `data prepare`, the values are copied into the manifest and the
  model card, and `/review` compares them with this table.
- The licence must allow training a model and the model's intended use (commercial or not). The
  model card carries the most restrictive terms of the base model and of every dataset used.
- The smoke fixtures in `configs/smoke/fixtures/` are synthetic and written for this project;
  they are the only data in git.

## Formats (one JSON object per line, UTF-8)

- `sft` — LLM fine-tuning: `{"messages": [{"role": "system"|"user"|"assistant", "content": "…"}], "meta": {…}}`
- `retrieval` — embedding / reranker fine-tuning: `{"query": "…", "positive": "…", "negatives": ["…"]}`
- `preference` — preference tuning: `{"prompt": "…", "chosen": "…", "rejected": "…"}`

These are exactly the formats written by FEAT-11 "Training Data Export" of the RAG templates
(`agentic-ai-templates`); change them only together.

`preference` data is validated, de-duplicated, split and stored like the others, but no feature
in this template trains on it yet (preference tuning is a developer decision and a new feature).

Every dataset version has a `manifest.json`: schema version, record counts per split, source,
licence and consent, filters, split salt and ratios, creation date and a content hash (SHA-256 of
the sorted record hashes). A dataset version never changes after it is written; a change makes a
new version with a new hash.

## Splits

- `train` / `validation` / `test`, assigned by a hash of a stable group key (conversation id for `sft` / `preference`, query for `retrieval`), so one
  group never crosses splits. Ratios: TBD (default 90 / 5 / 5).
- The group key is `meta.conversation_id` for `sft` and `preference` records; a record without
  one is grouped by the SHA-256 of its normalised first user message (`sft`) or prompt
  (`preference`). For `retrieval` it is the normalised query. Normalised means Unicode NFKC,
  lower-cased, whitespace collapsed. Records grouped by the fallback are counted in the manifest.
- The hash is SHA-256 of `<split salt>:<group key>`, with the salt in the data config and the
  manifest — never Python's `hash()`. The same input, config and salt give the same splits on any
  machine.
- Split labels that arrive with the data (the RAG export assigns its own) are ignored: splits
  are assigned here, once, after de-duplication, over everything in the dataset version.
- The `test` split is never used for training, tuning or early stopping.
- `retrieval` evaluation uses one fixed candidate corpus per dataset version: every distinct
  passage (positives and negatives) of all three splits, listed in the manifest with a hash.
  Queries are split; the corpus is shared, as it is in production search.
- Hard negatives mined in addition to the dataset's own are mined for the `train` split only,
  from that corpus, with the base model — never with a model that was tuned on the data.
- When a new dataset version replaces an old one, records keep their split as long as salt and
  group key are unchanged; changing the salt or the ratios moves test examples into training and
  invalidates every earlier baseline — a developer decision, recorded in the Decisions log.

## Storage

- Raw and processed data live in TBD (object storage / DVC remote / private Hugging Face
  dataset) — **never in git**. Git holds only manifests and pointers.
- A request to delete someone's data produces a new dataset version without it; the lineage in
  MLflow (manifest hash per run) shows which models were trained on the old version, and what
  happens to those models is the developer's decision.

## Quality rules (HARD)

- Records failing the schema are rejected and counted, never silently dropped or repaired.
- Exact and near duplicates are removed before splitting.
- Duplicates are found over the whole dataset version, before splitting. Exact = same
  normalised text (as above) of the record's content. Near = TBD — decided at /setup (options:
  normalised-text match only; MinHash similarity above a threshold in the data config, e.g. with
  `datasketch`; recommended: normalised-text match first, MinHash added when the eval shows
  paraphrased leaks). The method and threshold are in the manifest.
- Personal data is redacted or the record is excluded, per the source's consent: TBD.
- Redaction is best effort, not a guarantee. Pattern-based redaction (emails, phone numbers, card
  numbers, plus the patterns in the data config) catches known shapes only, so it is never the
  reason data may be used: a source flagged as containing personal data without recorded consent
  is excluded as a whole. The manifest counts redactions per pattern. The detector is TBD —
  decided at /setup (options: the config's regular expressions only; a named-entity detector
  added as a dependency; recommended: regular expressions plus a manual review sample before the
  first real run).
