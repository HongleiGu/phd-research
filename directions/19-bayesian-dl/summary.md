# §19 Probabilistic / Bayesian Deep Learning — Summary

## What is this direction

Principled treatment of uncertainty in deep models — treating weights / activations / outputs as distributions rather than point estimates, via Bayesian posteriors, approximate inference (VI, MCMC, SMC, ensembles), and generative-model priors.

## Hot subdirections (2025–2026)

- **Uncertainty quantification for LLMs** — semantic entropy for hallucination detection (Kuhn et al. Nature 2024), Bayesian active learning for RLHF, calibrated abstention.
- **Probabilistic diffusion** — principled posterior-aware diffusion sampling (Li ICLR 2025 Oral), discrete diffusion flow samplers (NeurIPS 2025), SMC-guided constrained generation.
- **Scalable approximate inference for foundation models** — subsampling MCMC, low-rank variational posteriors, Laplace approximations applied to LLM fine-tuning.
- **BDL for science** — drug discovery (Hernández-Lobato), protein design with uncertainty (Gal), active experimental design (Rainforth).
- **Bayesian model merging** — posterior averaging as principled weight interpolation; underexplored (bridges §24).
- **Amortized inference as LLM control** — inference-time guidance via learned posterior approximations.
- **Priors learned at scale** — beyond isotropic Gaussian; structured / hierarchical / learned priors for foundation models.
- _Less obvious but increasingly relevant:_ causal BDL (§22 bridge), Bayesian mech-interp of SAEs (§8 bridge), Bayesian reasoning uncertainty in CoT (§1 bridge).

## PhD in this area

- **Strong UK cluster**: Cambridge MLG (Turner, Hernández-Lobato, Huszár, Weller, Hong Ge) is the largest; Yingzhen Li at IC is the most actively publishing; OATML (Gal) at Oxford applies Bayesian DL to safety; Rainforth (Oxford) and Malkin (Edinburgh) provide complementary angles.
- **CDT routes**: StatML CDT (IC + Oxford) is the obvious path — co-supervision between Yingzhen Li / Mark van der Wilk / Seth Flaxman. Cambridge MLG Advanced ML PhD (early December deadline) is the other main route.
- **Thesis shape**: BDL is methodologically conservative but application-rich. A typical thesis: one principled method contribution + 2–3 application papers bridging to another direction (safety, science, diffusion).
- **Recruitment**: most supervisors actively take PhDs; Yingzhen Li explicitly lists PhD openings each cycle.
- **Publication venues**: NeurIPS, ICML, ICLR, UAI, AISTATS — strong pipeline.

## Recommendation

**Good for PhD, good for research — underrated**. BDL is not "hot" the way agentic RL or mech interp are, but it's the principled substrate that keeps appearing when those hotter fields need a principled fix (uncertainty for reasoning, uncertainty for SAEs, uncertainty for active science). Supervisors are high-quality, publication paths are clear, UK cluster is strong.

**Where it shines as a thesis**: when paired with a hot application direction — e.g., Bayesian-diffusion-for-science, uncertainty-for-alignment, active-learning-for-biology. A pure BDL-methods thesis works at Cambridge MLG, but the higher-impact path is _Bayesian-as-a-lever_ into another direction.

**Where it struggles**: scale. Frontier LLM-sized BDL is hard, and most of the exciting applications (LLM hallucination, foundation-model safety) get done by larger industry teams. Academic PhDs should pick problems where principled Bayesian treatment gives _decisive_ value — not where you're competing on scale with DeepMind.

**Verdict**: if your natural affinity is principled / probabilistic / mathematically careful, this is one of the _best_ UK PhD fits — Cambridge MLG and Yingzhen Li's group are world-class, and the field is high-signal even when not high-hype.
