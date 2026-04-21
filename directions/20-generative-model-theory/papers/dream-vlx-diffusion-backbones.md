# Dream-VL & Dream-VLA: Diffusion Language Model Backbones for VL / VLA

- **Authors**: Jiacheng Ye, Shansan Gong, Jiahui Gao, Lingpeng Kong et al. (HKU + Huawei)
- **Year / Venue**: arXiv Dec 2025 (code Jan 2026)
- **arXiv**: 2512.22615

**Why it's a must-read**: Proves diffusion LMs are **competitive VL/VLA backbones** — not a niche experiment. 97.2% on LIBERO, 27× speedup in low-level action prediction. The strongest 2025 evidence that diffusion LMs can replace autoregressive LMs in multimodal + action settings.

## Core Contribution

- **Dream-VL**: diffusion-LM-based VLM, matches AR-based VLMs at equivalent scale.
- **Dream-VLA**: Dream-VL + continuous pre-training on robotic trajectories → VLA.
- **Parallel denoising** gives speedup over AR decoding for action prediction.
- **Open release** — full models + code released Jan 2026.

## Why It Matters for §20

- **Strongest evidence** to date that diffusion LMs are a viable third LM paradigm (post-AR, post-MoE).
- Bridges §20 theory with §4 VLA application.
- **HKU Kong supervisor entry** — most productive diffusion-LM supervisor in UK/HK.

## Open questions / PhD angles

- **When does diffusion LM decisively beat AR?** — task-dependent; systematic study needed.
- **Scaling laws for diffusion LMs** — does AR scaling story transfer?
- **Reasoning with diffusion LMs** — non-causal revision should help; empirical confirmation mixed.
- **Safety / alignment for diffusion LMs** — essentially virgin territory.

## Bridges

- §4 VLA — Dream-VLA bridges into VLA directly.
- §1 reasoning — Diffusion of Thoughts earlier work.
- §3 multimodal — Dream-VL as VLM baseline.

## Related HKU line

- **DiffuCoder** (2025) — diffusion LM for code.
- **Diffusion of Thoughts** (NeurIPS 2024) — reasoning via diffusion.
- **Beyond Autoregression: Discrete Diffusion** (ICLR 2025).
