# Diffusion Language Models — 2025 Landscape

- **Multiple 2025 surveys** on diffusion LMs; the field is moving fast and consolidating.
- **Key open models**: LLaDA (large diffusion LM), Dream-7B (HKU NLP), DiffuCoder (HKU, 7B diffusion code LM), Dream-VL / Dream-VLA (HKU, Dec 2025).
- **Track primarily**: HKU Lingpeng Kong's group, Google Gemini Diffusion (closed), Inception Mercury 2, ByteDance Seedream.

**Why it matters here**: **Diffusion LMs are the third credible LLM paradigm** after autoregressive and MoE. Genuine algorithmic novelty — non-sequential generation, parallel decoding, potentially better at planning / reasoning.

## Current State

- **LLaDA / Dream / DiffuCoder / Mercury 2** demonstrate diffusion LMs at 7B–100B scale with competitive quality.
- **Decoding speed advantage** — parallel step-wise denoising can be faster than sequential AR decoding (Dream-VLA reports 27× speedup on low-level action prediction).
- **Reasoning hypothesis** — diffusion LMs may reason better because denoising across the whole sequence allows non-causal revision (see "Diffusion of Thoughts", NeurIPS 2024).
- **Not yet catching AR at frontier quality**, but closing the gap quickly; Dream-VL hits frontier-level on vision-language tasks.

## Families

1. **Continuous diffusion on embeddings** — CDCD, SSD-LM; noise in embedding space, decode to tokens.
2. **Discrete (masked) diffusion** — LLaDA, SEDD; mask tokens uniformly then denoise; closest AR analog.
3. **Categorical / absorbing diffusion** — BERT-like with diffusion-style training; Mercury, DiffuCoder.
4. **Diffusion LMs for structured prediction** — code, SQL, math (Dream-VLA extends to action sequences).
5. **Hybrid AR + diffusion** — emerging: use AR for local structure + diffusion for global revision.

## Open Challenges

- **Quality gap with frontier AR** — still closing; unclear if diffusion LMs can match GPT-4/Claude-4 level on open-ended text.
- **Training stability** — diffusion LM training has its own instabilities; recipes less mature than AR.
- **Infilling / controlled generation** — diffusion LMs are naturally good at this but benchmarks are sparse.
- **Reasoning claims** — "Diffusion of Thoughts" argued better reasoning; replication and robust benchmarks are open.
- **Efficient inference at scale** — parallel denoising helps per-step but total compute not always better.
- **Integration with tool use / agents** — agentic diffusion LMs are nascent (Dream-VLA is the early example).
- **Theory** — why does it work? Flow-matching connections, sampling theory, scaling laws — all underdeveloped.

## UK / HK angle

- **HKU Lingpeng Kong** is the single most active UK/HK figure. Dream-7B, Dream-VL, Dream-VLA, DiffuCoder, Diffusion of Thoughts.
- **Imperial Yingzhen Li** works on principled probabilistic diffusion (ICLR 2025 Oral, NeurIPS 2025 discrete flow samplers).
- **Edinburgh Ponti** works on diffusion for efficient LMs.
- **DeepMind London** publishes on Gemini Diffusion but closed.

## PhD angles

- **Reasoning with diffusion LMs** — principled study of when/why it helps.
- **Diffusion VLAs** — extending HKU's Dream-VLA lineage (pairs with §4).
- **Discrete diffusion theory** — path design, sampling efficiency for categorical data.
- **Diffusion for agent action sequences** — planning as diffusion (pairs with §2).
- **Scaling laws for diffusion LMs** — does the AR scaling story translate?
