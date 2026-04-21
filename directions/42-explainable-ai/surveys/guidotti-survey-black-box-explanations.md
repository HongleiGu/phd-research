# A Survey of Methods for Explaining Black Box Models

- **Authors**: Riccardo Guidotti, Anna Monreale, Salvatore Ruggieri, Franco Turini, Fosca Giannotti, Dino Pedreschi (University of Pisa)
- **Year / Venue**: ACM Computing Surveys 2018
- **DOI**: 10.1145/3236009

**Why it matters here**: The **canonical early XAI survey**. Organizes methods by what problem they solve, not just what technique they use. Foundational citation for any XAI thesis.

## Taxonomy (the key contribution)

### Four explanation problem types
1. **Model explanation (global)** — explain the overall logic of the black-box model.
2. **Outcome explanation (local)** — explain a specific prediction.
3. **Inspection (model inspection)** — understand specific model properties (e.g., which features matter).
4. **Transparent design** — build an interpretable model from scratch (anticipating Rudin 2019).

### Explanation format types
- **Textual rules** (decision trees, rule lists)
- **Feature importance** (SHAP-lineage)
- **Saliency / attention maps** (image-centric)
- **Prototypes / examples** (case-based)
- **Counterfactual** ("if X had been different, outcome would be different")

## Current State (as of the paper's 2018 vintage)

- **The field was fragmented**: dozens of methods solving adjacent but distinct problems under the umbrella "interpretability".
- **Post-hoc methods dominated** research attention (LIME, SHAP, attention maps).
- **Evaluation was ad-hoc** — no standard for "is this explanation good?"
- **Model-agnostic methods** were the growth area; model-specific methods less reusable.

## Open Challenges (many still relevant)

- **Evaluation of explanations** — what makes an explanation _good_? Fidelity, comprehensibility, plausibility are different dimensions.
- **Stability** — small input changes can change explanations dramatically.
- **Trust calibration** — people trust convincing explanations regardless of accuracy.
- **Counterfactual generation** at scale — for large models, counterfactuals are hard to compute.
- **Post-hoc vs. intrinsic** — debate started here; Rudin 2019 amplified.

## Why Use This Paper

- **Frame your research** — pick which of the four problem types you're solving.
- **Cite for definitional grounding** — precedes the 2019+ explosion of XAI papers.
- **Understand the field's structure** — explanations solve different problems; don't conflate.

## Post-2018 Updates

- **Rudin 2019** (Nature MI) — intrinsic interpretability vs. post-hoc.
- **Linardatos et al. 2021** (Entropy) — updated practical review.
- **Zhao et al. TIST 2024** (arXiv 2309.01029) — LLM-specific XAI.
- **Post-hoc mechanistic interp** (SAEs, circuit tracing) — 2023-2026 — extends "inspection" taxonomy category to deep networks.

## Imperial angle

The Imperial Toni / Leofante / Russo cluster leans toward **transparent design** (argumentation-based, logic-based) and **counterfactual** explanations — quadrants 3 and 4 in Guidotti's taxonomy. Leofante's 2025 Springer book "Robust Explainable AI" extends these.
