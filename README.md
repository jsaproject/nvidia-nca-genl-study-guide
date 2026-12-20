# NVIDIA-Certified Associate: Generative AI and LLMs (NCA-GENL) Study Guide

Focused technical notes, domain weights, and NVIDIA stack mappings for the **NVIDIA-Certified Associate: Generative AI and LLMs (`NCA-GENL`)** certification.

> Want to benchmark your readiness? Try **[20 free NCA-GENL practice questions on PassIT](https://passitstudy.com/en/demo/nvidia_nca_genl/#demo)** (no sign-up, instant explanations and domain score breakdown). Also available in [Spanish](https://passitstudy.com/certifications/nvidia_nca_genl/) and [Portuguese](https://passitstudy.com/pt-br/certifications/nvidia_nca_genl/).

## Exam Snapshot

| Field | Details |
| :--- | :--- |
| Exam | NVIDIA-Certified Associate: Generative AI and LLMs (`NCA-GENL`) |
| Questions | 50 |
| Time limit | 60 minutes |
| Passing score | 70% |
| Official exam page | [nvidia.com/en-us/learn/certification/generative-ai-llm-associate](https://www.nvidia.com/en-us/learn/certification/generative-ai-llm-associate/) |

## Domain Weights

LLM fundamentals and production deployment make up half the exam, with heavy emphasis on transformers, tokenization, PEFT/LoRA, NVIDIA NeMo, TensorRT-LLM, Triton, and NeMo Guardrails.

| Domain | Weight | Focus Areas |
| :--- | :---: | :--- |
| Generative AI and LLM Fundamentals | 25% | Transformer architecture, self-attention, tokenization, embeddings, pre-training vs alignment |
| LLM Applications and Deployment | 25% | RAG, TensorRT-LLM, Triton Inference Server, NVIDIA NIM, Confidential Computing (TEEs), cuML/RAPIDS |
| Prompt Engineering | 20% | Zero-shot/few-shot, chain-of-thought, system prompts, temperature/top-p/top-k decoding |
| LLM Customization and Optimization | 20% | PEFT (LoRA, p-tuning, adapters), quantization (FP8/INT8/INT4), pruning, distillation, RLHF |
| Responsible AI | 10% | NeMo Guardrails, hallucination mitigation, bias evaluation, data privacy and compliance |

See [CHEATSHEET.md](./CHEATSHEET.md) for NVIDIA AI stack lookup tables, optimization tradeoffs, and guardrails basics.

## High-Yield Topics for NCA-GENL

1. **NVIDIA software stack roles**: Distinguish **NeMo** (training/customization), **NeMo Guardrails** (policy/safety rails), **TensorRT-LLM** (inference kernel optimization & quantization), **Triton Inference Server** (serving/batching), **NIM** (packaged inference microservices), and **RAPIDS / cuML** (GPU-accelerated classical ML).
2. **Confidential Computing (TEEs)**: Hardware-enforced Trusted Execution Environments encrypt sensitive LLM weights and customer data in use on NVIDIA GPUs.
3. **PEFT vs full fine-tuning**: LoRA and p-tuning freeze base weights and train small parameter subsets, drastically cutting GPU memory while preserving base capabilities.
4. **Inference acceleration**: Understand KV caching, in-flight (continuous) batching, quantization (FP8/INT8/INT4), and tensor parallelism for multi-GPU serving.
5. **Responsible AI enforcement**: Use NeMo Guardrails to constrain topical boundaries, block unsafe output, and enforce business compliance rules at runtime.

## Quick Self-Check Questions

### 1. Confidential Computing on NVIDIA GPUs
What is confidential computing in the context of secure LLM deployment?

- A) Protecting data and models in use via hardware-based encryption inside a Trusted Execution Environment (TEE)
- B) Designing AI explanations so business stakeholders can inspect model weights
- C) Aligning model outputs with human preferences through RLHF
- D) Integrating heterogeneous enterprise data lakes into a vector database

<details>
<summary>Show answer and explanation</summary>

**Correct answer: A.**

Confidential computing isolates and encrypts data and models while they are being processed inside hardware-enforced Trusted Execution Environments (TEEs), protecting sensitive workloads even from privileged host software.

</details>

### 2. Role of XGBoost and cuML
Which task is a primary application of XGBoost paired with NVIDIA cuML?

- A) Cleaning and deduplicating raw unstructured text corpora
- B) Running GPU-accelerated classical machine learning workloads
- C) Pre-training billion-parameter transformer foundation models
- D) Visualizing attention head weights in notebooks

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B.**

NVIDIA RAPIDS cuML integrates with XGBoost to accelerate tabular/classical machine learning (classification, regression, clustering) on GPUs, removing CPU bottlenecks on large datasets.

</details>

### 3. Purpose of NeMo Guardrails
Which option best describes NVIDIA NeMo Guardrails?

- A) A distributed pre-training engine for multi-node GPU clusters
- B) A multimodal dataset curation pipeline
- C) A programmable guardrail layer that enforces safety policies, topical bounds, and compliance rules on LLM interactions
- D) A low-level CUDA kernel compiler for FP8 inference

<details>
<summary>Show answer and explanation</summary>

**Correct answer: C.**

NeMo Guardrails sits around LLM applications to keep conversations within defined topical, safety, and compliance boundaries, preventing jailbreaks and off-policy outputs.

</details>

## Suggested 2-Week Study Plan

- **Days 1-3**: Transformers, self-attention, positional encoding, tokenization, embeddings, and decoding controls.
- **Days 4-6**: Prompt engineering, RAG pipelines, chunking, vector search, and evaluation metrics.
- **Days 7-9**: Fine-tuning, LoRA/PEFT, p-tuning, RLHF, quantization, and pruning.
- **Days 10-12**: NVIDIA NeMo, NeMo Guardrails, TensorRT-LLM, Triton, NIM, RAPIDS/cuML, and Confidential Computing.
- **Days 13-14**: Full 50-question timed mocks (60 min) and reviewing missed topics.

## Practice More

- Explained sample questions (no sign-up): **[Read NCA-GENL practice questions](https://passitstudy.com/en/certifications/nvidia_nca_genl/practice/)** ([ES](https://passitstudy.com/certifications/nvidia_nca_genl/practice/) | [PT-BR](https://passitstudy.com/pt-br/certifications/nvidia_nca_genl/practice/))
- Free 20-question timed mock exam: **[Start free NCA-GENL practice exam](https://passitstudy.com/en/demo/nvidia_nca_genl/#demo)**
- Full NCA-GENL blueprint and study pack (498 explained questions, flashcards, cheatsheet, and guide in EN/ES/PT, €2.99 one-time for this certification): **[PassIT NCA-GENL page](https://passitstudy.com/en/certifications/nvidia_nca_genl/)**

## Related Free Study Guides

[IAPP AIGP](https://github.com/jsaproject/iapp-aigp-study-guide) · [Microsoft AI-103](https://github.com/jsaproject/azure-ai-103-study-guide) · [AWS AIF-C01](https://github.com/jsaproject/aws-aif-c01-study-guide) · [AWS AIP-C01](https://github.com/jsaproject/aws-aip-c01-study-guide) · [Anthropic Claude Architect (CCAR-F)](https://github.com/jsaproject/anthropic-claude-architect-study-guide) · [Google Cloud Generative AI Leader](https://github.com/jsaproject/gcp-generative-ai-leader-study-guide) · [Zabbix 7.0 ZCP](https://github.com/jsaproject/zabbix-7-zcp-study-guide)
