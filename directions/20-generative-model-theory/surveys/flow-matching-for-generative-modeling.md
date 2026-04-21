# Flow Matching for Generative Modeling

- **Authors**: Yaron Lipman, Ricky T. Q. Chen, Heli Ben-Hamu, Maximilian Nickel, Matt Le (Meta FAIR)
- **Year / Venue**: ICLR 2023
- **arXiv**: 2210.02747

**Why it matters here**: The **foundational flow-matching paper**. Since 2023 this has become the dominant paradigm for continuous-time generative modelling — π0 VLA, Stable Diffusion 3, many newer systems use flow matching rather than diffusion. Cleaner theory, more flexible, faster to sample.

## Core Idea

- Train a vector field $v_\theta(t, x)$ directly to match a target continuous-time conditional probability path — no need to learn scores or define noise schedules.
- Learning objective: **conditional flow matching** — match per-sample vector fields rather than marginal scores.
- Generalizes diffusion (Gaussian paths are one instance) to arbitrary source/target distributions and arbitrary probability paths.

## Current State / Impact

- **Replaces diffusion** in many applications where the design flexibility matters (π0 flow-matching VLA head; Stable Diffusion 3's use of rectified flow, a flow-matching variant).
- **Fewer sampling steps** — 4-8 steps often suffice vs. 20-50 for diffusion; at the limit (rectified flow + distillation), one-step sampling.
- **Unifies with score matching** — score-based models are flow matching with Gaussian paths; this makes the field more coherent.
- **Still an active research direction**: better path choices, non-Gaussian sources, equivariant variants.

## Framings

1. **Conditional vs. marginal flow matching** — train on per-sample conditional paths; averaged objective is tractable.
2. **Optimal transport path** — straight-line paths between source and target; empirically best sampling efficiency.
3. **Rectified flow** — iterative straightening of paths; cleanest one-step generation method.
4. **Equivariant flow matching** — for molecules, proteins, point clouds (pairs with §21 geometric DL).
5. **Latent flow matching** — flow in a learned latent space (SD3-style).

## Open Challenges / Where 2024-2026 Work Goes

- **Discrete flow matching** — for code, text, graphs (CTMC-based formulations); fast-moving.
- **Constrained / guided flow matching** — integrating constraints at inference time.
- **Equivariant flow matching for science** — protein/molecule generation with symmetry.
- **Theory of optimal paths** — what's the _right_ path for a given source-target pair?
- **Efficient training** — large-scale FM training is bandwidth-limited; tricks for parallelism.
- **Flow matching as a substrate for VLA** — π0 showed this works; Discrete Diffusion VLA (HKU, Aug 2025) explores alternatives.
- **Integration with RL / guidance** — FM for preference-conditional generation.

## Use as

The foundational flow-matching reference. Pair with recent flow-matching papers at ICLR/NeurIPS 2024-2026 to track the frontier.

## Imperial / UK angle

Yingzhen Li's ICLR 2025 Oral (covariance-aware diffusion) sits in this lineage. HKU Lingpeng Kong's Dream-VL/VLA uses diffusion LM backbones that are flow-matching-adjacent.
