# Explainability for Large Language Models: A Survey

- **Authors**: Haiyan Zhao, Hanjie Chen, Fan Yang, Ninghao Liu, Huiqi Deng, Hengyi Cai, Shuaiqiang Wang, Dawei Yin, Mengnan Du
- **Year / Venue**: ACM TIST 2024
- **arXiv**: 2309.01029

**Why it matters here**: **LLM-specific XAI survey** — extends classical XAI taxonomies (Guidotti 2018, Linardatos 2021) to transformer LMs. Bridges classical XAI with mech interp (§8).

## Current State

- **LLMs expose new XAI challenges**: scale (billions of parameters), capability (emergent behaviors), and opacity (no clear structure in weights / activations).
- **Classical XAI methods partially transfer** — LIME, SHAP, attention can apply to LLM predictions, but interpretability is limited.
- **Mech-interp methods** (SAE, circuit tracing) emerged as the LLM-native XAI toolkit.
- **Explanation paradigms split** along (pre-training vs. inference) and (post-hoc vs. intrinsic) axes.

## Taxonomy (the paper's structure)

1. **Training-stage vs. inference-stage** explanation.
2. **Local (single prediction) vs. global (model-wide)** scope.
3. **Post-hoc vs. intrinsic design**.
4. **Explanation formats**: feature importance, attention maps, natural language explanations, example-based, counterfactual, concept-based, mechanistic.

## Key LLM-Specific Techniques

- **Attention analysis** — heavily studied; interpretability contested (attention ≠ explanation in general).
- **Probing classifiers** — measure what concepts are encoded at each layer.
- **Influence functions** — which training examples most influenced a prediction.
- **Chain-of-thought as explanation** — the model's own reasoning trace. Caveat: often unfaithful (Anthropic finding).
- **Natural-language explanations** — ask the LLM to explain itself; can be unreliable.
- **Mech-interp (SAEs, circuits)** — post-2023 LLM-specific; see §8.

## Open Challenges

- **Faithfulness of self-explanations** — LLM-generated explanations often don't match actual model reasoning (CoT monitorability problem).
- **Scale** — explanation methods that work on GPT-2 / Gemma-2B may not scale to frontier models.
- **Evaluation of LLM explanations** — no consensus metrics.
- **Interpretability of emergent capabilities** — hard to explain something we don't yet understand.
- **Argumentation-based LLM XAI** — Imperial Toni line; different philosophy.
- **Causal attribution for LLM behavior** (bridge §22) — which features / concepts caused this output?
- **Human-understandable explanations** — technical faithfulness vs. human comprehensibility trade-off.

## How to position this in an XAI thesis

- Cite this survey for the **LLM-specific extension** of classical XAI.
- Pair with classical XAI surveys (Guidotti 2018, Linardatos 2021, Rudin 2019 manifesto).
- Pair with mech-interp surveys (§8 Shu et al. SAE survey, Interpretation Meets Safety 2506.05451).
- Bridge to causal attribution (§22 Ferreira ICML 2025).
