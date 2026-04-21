# A Survey on In-Context Learning

- **Authors**: Qingxiu Dong et al.
- **Year / Venue**: EMNLP 2024
- **arXiv**: 2301.00234

**Why it matters here**: The **reference ICL survey** — ICL is the phenomenon where LLMs adapt to new tasks from examples in the prompt, without gradient updates. This survey covers demonstration selection, prompt design, and the emerging mechanistic explanations.

## Current State

- **ICL is ubiquitous but poorly understood** — it works, it generalizes, and yet the mechanisms are contested.
- **Two dominant framings**: (1) ICL as Bayesian inference over an implicit task distribution; (2) ICL as implicit gradient descent on demonstrations (von Oswald et al. ICML 2023).
- **Performance varies wildly with demonstration choice** — selection, ordering, format matter enormously; no principled recipe.
- **Scale matters**: ICL emerges sharply at certain scale thresholds; smaller models can't ICL effectively on new task types.

## Taxonomy / Framings

1. **Demonstration selection** — similarity-based, diversity-based, learned retrievers (kNN-prompt, EPR).
2. **Prompt / demonstration formatting** — ordering, separators, chain-of-thought, self-consistency.
3. **Mechanistic explanations** — induction heads (Anthropic); ICL as GD (von Oswald); Bayesian task inference (Xie et al.).
4. **ICL as meta-learning** — the pretraining objective implicitly meta-learns ICL capability.
5. **Chain-of-thought within ICL** — ICL + CoT is the dominant reasoning regime.
6. **ICL theoretical analysis** — Garg et al. NeurIPS 2022 (transformers learn linear functions in-context) as foundational.

## Open Challenges

- **Why does ICL work?** — no consensus mechanistic story; competing theories (Bayesian, GD, pattern matching) have incomplete evidence each.
- **Demonstration-selection sensitivity** — performance can vary 10-30 points depending on examples; making ICL reliable is an engineering nightmare.
- **ICL vs. fine-tuning** — when does each dominate? Crisp boundaries unclear.
- **Scaling laws for ICL** — how does ICL capability scale with model size + demonstration count?
- **ICL for complex tasks** — CoT-free ICL fails on multi-step tasks; CoT-inclusive ICL works but mechanism unclear.
- **Uncertainty in ICL** — how to know when the ICL task is out-of-distribution? (bridges §19).
- **Steering ICL via SAEs** — can mech-interp features control what the model learns from demonstrations? (bridges §8).

## Foundational ICL-theory papers to read with this

- **Garg et al. NeurIPS 2022** (arXiv 2208.01066) — "What can transformers learn in-context?" Empirical demonstration + simple function classes.
- **von Oswald et al. ICML 2023** (arXiv 2212.07677) — "Transformers learn in-context by gradient descent."
- **Anthropic's "Induction Heads" (2022)** — mechanistic account at specific attention heads.

## PhD angles

- **Mechanistic unification** — resolve the GD vs. Bayesian vs. pattern-matching debate via mech-interp.
- **Reliable ICL** — methods that make ICL performance robust to demonstration choice.
- **ICL for OOD / abstention** — uncertainty-aware ICL (pairs with §19 Bayesian DL).
- **ICL + tool use** — when can ICL emerge for tool-using policies without fine-tuning? (pairs with §2).
- **SAE-based ICL steering** (pairs with §8).
