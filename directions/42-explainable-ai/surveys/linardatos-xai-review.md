# Explainable AI: A Review of Machine Learning Interpretability Methods

- **Authors**: Pantelis Linardatos, Vasilis Papastefanopoulos, Sotiris Kotsiantis
- **Year / Venue**: Entropy 2021
- **DOI**: 10.3390/e23010018

**Why it matters here**: **Updated practical review** covering interpretability techniques a few years after Guidotti (2018) and after Rudin (2019) reframed the field. Best as a "what are the actual techniques people use" reference.

## Techniques Covered

### Post-hoc methods
- **LIME** — local linear approximation around a single prediction.
- **SHAP** — Shapley values as feature importance; theoretically principled unification.
- **Integrated Gradients** — axiomatic gradient-based attribution.
- **Attention visualization** — attention weights as (partial) explanation.
- **Counterfactual explanations** — minimal change to flip prediction.
- **Anchor explanations** — rules that "sufficiently" determine a prediction.

### Intrinsic interpretability
- **Decision trees, rule lists, scored rule sets**.
- **Generalized Additive Models (GAMs)**.
- **Prototype-based methods** — ProtoPNet, case-based reasoning.
- **Concept Bottleneck Models (CBMs)** — predict concepts then outcomes.

### Model-specific
- **Class Activation Maps** for CNNs.
- **Attention maps** for transformers (though interpretability debated).
- **Neural Additive Models** — GAMs with neural-net univariate functions.

## Current State (2021 vintage, still broadly accurate for tabular)

- **LIME / SHAP / Integrated Gradients are the default toolkit** — widely used in practice.
- **Intrinsic interpretability has its advocates** (Rudin, Toni) but post-hoc dominates in papers.
- **Evaluation is still ad-hoc** — user studies, proxy metrics, no gold standard.

## Open Challenges (2021 → 2026 update)

- **Mechanistic interpretability** (SAEs, circuit tracing) emerged after 2022 and is now a separate track; this survey doesn't cover it.
- **LLM-specific XAI** emerged; see Zhao et al. TIST 2024 (arXiv 2309.01029).
- **Counterfactual robustness** — counterfactuals can be gamed or unstable (Leofante 2025 book).
- **Argumentation-based XAI** (Toni line) — alternative to both post-hoc and decision-tree-style intrinsic.
- **XAI for LLMs / generative models** — fundamentally open.

## Use as

Practical reference. For each technique, the paper gives intuition + pros/cons. Pair with:
- Guidotti 2018 (taxonomy).
- Rudin 2019 (manifesto).
- Zhao et al. 2024 (LLM-specific).
- Leofante 2025 book (robust XAI).
