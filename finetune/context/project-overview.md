# Project Overview

Planned foundation of the `finetune` template. Every agent reads this before any feature work.

## What we are building

A **fine-tuning project** for open models: take a ready LLM (Llama, Qwen, Mistral, Gemma) and
teach it your task, tone and output format with LoRA / QLoRA — and improve RAG search by
fine-tuning the embedding model and the reranker on your own data. The result is evaluated
against the base model and exported to Ollama.

## Goals

1. A reproducible path from an exported dataset to an evaluated, served model.
2. Proof, not impressions: every tuned model is compared with its base on held-out data.

## Core flows

1. Import a dataset (from the RAG templates' training data export, or your own JSONL); validate, de-duplicate, redact, split, write a manifest.
2. Train on a GPU from a config file: an LLM adapter, an embedding model, or a reranker.
3. Evaluate against the base model on the test split and the regression prompts.
4. Export: merge, convert to GGUF, quantise, register in Ollama; publish the model card.
5. Serve through `python-local-llm-api` or a RAG template with `LLM_PROVIDER=ollama`.

## Roles

| Role | Description |
| --- | --- |
| ML engineer | owns configs, runs training, accepts baselines |
| reviewer | reads eval reports and model cards before a model is served |

## Key constraints

- Claude cannot be fine-tuned through the normal API — this project tunes open models only.
- Base-model licences differ (some forbid commercial use): record the licence before first use.
- Training data may contain personal data: consent and redaction rules in `context/data.md` are binding.
- GPU runs cost money: an agent never starts one without the developer's go-ahead.

## In scope (this milestone)

- Feature areas become `context/features/` specs; the first is FEAT-01 (setup).

## Out of scope

- Training an LLM from zero (see `pretrain`). Serving infrastructure (see `python-local-llm-api`).
