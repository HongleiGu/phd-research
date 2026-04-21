# Efficient Multimodal LLMs: A Survey

- **Authors**: Jiannan Li et al.
- **Year / Venue**: Visual Intelligence (Springer), Dec 2025 (also arXiv 2405.10739)
- **arXiv**: 2405.10739
- **Repo**: [github.com/lijiannuist/Efficient-Multimodal-LLMs-Survey](https://github.com/lijiannuist/Efficient-Multimodal-LLMs-Survey)

**Why it matters here**: Visual-token compression is a dedicated subfield — MLLMs blow up sequence length by 10-100× versus text, so efficiency is existential, not optional. Strong intersection of §3 (multimodal) with §6 (efficient architectures).

## Current State

- **Visual-token compression has become a first-class research area** — a single image can expand to 1000+ tokens; pruning, merging, caching (VLA-Pruner, VLA-Cache, MoLe-VLA) are now table stakes.
- **MoE routing dominates scaling** — sparse activation (DeepSeek-VL2-style) lets the model scale capacity without proportional compute cost.
- **Structured pruning + distillation** from frontier MLLMs into smaller students (SmolVLM, MobileVLM) is the deployment recipe.
- **Quantization (INT8 / INT4 / NVFP4)** is production-ready; KV-cache quantization (KIVI) is the current frontier.

## Six-Category Taxonomy

1. **Efficient architectures** — vision encoder simplification (Fuyu-style no-encoder, token-folding), projection-layer design, narrow LLM backbones.
2. **Efficient training strategies** — curriculum learning, mixed-precision (FP8/FP4), selective layer freezing, LoRA/adapters.
3. **Efficient inference** — token pruning (dynamic, per-layer), early-exit, speculative decoding for multimodal streams.
4. **Model compression** — post-training quantization, structured pruning, KD from teacher MLLMs.
5. **Efficient scaling / modular adaptation** — LoRA, adapter tuning, task-conditional routing.
6. **Edge deployment** — mobile / IoT-targeted frameworks; Ferret-UI Lite, SmolVLM, on-device VLMs.

## Open Challenges

- **Vision-language alignment under compression** — aggressive visual-token pruning can break cross-modal grounding in ways the benchmark doesn't catch.
- **Accuracy-latency-memory Pareto fronts** are poorly characterized across MLLM families; no standard benchmark measures all three jointly.
- **Dynamic / input-adaptive computation** — simple images shouldn't get the same compute budget as complex ones; conditional computation is largely unexplored.
- **Multi-objective optimization** — training cost, inference latency, model size, and quality form a 4D surface; current methods optimize 1-2 dimensions.
- **Wall-clock gap** — theoretical FLOP reductions often don't translate to real speedups on heterogeneous hardware (mobile NPUs, edge TPUs).
- **Modality-asymmetric efficiency** — you might aggressively compress vision while keeping language intact, or vice versa; near-zero work on this.
- **Compressed-model generalization** — does a quantized MLLM transfer as well under domain shift (medical, remote-sensing, etc.) as the full-precision one?

## PhD angles (bridges §6 + §3)

- **Principled visual-token budgets** — allocate tokens based on estimated visual complexity / task difficulty.
- **Token compression with uncertainty** — drop tokens the model is least uncertain about; pairs with §19 Bayesian DL.
- **Cross-modal distillation theory** — why does it work, and where does it break?
- **Edge-MLLM benchmarks** — standardize mobile/NPU measurement to make Pareto claims meaningful.
