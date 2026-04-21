# A Comprehensive Survey on World Models for Embodied AI

- **Authors**: ?
- **Year / Venue**: arXiv 2025, updated Nov 2025
- **arXiv**: 2510.16732

**Why it matters here**: Cleanest structural frame of the field. Three-axis taxonomy clarifies what people actually mean by "world model" — Dreamer-lineage, Sora-lineage, Cosmos-lineage are different things doing different jobs. Read first if you want a roadmap.

## Current State

- "World model" has broadened to mean **any learned system that predicts environment dynamics** — predictive latent models (Dreamer), foundation video generators (Sora, Veo, Cosmos, Genie 3), action-conditioned simulators, physics+ML hybrids.
- **Practical orientation is emerging**: the field is shifting from "can we generate photorealistic frames?" to "is this prediction useful for planning / policy training?"
- **Scope spans pixel-level to state-level** — video generators at the pixel end, latent Dreamer-style models at the state end.
- **NVIDIA Cosmos-Predict2.5** consolidates Text2World, Image2World, Video2World in a single flow-based model trained on 200M curated video clips + RL post-training.

## Three-Axis Taxonomy

### 1. Functionality
- **Decision-Coupled**: world model tightly integrated with policy / control (Dreamer, DreamerV3, MuZero-style). Optimized for what helps the agent act.
- **General-Purpose**: standalone predictive model decoupled from specific task (Sora, Veo, Cosmos). Optimized for prediction quality.

### 2. Temporal Modeling
- **Sequential Simulation & Inference**: step-by-step rollouts, compound error. Classical approach.
- **Global Difference Prediction**: predict the future state directly without intermediate steps. Reduces drift but loses fine-grained dynamics.

### 3. Spatial Representation
- **Global Latent Vector**: single compressed state (Dreamer).
- **Token Feature Sequence**: tokenized decomposition enabling compositional reasoning (Genie-style).
- **Spatial Latent Grid**: grid-preserving geometric structure.
- **Decomposed Rendering**: object / scene factorization (useful for manipulation).

## Open Challenges

- **Perception-vs-functionality gap** — photorealistic generation ≠ useful for planning. WorldModelBench, WorldScore, PhyGenBench are explicitly built to expose this.
- **Physical consistency & causality** — current diffusion transformers use bidirectional attention which violates temporal causality; moving toward autoregressive action-conditioned generation is the active direction.
- **Long-horizon drift** — error accumulates exponentially in sequential rollouts; the single hardest unsolved problem.
- **Perception-decision coupling** — reconstruction losses don't reward the right thing; task-aligned objectives are rare.
- **Interactive controllability** — real-time action-conditioned generation (Genie 3, Microsoft Muse) vs. batch video generation — different trade-off surfaces.
- **Dataset fragmentation** — robotics / driving / video-gen corpora don't speak to each other; no unified benchmark.
- **Evaluation crisis** — most papers still report FID / LPIPS; the survey calls for closed-loop utility metrics (can a policy trained on this world model succeed in reality?).

## PhD angle

If you want an academic path, the **decision-coupled** quadrant is where academic UK groups can compete (Davison Spatial AI, Johns model-based RL, Shanahan cognitive world models). The general-purpose video-gen quadrant is industry-dominated (DeepMind Genie, Wayve, NVIDIA) — skip unless you have an industry co-supervisor.
