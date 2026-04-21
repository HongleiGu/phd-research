# Yingzhen Li — Approximate Inference Tutorials + Recent Research Line

- **NeurIPS 2020 Tutorial**: "Advances in Approximate Bayesian Inference".
- **UAI 2025 Tutorial**: check yingzhenli.net for latest topic.
- **Homepage**: [yingzhenli.net](http://yingzhenli.net/home/en/)
- **2025 anchor paper**: "Improving Probabilistic Diffusion Models with Optimal Diagonal Covariance Matching" (ICLR 2025 **Oral**, 1.5% acceptance, w/ Ou, Zhang, Barber).
- **2025 additional**: "Discrete Neural Flow Samplers with Locally Equivariant Transformer" (NeurIPS 2025); "Bayesian Computation in Deep Learning" (Handbook of MCMC 2nd ed., 2025 refereed chapter).

**Why it matters here**: Yingzhen Li (IC) is the clearest UK supervisor actively publishing at the intersection of Bayesian DL + diffusion/generative modelling. Her tutorials are the best self-study on-ramp into her research language.

## Current State of Her Research Line

- **Bayesian methods for generative models** — not just for prediction uncertainty but as a principled framework for diffusion and flow models.
- **Discrete generative modelling** — TabRep, discrete neural flow samplers; the non-image/text side of generative modelling.
- **Sequential Monte Carlo (SMC)** for constrained LLM test-time sampling — integrates Bayesian computation with inference-time control.
- **Amortized inference** — posterior inference as a learned function (foundational framing for modern BDL).

## Key Concepts from the Tutorials

1. **Approximate Bayesian inference** — VI, MCMC, SMC, amortized methods, and their tradeoffs.
2. **Implicit vs. explicit posteriors** — deep generative models as implicit posteriors; normalizing flows as explicit.
3. **Energy-based framing** — unifies flows, diffusion, and EBM-style models.
4. **Divergences beyond KL** — α-divergences, Stein, Wasserstein.
5. **Scaling Bayesian computation** — what breaks at scale, and current attempts (subsampling, variance reduction, mini-batch MCMC).

## Why This Matters for PhD

Yingzhen Li is on the shortlist of UK BDL supervisors who:
- Actively publishes at top venues (ICLR, NeurIPS) 2025-2026.
- Has a clear 2025 paper pipeline (diffusion + discrete generative).
- Serves in field leadership roles (AISTATS 2025 Program Chair).
- Co-supervises via StatML CDT (Imperial + Oxford).

## PhD thesis framings with her

- **Principled diffusion sampling** — covariance-aware + constrained sampling (building on ICLR 2025 Oral).
- **Discrete diffusion for structured data** — tabular, graphs, code.
- **Amortized inference for LLM control** — inference-time constrained generation via SMC.
- **Uncertainty-aware generation** — generative models that know when they shouldn't generate.
