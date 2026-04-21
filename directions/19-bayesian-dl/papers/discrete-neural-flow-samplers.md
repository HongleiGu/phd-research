# Discrete Neural Flow Samplers with Locally Equivariant Transformer

- **Authors**: Zijing Ou, Ruixiang Zhang, Yingzhen Li (Imperial)
- **Year / Venue**: NeurIPS 2025

**Why it's a must-read**: **Yingzhen Li's NeurIPS 2025 contribution**. Neural samplers for discrete distributions — a key piece for discrete-data generative modelling (tabular, code, molecules) and constrained LLM inference. Extends the Bayesian/generative line.

## Core Idea

- **Sampling from complex discrete distributions** (e.g., discrete diffusion, categorical generative models) is hard.
- Neural flow samplers parameterize a learned sampler via a transformer with **locally equivariant structure**.
- More efficient than classical MCMC for high-dimensional discrete distributions.
- Applicable to tabular data, discrete diffusion LMs, combinatorial generative tasks.

## Why It Matters for §19

- Extends the **discrete Bayesian/probabilistic toolkit** — most Bayesian DL focuses on continuous data.
- **Locally equivariant transformer** — principled structural prior (bridges §21 geometric DL).
- **Imperial Yingzhen Li** — active publishing and taking PhDs.

## Open questions / PhD angles

- **Applications** — discrete generative for code, molecules, SQL, agent action sequences.
- **Theoretical convergence** — mixing times for neural samplers vs. MCMC.
- **Combination with discrete diffusion LMs** (Dream-VL/VLA) — sampling for LM-based generation.
- **Constrained / guided sampling** — enforce constraints during generation.

## Bridges

- §20 generative model theory — discrete diffusion + flow matching.
- §21 geometric DL — locally equivariant transformer.
- §32 AI biology — molecule generation as discrete sampling.

## Related line

- **TabRep** — discrete diffusion for tabular data.
- **Constrained SMC for LLM** — Yingzhen Li's SMC-for-LLM line.
- Pairs with HKU Kong's discrete diffusion LM work.
