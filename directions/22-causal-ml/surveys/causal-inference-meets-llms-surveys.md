# Causal Inference Meets LLMs — Recent Surveys (2024–2025)

**Why it matters here**: Fast-moving subarea — multiple 2024-2025 surveys emerging on LLM × causality. For PhD framing, the anchor trio remains:
1. **Kaddour et al. 2022** (arXiv 2206.15475) — definitional causal-ML.
2. **Kıcıman et al. 2024** (TMLR, 2305.00050) — optimistic LLM-in-the-loop view.
3. **Zečević et al. 2023** (TMLR, 2308.13067) — skeptical "causal parrots" counterpoint.

The 2024-2025 surveys build on these three.

## What the 2024–2025 Surveys Cover

- **Causal representation learning × LLMs** — treating LLM internals as latent causal variables (overlaps §8 mech interp).
- **Causal attribution for LLM behavior** — what caused a specific output? (Ferreira et al. ICML 2025 Outstanding Paper on causal attribution for reward hacking).
- **LLM-assisted causal discovery** — LLM-proposed graph structure + classical verification.
- **Causal inference in LLM evaluation** — why do some benchmarks leak into training? What does that mean causally?
- **Counterfactual explanations** using LLMs (bridges §42 XAI).

## Key 2024-2025 Methods Worth Knowing

- **Ferreira et al. ICML 2025** — Causal attribution for reward hacking (Titov group, Edinburgh). **Outstanding Paper Award, Actionable Interpretability Workshop**.
- **Counterfactual Parrots** follow-ups — extending Zečević's critique to new benchmarks.
- **LLM-powered causal discovery tools** — e.g., LLM as API for PC algorithm / GES.
- **Causal probing via SAEs** (overlap with §8) — do SAE features encode causal variables?

## Evaluation for this sub-area

- **Don't use textbook causal scenarios** — Zečević showed these leak.
- **Algorithmically-generated novel causal structures** are the rigorous test.
- **Interventional benchmarks** (do-calculus, counterfactuals) separate parroting from reasoning.

## How to use as a PhD framework

- **Defensive framing**: cite Zečević to motivate why LLMs alone aren't enough.
- **Constructive framing**: cite Kıcıman to propose LLM-in-the-loop hybrid methods.
- **Principled framing**: cite Kaddour for the classical methods you're extending.

## PhD angles (specific to LLM × causality)

- **Interventional-signal fine-tuning** — train LLMs on simulated interventions; test generalization.
- **SAE-based causal probing** — do LLMs encode causal concepts as features? (with §8).
- **Counterfactual coherence tests** — new benchmarks resistant to memorization.
- **Causal attribution for alignment** — use causal inference to identify _why_ a model is misaligned (Ferreira's direction).
- **LLM-assisted drug discovery / medical causal inference** — pairs with §9 and van der Schaar.

Verify specific 2024-2025 survey arXiv IDs before citing; the field is moving fast.
