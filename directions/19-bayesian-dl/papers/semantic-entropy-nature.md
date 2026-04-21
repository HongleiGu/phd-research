# Detecting Hallucinations in LLMs Using Semantic Entropy

- **Authors**: Lorenz Kuhn, Yarin Gal, Sebastian Farquhar (Oxford OATML)
- **Year / Venue**: Nature 2024

**Why it's a must-read**: **Bayesian DL's biggest 2024 application win**. Uncertainty quantification goes mainstream via a Nature publication — demonstrates how Bayesian methods directly solve a critical LLM problem (hallucination). Strong motivating example for §19 × §8.

_Borderline 2024 but included for cross-reference — the 2025 follow-ups build directly on this._

## Core Idea

- LLMs hallucinate; detecting _when they're confabulating_ is a critical practical problem.
- **Semantic entropy**: sample multiple completions, cluster by semantic equivalence (via NLI), compute entropy over clusters.
- Semantic entropy predicts hallucination much better than token-level likelihood or naive disagreement measures.
- Training-free — just needs a sampler + NLI model.

## Why It Matters for §19

- **Nature-venue validation** — mainstream science recognizes the Bayesian / uncertainty approach.
- **Applied Bayesian DL at its most useful** — solves a concrete real-world problem.
- Defines the **methodology template** for uncertainty-for-safety work.

## Open questions / PhD angles

- **Step-wise semantic entropy** for long-reasoning models (R1-style).
- **Efficient sampling** — reduce the cost of generating and clustering multiple samples.
- **Calibrated abstention** — use semantic entropy to refuse generation, not just flag it.
- **Multimodal semantic entropy** — extending to VLM hallucinations.

## Follow-ups to track

- **Aichberger et al. "Uncertainty-Aware Step-wise Verification with Generative Reward Models"** (2025) — OATML's 2025 extension.
- Applied versions in domain-specific contexts (medical, legal).

## UK home

- **Oxford OATML (Yarin Gal)** — AISI advisor; directly supervising this line.
- **Imperial Yingzhen Li** — related Bayesian-diffusion direction.

## Bridges

- §8 alignment — hallucination as safety failure.
- §1 reasoning — uncertainty during multi-step reasoning.
- §14 evaluation — abstention as an evaluation dimension.
