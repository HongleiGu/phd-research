# Causal Machine Learning: A Survey and Open Problems

- **Authors**: Jean Kaddour, Aengus Lynch, Qi Liu, Matt J. Kusner, Ricardo Silva (UCL-heavy)
- **Year / Venue**: arXiv 2022
- **arXiv**: 2206.15475

**Why it matters here**: The **standard causal-ML survey** — organizes the field into five categories. UCL authorship matters: Silva is the UCL causal-ML anchor; Kusner is now at UCL as well. Read this as the definitional reference; pair with Kıcıman et al. (2024) for LLM-specific causal work.

## Current State / Scope

- **Core definition** — CausalML formalizes data generation as **Structural Causal Models (SCMs)**, enabling interventional and counterfactual reasoning. Moves beyond pattern matching to "what would happen if?"
- **Key distinction vs. standard ML** — explicit modeling of causal mechanisms. Same data can imply different interventions under different causal structures.
- **Broad applicability** — supervised learning, generative modelling, interpretability, fairness, RL all benefit from causal framing.
- **Status** — the field is active but remains niche; standard ML practice mostly ignores it outside specific domains (medicine, policy).

## Taxonomy — Five Categories

1. **Causal Supervised Learning** — predicting outcomes while accounting for confounders + causal structure in features (Heckman-style).
2. **Causal Generative Modeling** — learn joint distributions respecting causal mechanisms (counterfactual GANs, causal VAEs).
3. **Causal Explanations / Interpretability** — identify which variables caused specific outcomes (causal attribution, counterfactual SHAP).
4. **Causal Fairness** — ensure decisions don't discriminate through causal pathways (Kusner, Loftus, Russell, Silva NeurIPS 2017).
5. **Causal Reinforcement Learning** — policies with explicit causal dynamics; interventional regret, off-policy evaluation.

## Open Challenges

- **Identifiability** — inferring causal structure from purely observational data is limited to equivalence classes; needs interventions.
- **Scalability** — causal methods are expensive in high dimensions.
- **Model misspecification** — real SCMs rarely match researcher assumptions; robustness is poorly characterized.
- **Benchmarks** — limited standardized datasets (IHDP, Jobs, ACIC) for validating causal inference.
- **Integration with deep learning** — reconciling neural nets' representational power with causal semantics is open.
- **Domain transfer** — causal knowledge doesn't easily transfer across settings (cf. IID ML transfer).
- **Practical deployment** — theoretical guarantees rarely translate cleanly to real-world applications.

## Post-2022 context (for reading)

- **LLMs × Causality** (Kıcıman et al. TMLR 2024; Zečević "Causal Parrots" TMLR 2023) — fast-growing sub-area this survey doesn't cover.
- **Causal representation learning** (Schölkopf lineage) emerged as a named sub-field.
- **Interventional ML for interpretability** (bridges §8) — causal attribution for SAE features, reward hacking (Ferreira ICML 2025).

## Use as

Definitional reference. Skip sections less relevant to your angle; re-read Section on your category in depth.
