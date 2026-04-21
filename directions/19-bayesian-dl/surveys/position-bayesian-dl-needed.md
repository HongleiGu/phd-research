# Position: Bayesian Deep Learning Is Needed in the Age of Large-Scale AI

- **Authors**: Theodore Papamarkou, Maria Skoularidou, Konstantina Palla, et al.
- **Year / Venue**: ICML 2024 (Position paper track)
- **arXiv**: 2402.00809

**Why it matters here**: The rallying paper — explicit argument for why Bayesian/BNN methods matter _in the foundation-model era_, not as a legacy area. Good framing paper for any Bayesian-DL PhD aimed at alignment (§8) or science (§9).

## Current State / Motivation

- **Narrow focus problem** — DL research emphasizes predictive accuracy on large image/text benchmarks, neglecting uncertainty, active learning, continual learning, scientific data.
- **Foundation models are largely deterministic** — combining them with Bayesian principles is an underexploited lever for uncertainty-aware capabilities.
- **Underexplored high-value domains** — BDL is most needed where standard benchmarks under-measure what matters: safety, scientific discovery, sample-efficient active learning.

## Arguments the Paper Makes

1. **Uncertainty quantification** — BDL produces calibrated confidence estimates; essential for high-stakes domains (healthcare, autonomous systems, LLM hallucination detection).
2. **Active learning** — Bayesian posteriors enable principled data acquisition, reducing annotation cost.
3. **Continual learning** — principled prior updates allow sequential learning without catastrophic forgetting; unlike standard fine-tuning.
4. **Scientific discovery** — structured inference over complex scientific systems where interpretability matters.
5. **Robustness & generalization** — posterior averaging is implicit regularization; improves OOD performance over point estimates.
6. **Scalability tension** — real reason BDL is unfashionable: compute cost. Paper acknowledges and argues it's worth solving.

## Open Challenges

- **Computational scaling** — approximating posteriors in billion-parameter models needs new algorithms balancing fidelity vs. tractability.
- **Approximate inference quality** — variational, sampling (MCMC/SMC), ensembles each trade accuracy for speed; principled comparisons are sparse.
- **LLM safety integration** — uncertainty for hallucinations and adversarial robustness is underdeveloped (pairs with §8).
- **Scientific data fit** — irregular, multimodal scientific data (time-series, graphs) without losing interpretability (§9 bridge).
- **Theoretical understanding** — convergence and generalization bounds for large-scale BDL are incomplete.
- **Practical deployment** — bridging academic BDL → production systems (speed + calibrated uncertainty).
- **Prior specification at scale** — automating or learning priors without collapsing to point-estimate degeneracies.

## PhD thesis framings this enables

- **BDL for LLM hallucination detection** — semantic entropy (Kuhn et al. Nature 2024) is the prototype; extend.
- **Active learning for drug discovery / protein design** (bridges §32).
- **Continual learning with Bayesian priors** (bridges §13 knowledge editing).
- **Probabilistic diffusion with uncertainty** (bridges §20; Yingzhen Li's ICLR 2025 Oral is prototype).
- **Bayesian model merging** — posterior averaging as principled weight interpolation (bridges §24).
