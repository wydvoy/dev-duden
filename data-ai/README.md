# Data and AI: Developer Vocabulary

The words ML engineers, data engineers and AI-agent builders actually use: what they mean, how engineers say them, and what they connect to.

**693 entries across 9 themed files.**

| File | Entries | Covers |
|---|---:|---|
| [ml-fundamentals.md](ml-fundamentals.md) | 82 | Supervised/unsupervised/self-supervised learning, loss functions, gradients and backprop, overfitting/underfitting, regularization, hyperparameters, feature engineering, dataset splits, distribution shift, metrics, transformers and embeddings |
| [model-training.md](model-training.md) | 69 | Pretraining, fine-tuning (full/LoRA/QLoRA/adapters), SFT, RLHF/DPO/RLAIF/GRPO, distillation, curriculum learning, checkpointing, mixed precision, gradient accumulation, data curation and dedup |
| [inference-serving.md](inference-serving.md) | 58 | Quantization (GPTQ/AWQ/GGUF), KV cache and PagedAttention, continuous batching, speculative decoding, TTFT/TPOT and throughput/latency tradeoffs, tensor/pipeline/data parallelism, vLLM/TGI concepts, guardrails |
| [agents-tools.md](agents-tools.md) | 63 | Tool/function calling, agent loops and ReAct, planning, MCP-style tool servers, short/long-term memory, orchestration, human-in-the-loop, prompt injection, tool sandboxing, computer use |
| [rag-retrieval.md](rag-retrieval.md) | 68 | Embeddings and vector databases, chunking strategies, retrieval and reranking, hybrid search (BM25 + vectors), grounding and faithfulness, hallucination, context windows, semantic caching, GraphRAG |
| [evals-safety.md](evals-safety.md) | 76 | Benchmarks and evals, golden sets, LLM judges and judge bias, red-teaming, jailbreaks, alignment and refusal behavior, reward hacking, model cards, safety classifiers, drift monitoring |
| [generative-media.md](generative-media.md) | 75 | Diffusion models and latent space, sampling steps and schedulers, CFG/guidance, ControlNet, image LoRAs, inpainting/outpainting, TTS and voice cloning, video generation terms |
| [data-engineering.md](data-engineering.md) | 106 | ETL/ELT, data lakes/warehouses/lakehouse, Parquet/Delta/Iceberg formats, partitioning and clustering, data lineage, orchestration (Airflow/Dagster/dbt), data quality, labeling and annotation |
| [privacy-compliance.md](privacy-compliance.md) | 96 | PII handling and data minimization, differential privacy, federated learning, anonymization/pseudonymization, data/model governance, retention, GDPR/HIPAA/PCI concepts, data subject rights |

## How to read an entry

```
### term (alias, abbreviation)
**Meaning:** 1-2 precise sentences.
**Usage:** one short realistic sentence in quotes showing how an engineer says it.
**Related:** 2-4 related terms.
```

Entries are filed by the work they belong to, not by vendor. Cross-references in **Related:** point at terms defined elsewhere in this category.
