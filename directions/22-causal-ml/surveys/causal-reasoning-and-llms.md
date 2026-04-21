# Causal Reasoning and Large Language Models: Opening a New Frontier for Causality

- **Authors**: Emre Kıcıman, Robert Ness, Amit Sharma, Chenhao Tan
- **Year / Venue**: TMLR 2024
- **arXiv**: 2305.00050

**Why it matters here**: The **LLM × causality** opening paper. Where Kaddour et al. (2022) covers classical causal ML, this paper empirically evaluates LLMs on causal tasks and proposes an LLM-in-the-loop causal discovery agenda. Essential starting point if you want to work at this intersection.

## Current State

- **LLMs are surprisingly good at some causal tasks** — natural-language causal claims, commonsense causal reasoning, pairwise cause/effect judgements. Better than chance, sometimes near-human.
- **But they're doing _something_, not _causality_** — the paper and Zečević's "Causal Parrots" (TMLR 2023) argue LLMs recite causal structure from training data rather than perform inference.
- **LLM-in-the-loop causal discovery** — use LLMs as a component in classical causal pipelines: propose hypotheses, label data, encode domain knowledge as priors.
- **Hybrid framing** — neither pure LLM nor pure causal; composition of both is where the field is going.

## Framings / Key Ideas

1. **Causal capability taxonomy** — pairwise cause/effect, counterfactual reasoning, causal attribution, causal discovery, intervention prediction. LLMs differ across these.
2. **LLMs as domain-knowledge encoders** — natural-language priors for causal graph construction; the most defensible use case.
3. **LLM-assisted causal inference** — LLM proposes structure, classical methods verify.
4. **Benchmarks proposed** — multiple causal-QA datasets tested; no single benchmark yet standard.
5. **Caveats about memorization** — LLMs may be retrieving remembered answers; holds especially on textbook-style causal examples.

## Open Challenges

- **Separating knowledge recall from inference** — when an LLM answers a causal question, is it reasoning or recalling?
- **Causal interventional tasks** are where LLMs are weakest; few benchmarks, few methods.
- **Counterfactual coherence** — LLM counterfactuals are plausible but not guaranteed structurally valid.
- **Scale of causal domains** — most evaluation is small-scale; unclear how LLMs perform on complex real-world causal graphs.
- **Integration with classical causal methods** — LLM-in-the-loop designs are ad-hoc; principled frameworks missing.
- **Causal attribution of LLM behavior** — reverse the question: what are the causal mechanisms inside the LLM that produce a given output? (bridges §8, Ferreira ICML 2025).
- **Temporal reasoning** — LLMs struggle with causally-structured temporal inference.

## Companion paper

- **Zečević et al. "Causal Parrots" (TMLR 2023)** — skeptical counterpoint; argues LLMs recite causal structure without inferring. Read both.

## PhD angles

- **Causal attribution of LLM behavior** (pairs with §8 alignment/MI, §25 ICL theory) — e.g., Ferreira et al. ICML 2025 Outstanding Paper on causal attribution for reward hacking.
- **LLM-assisted causal discovery** for domain-specific settings (medical, legal).
- **Counterfactual benchmarks** that resist memorization.
- **Causal representation learning with LLM priors** — inject natural-language domain knowledge.
- **Medical causal inference** — pairs with §9 and van der Schaar's CCAIM at Cambridge.
