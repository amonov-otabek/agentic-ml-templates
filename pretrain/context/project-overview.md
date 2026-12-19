# Project Overview

Planned foundation of the `pretrain` template. Every agent reads this before any feature work.

## What we are building

A project to **train your own small language model from zero**: build the corpus, train the
tokenizer, define a decoder-only transformer, pretrain it, optionally instruction-tune it so it
can chat, evaluate it, and export it to Ollama.

## Goals

1. A complete, reproducible pretraining pipeline that runs end to end on a micro model in
   minutes and scales to the chosen preset on real GPUs.
2. Honest measurement: loss, perplexity and fixed-prompt samples for every kept checkpoint.

## Core flows

1. Collect and clean a text corpus with recorded licences; de-duplicate; split; write a manifest.
2. Train a BPE tokenizer on the training split; tokenise the corpus into binary shards.
3. Build the model from a size preset; pretrain with warmup + cosine schedule, mixed precision, checkpoints and resume.
4. Optionally instruction-tune on chat data; evaluate; export to GGUF and Ollama.

## Roles

| Role | Description |
| --- | --- |
| ML engineer | owns configs and compute budget, runs training, accepts baselines |

## Key constraints

- A from-scratch model of this size is for learning, research and narrow domains — it does not
  replace a ready model. For product quality, fine-tune a ready model (`finetune`) instead.
- Corpus licences are binding: only sources recorded in `context/data.md`.
- GPU runs cost money: an agent never starts one without the developer's go-ahead.

## In scope (this milestone)

- Feature areas become `context/features/` specs; the first is FEAT-01 (setup).

## Out of scope

- Fine-tuning ready models (see `finetune`). Serving infrastructure (see `python-local-llm-api`).
