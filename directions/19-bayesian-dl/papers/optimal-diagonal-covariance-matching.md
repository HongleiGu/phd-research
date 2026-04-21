# Improving Probabilistic Diffusion Models with Optimal Diagonal Covariance Matching

- **Authors**: Zijing Ou, Mingtian Zhang, Andi Zhang, Tim Z. Xiao, Yingzhen Li, David Barber (Imperial + UCL)
- **Year / Venue**: ICLR 2025 — **Oral** (top 1.5% of accepted papers)

**Why it's a must-read**: **Yingzhen Li's 2025 flagship**. Principled Bayesian approach to improving diffusion models via optimal covariance matching. Direct route into Imperial's Bayesian-diffusion PhD pipeline.

## Core Idea

- Diffusion models typically use **isotropic Gaussian** reverse transitions — a convenient but suboptimal choice.
- Paper derives the **optimal diagonal covariance** under an exact-matching objective.
- Plug-in improvement: better sample quality with no architectural changes.
- Connects diffusion models to classical Bayesian / amortized-inference theory.

## Why It Matters for §19

- **Yingzhen Li's signature move**: principled Bayesian upgrades to existing SOTA generative models.
- ICLR 2025 **Oral** — top-tier signal.
- Pairs with §20 (generative theory) — bridges the principled-statistics and modern-diffusion views.
- **Imperial entry point** — Yingzhen Li actively recruits via StatML CDT.

## Open questions / PhD angles

- **Beyond diagonal**: full covariance matching.
- **Scaling** — applicable at frontier diffusion-model scale?
- **Extension to flow matching** — equivalent optimal-covariance-matching objective.
- **Uncertainty-aware sampling** — use the learned covariance for abstention / OOD detection.

## Related Li 2025 line

- **Discrete Neural Flow Samplers with Locally Equivariant Transformer** (NeurIPS 2025).
- **Bayesian Computation in Deep Learning** (Handbook of MCMC 2nd ed., 2025 chapter).
- **TabRep** (discrete diffusion for tabular data, 2025).
- **Yingzhen Li** is **AISTATS 2025 Program Chair** — field-leadership signal.

## Bridges

- §20 generative model theory.
- §8 alignment (uncertainty for safety).
- §32 AI biology (principled Bayesian generative models for molecules).
