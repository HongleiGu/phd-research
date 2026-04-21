# Causal Parrots: Large Language Models May Talk Causality But Are Not Causal

- **Authors**: Matej Zečević, Moritz Willig, Devendra Singh Dhami, Kristian Kersting
- **Year / Venue**: TMLR 2023
- **arXiv**: 2308.13067

**Why it matters here**: The **critical counterpoint** to Kıcıman et al. If Kıcıman argues LLMs can be useful in causal pipelines, Zečević argues they can't actually reason causally — they recite. Essential framing for thesis arguments about LLM causal limits.

## Core Argument

- LLMs exhibit surprisingly good performance on **Causal Inference Benchmarks (CIBs)** — but this is because CIB answers appear in training data.
- When you test with **genuinely novel causal structures** not in training data, LLM performance collapses.
- The "causal" appearance of LLM outputs reflects **parroting of causal vocabulary + textbook reasoning**, not performance of actual causal inference.
- LLMs are trained on **correlational data** and have no interventional signal.

## Evidence Presented

1. LLMs match answers on well-known causal scenarios (water → rain, smoking → cancer) — these are memorized.
2. On algorithmically-generated causal structures with novel variable names, performance drops substantially.
3. Chain-of-thought doesn't help reliably — the model confabulates plausible-looking causal reasoning.
4. Intervention questions (Pearl's do-calculus, counterfactuals) are the hardest, not the easiest.

## Implications

- **Don't equate LLM causal fluency with causal reasoning**.
- **Classical causal methods are not obsoleted** by LLMs — they're complementary at best.
- **LLM-in-the-loop causal discovery** should treat LLMs as **domain-knowledge oracles**, not as causal reasoners.
- **Evaluation of causal LLMs must use novel structures**, not standard textbook scenarios.

## Open Questions the Paper Raises

- Can LLMs be **trained** to do causal inference (not just recite it)? If so, how?
- What training data / RL signal could impart interventional understanding?
- Does chain-of-thought or tool use (e.g., symbolic causal solvers) recover genuine causal reasoning?
- Where's the line between "statistical parroting" and "causal reasoning"? Is there one?
- Could mechanistic interpretability (SAEs) find "causal" features inside LLMs? If found, would they correspond to real causal knowledge?

## How to cite alongside Kıcıman

Read together:
- Kıcıman et al. (2024): optimistic view; LLMs as useful causal-pipeline components.
- Zečević et al. (2023): pessimistic view; LLM causal outputs are recitation.
- Reality: both are partially right. LLMs help as domain-knowledge encoders; they don't do interventional inference; combining them with classical causal methods is the useful direction.

## PhD angle

- **Training LLMs to reason causally** — via interventional data, RL on causal reward signals, or neurosymbolic causal reasoners (bridges §10).
- **Benchmark design** that resists memorization and tests genuine novel-structure causal inference.
- **Causal representation learning** — can LLM internals encode causal structure? (SAE bridge with §8)
