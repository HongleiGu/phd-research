# Dream-VL & Dream-VLA: Open Vision-Language and Vision-Language-Action Models with Diffusion Language Model Backbone

- **Authors**: Jiacheng Ye, Shansan Gong, Jiahui Gao, Junming Fan, Shuang Wu, Wei Bi, Haoli Bai, Lifeng Shang, Lingpeng Kong (HKU + Huawei)
- **Year / Venue**: arXiv Dec 2025 (code released Jan 2026)
- **arXiv**: 2512.22615
- **Blog**: [HKU NLP / dream-vlx](https://hkunlp.github.io/blog/2025/dream-vlx/)

**Why it's a must-read**: **First open diffusion-LM-backbone VLM + VLA combination**. Demonstrates that diffusion language models are viable as multimodal backbones — **97.2% average on LIBERO**, 27× speedup in low-level action prediction. Genuine paradigm proposal, not incremental.

## Core Contribution

- **Dream-VL**: open diffusion-based VLM competitive with top AR-based VLMs.
- **Dream-VLA**: VLA built on Dream-VL via continuous pre-training on robotic datasets.
- **Non-autoregressive decoding** — parallel denoising gives speedup + allows non-causal revision.
- **Open release** — models, blog, code (Jan 2026).

## Why It Matters for §3

- **Opens diffusion-LM path for multimodal** — previously diffusion LMs were text-only.
- **HKU Kong entry point** — Lingpeng Kong is UK/HK's most productive diffusion-LM supervisor.
- Cross-cuts §3 (multimodal) × §4 (VLA) × §20 (generative theory).
- Industry-competitive while being academic and open.

## Open questions / PhD angles

- **Why does diffusion beat AR on VLA specifically?** — the reasoning-over-trajectory angle is not fully understood.
- **Scaling** — Dream-7B scale; can diffusion LMs reach GPT-4-class frontier?
- **Reasoning quality** — does non-causal revision help on multi-step tasks?
- **Safety / alignment of diffusion LMs** — entirely open territory.
- **Multimodal reasoning** — extending diffusion LMs to VLM reasoning (§3 cognitive deficit).

## HKU entry point

- **Lingpeng Kong** (HKU NLP Lab) — actively publishing and recruiting.
- HKU NLP Group has strong diffusion-LM lineage: Dream-7B, DiffuCoder, Dream-VL, Dream-VLA, Diffusion of Thoughts.
- Cross-university: collaboration with Huawei Noah's Ark Lab on this line.

## Related HKU line

- **DiffuCoder** (HKU, 2025) — 7B diffusion LM for code.
- **Diffusion of Thoughts** (NeurIPS 2024) — diffusion for reasoning.
- **Beyond Autoregression: Discrete Diffusion** (ICLR 2025).
- **Dream-7B** — diffusion LM base model.
