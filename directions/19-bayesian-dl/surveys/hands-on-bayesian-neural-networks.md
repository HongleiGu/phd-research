# Hands-on Bayesian Neural Networks — A Tutorial for Deep Learning Users

- **Authors**: Laurent Valentin Jospin, Hamid Laga, Farid Boussaid, Wray Buntine, Mohammed Bennamoun
- **Year / Venue**: IEEE Computational Intelligence Magazine 2022
- **arXiv**: 2007.06823

**Why it matters here**: Best pragmatic tutorial-style entry into BNNs for DL practitioners. Where Papamarkou et al. makes the _case_, this makes the _how_. Covers VI, MC Dropout, deep ensembles, normalizing flows for posteriors — all the working techniques that bridge theory to practice.

## Current State (as of the paper's 2022 publication, still broadly valid)

- **Multiple working approximations** coexist: variational inference, MC Dropout, deep ensembles, Hamiltonian MC, normalizing flow posteriors. No single "right" method.
- **Practical deployment** is possible at small-to-medium scale; frontier-model BNNs remain hard.
- **Uncertainty decomposition** — aleatoric (data) vs. epistemic (model) — is now standard framing.
- **MC Dropout** made BNNs "cheap": just turn on dropout at test time and sample. Still widely used, still criticized (Gal's original).

## Key Techniques Covered

1. **Variational Inference (VI)** — parameterize posterior by a simpler distribution; minimize KL.
2. **MC Dropout** (Gal 2016) — dropout as approximate posterior sampling. Practically zero overhead.
3. **Deep ensembles** — train K models with different seeds; average predictions. Often beats VI empirically despite lacking Bayesian interpretation.
4. **Stochastic gradient MCMC** (SGLD, SGHMC) — noisy gradient descent → posterior samples.
5. **Normalizing-flow posteriors** — flexible parametric posteriors, expensive but accurate.
6. **Laplace approximation** — Hessian around MAP estimate; cheap, underfits in practice.

## Open Challenges

- **Scale** — everything gets harder at billion-parameter scale; most techniques studied on small models.
- **Calibration under distribution shift** — BNNs often better than deterministic but still miscalibrated under OOD.
- **Diagnostic tools** — hard to check whether your approximate posterior is actually good.
- **Prior selection** — most work uses isotropic Gaussian; learned / structured priors underexplored.
- **Benchmarking** — no standard "BDL benchmark" for comparing methods; papers rely on ad-hoc setups.
- **Integration with modern architectures** — transformers, diffusion, MoE each need BDL adaptation.
- **Communicating uncertainty to users** — how do you present posterior information meaningfully to non-experts?

## Use as

Treat this as the implementation handbook. Pair with Papamarkou et al. (the motivation) and Yingzhen Li's NeurIPS 2020 / UAI 2025 tutorials (the principled modern side).
