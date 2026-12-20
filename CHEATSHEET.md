# NVIDIA NCA-GENL Technical Cheatsheet

High-frequency concepts and NVIDIA AI stack mappings for **NVIDIA-Certified Associate: Generative AI and LLMs (`NCA-GENL`)**.

## 1. NVIDIA AI Stack Quick Map

| Component | Primary Role |
| :--- | :--- |
| **NVIDIA NeMo** | End-to-end framework to curate data, pre-train, and customize LLMs (SFT, LoRA, p-tuning, RLHF) |
| **NeMo Guardrails** | Runtime safety, topical, and compliance rails around LLM inputs/outputs |
| **TensorRT-LLM** | High-performance LLM inference engine (kernel fusion, KV cache, in-flight batching, FP8/INT4 quantization) |
| **Triton Inference Server** | Production model serving across frameworks with dynamic batching and multi-GPU scheduling |
| **NVIDIA NIM** | Pre-built, container-packaged inference microservices with standard OpenAI-compatible APIs |
| **RAPIDS (cuDF / cuML)** | GPU-accelerated dataframes and classical ML (XGBoost, k-means, random forest) |
| **Confidential Computing** | Hardware TEE isolation encrypting models and prompts in use on GPUs |

## 2. Customization Techniques

- **Prompting / Few-shot**: No weight changes; fastest iteration.
- **RAG**: Injects external, current knowledge via embeddings + vector search; reduces hallucinations.
- **LoRA (Low-Rank Adaptation)**: Freezes base weights and trains low-rank adapter matrices; small storage footprint and lower VRAM.
- **P-tuning / Prompt tuning**: Learns continuous virtual prompt embeddings while freezing base model weights.
- **Full fine-tuning**: Updates all parameters; highest compute and VRAM cost, risk of catastrophic forgetting.
- **RLHF / DPO**: Aligns model responses with human preferences for helpfulness and safety.

## 3. Inference Optimization Terms

- **Quantization (FP16 -> FP8 / INT8 / INT4)**: Shrinks memory footprint and boosts throughput with minimal accuracy loss when calibrated properly.
- **KV Cache**: Caches key/value tensors from prior tokens so autoregressive decoding avoids recomputing attention over the entire prompt every step.
- **In-flight (continuous) batching**: Dynamically inserts new requests and evicts finished sequences mid-batch to maximize GPU utilization.
- **Tensor vs Pipeline Parallelism**: Tensor parallelism splits individual layers across GPUs (low latency, needs fast NVLink); pipeline parallelism splits whole layers sequentially across GPUs.
