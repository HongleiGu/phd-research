# Diffusion Models: A Comprehensive Survey of Methods and Applications

- **Authors**: Ling Yang, Zhilong Zhang, Yang Song, Shenda Hong, Runsheng Xu, Yue Zhao, Wentao Zhang, Bin Cui, Ming-Hsuan Yang
- **Year / Venue**: ACM Computing Surveys 2023
- **arXiv**: 2209.00796

**Why it matters here**: Canonical diffusion-model survey — 396 papers organized by method + application. Still the standard reference for "what are diffusion models and what three families does the field decompose into?"

## Current State

- **Diffusion as the dominant generative paradigm** (as of 2022-2023) for images, video, molecules — beating GANs and (initially) VAEs on quality and tractable training.
- **Three interconnected research directions** identified: (1) efficient sampling, (2) improved likelihood estimation, (3) handling structured data.
- **Cross-domain reach** — CV, NLG, temporal data, scientific domains — the framework generalizes unusually well.
- **Hybrid approaches** — diffusion + GAN, diffusion + autoregressive, diffusion + flow; combining complementary strengths.

## Taxonomy / Framings

1. **Score-based formulation** — DMs as learning score function ∇log p(x); unifies DDPM, SMLD, SDE views.
2. **Sampling speed** — DDIM, DPM-Solver, consistency models, distillation — reducing 1000-step sampling to few-step.
3. **Likelihood estimation** — probability flow ODEs, exact likelihood via continuous normalizing flows.
4. **Conditional generation** — classifier-free guidance, ControlNet-lineage, text-conditional.
5. **Structured data** — graph diffusion (for molecules), discrete diffusion (for text/code), equivariant diffusion (for 3D).
6. **Hybrid architectures** — diffusion + transformer (DiT), diffusion + autoregressive (VQ-Diffusion).

## Open Challenges (2023 vintage — many now addressed, some not)

- **Inference speed for real-time applications** — DDIM + distillation + consistency models have made progress but aren't "solved" for interactive settings.
- **Theoretical likelihood understanding** — partial; probability flow ODEs give exact likelihoods but aren't the primary training objective.
- **Integration with complementary generative models** — design principles remain ad-hoc.
- **High-dimensional scientific problems** (proteins, molecules, lattices) need more work; MACE-style equivariant DMs are part of this answer.
- **Diffusion language models** (mostly post-survey) — still emerging as the "third LM paradigm."
- **Controllability + safety** — steering generation to avoid harmful content.
- **Evaluation** — FID / IS are image-specific; no universal DM quality metric.

## Updates since 2023 (for context)

- **Flow matching** (Lipman et al. ICLR 2023) replaced diffusion for many applications; faster, cleaner theory.
- **Consistency models** + **rectified flow** closed most of the sampling-speed gap.
- **Discrete diffusion LMs** (DiffuCoder, Dream-VL, Dream-VLA) emerged as a credible third paradigm after AR and MoE.
- **Diffusion VLAs** (Ping Luo's Discrete Diffusion VLA, HKU's Dream-VLA) brought diffusion into robotics.

## Use as

Baseline reference survey. For latest, pair with Flow Matching (Lipman 2023) + 2025 diffusion-LM + diffusion-VLA papers.
