# Data Context

HARD CONTRACT: the datasets this project trains and evaluates on. `/review` checks the data
pipeline against it (gate 7). A change here is a developer decision, made before the code changes.

> Fill the TBD parts before the first feature that reads data is built.

## Sources

| Dataset | Where it comes from | Licence / consent | Contains personal data? | Allowed use |
| --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD |

A source with no recorded licence or consent is never used.

- The code cannot read this table. Each source in a data config in `configs/data/` repeats its
  row as required keys (`source`, `revision`, `licence`, `attribution`, `contains_personal_data`,
  `allowed_use`); an empty or `TBD` value stops `data prepare` before anything is downloaded,
  the values are copied into the manifest and the model card, and `/review` compares them with
  this table.
- The licence must allow training a model and the model's intended use (commercial or not);
  attribution and share-alike terms are carried into the model card. "It is on the internet" is
  not a licence.
- A hub dataset is pinned by revision and loaded with `trust_remote_code` off.
- The toy corpus in `configs/smoke/fixtures/` is synthetic or public-domain text written into
  the repository; it is the only data in git.

## Formats (one JSON object per line, UTF-8)

- `corpus` — pretraining text: `{"id": "…", "text": "…", "source": "…", "lang": "…"}`
- `sft` — optional instruction-tuning stage: `{"messages": [{"role": "system"|"user"|"assistant", "content": "…"}]}`

After tokenisation the corpus is stored as binary token shards (`uint16`/`uint32` memmap) with
an index; shards are listed in the manifest with their hashes.

- The shard dtype follows the vocabulary: `uint16` only when the vocabulary size is at most
  65,536, otherwise `uint32`. The dtype, the tokenizer hash and the end-of-text token written
  between documents are in the manifest; the loader refuses shards whose values do not match the
  model's tokenizer.
- Each split has its own shards. A training window never crosses from one split's shards into
  another's.

Every dataset version has a `manifest.json`: schema version, record counts per split, source,
revision, licence, filters, split salt and ratios, creation date and a content hash (SHA-256 of
the sorted record hashes). A dataset version never changes after it is written; a change makes a
new version with a new hash.

## Splits

- `train` / `validation` / `test`, assigned by a hash of a stable group key (source document id), so one
  group never crosses splits. Ratios: TBD (default 90 / 5 / 5).
- The group key of a `corpus` record is `<source>:<id>`, where `id` is the id of the whole source
  document — a document cut into several records keeps one id, so all its parts land in one
  split. For `sft` records it is the SHA-256 of the normalised first user message. Normalised
  means Unicode NFKC, lower-cased, whitespace collapsed.
- The hash is SHA-256 of `<split salt>:<group key>`, with the salt in the data config and the
  manifest — never Python's `hash()`. The same input, config and salt give the same splits on any
  machine.
- The `test` split is never used for training, tuning or early stopping.
- The tokenizer is trained on the `train` split only.
- `sft` data goes through the same pipeline as the corpus (validate, de-duplicate, split,
  manifest) and has its own manifest; the instruction stage trains on its `train` split and
  reports on its `validation` split.
- Changing the salt or the ratios moves test documents into training and invalidates every
  earlier baseline — a developer decision, recorded in the Decisions log.

## Storage

- Raw and processed data live in TBD (object storage / DVC remote / private Hugging Face
  dataset) — **never in git**. Git holds only manifests and pointers.
- Every real data config sets `max_documents` and `max_bytes` per source; a streaming source
  stops at the limit, and the command checks free disk before it writes.
- A request to remove a document produces a new dataset version without it; the lineage in
  MLflow (manifest hash per run) shows which checkpoints were trained on the old version, and
  what happens to them is the developer's decision.

## Quality rules (HARD)

- Records failing the schema are rejected and counted, never silently dropped or repaired.
- Exact and near duplicates are removed before splitting.
- Duplicates are found over the whole dataset version, before splitting. Exact = same
  normalised text (as above). Near = TBD — decided at /setup (options: normalised-text match
  only; MinHash similarity above a threshold in the data config, e.g. with `datasketch`;
  recommended: MinHash for web text, where the same page is mirrored with small changes). The
  method and threshold are in the manifest.
- The language filter uses the record's `lang` field by default. Detecting the language from
  the text needs a library: TBD — decided at /setup, added as a dependency with the developer's
  approval.
- Personal data is redacted or the record is excluded, per the source's consent: TBD.
- Redaction is best effort, not a guarantee. Pattern-based redaction (emails, phone numbers, plus
  the patterns in the data config) catches known shapes only, and a model trained from scratch
  can repeat rare strings from its corpus: a source flagged as containing personal data without a
  recorded basis for using it is excluded as a whole. The manifest counts redactions per pattern.
