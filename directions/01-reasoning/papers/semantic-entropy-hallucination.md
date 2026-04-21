# Detecting Hallucinations in LLMs Using Semantic Entropy

- **Authors**: Lorenz Kuhn, Yarin Gal, Sebastian Farquhar (Oxford OATML)
- **Year / Venue**: Nature 2024 (high-impact journal piece)
- **Link**: Nature 2024; OATML page

**Why it's a must-read**: The **semantic entropy** method — aggregate uncertainty at the meaning level, not the token level. Frontier for hallucination / confabulation detection; Nature-venue signal of field maturity. Imperial-adjacent via OATML UK cluster.

## Core Idea

- Sample multiple completions; cluster by semantic equivalence (NLI-based); compute entropy over semantic clusters.
- **Semantic entropy correlates strongly with hallucination/confabulation** — much better than token-level likelihood or naive sampling methods.
- **Training-free** — uses only a sampler + NLI model.

## Why It Matters for §1 (reasoning + uncertainty)

- Directly useful for **when the model should abstain** during reasoning — a key open problem.
- Bridges §1 reasoning with §19 Bayesian DL (uncertainty quantification) and §8 alignment (hallucination as a safety failure).
- Oxford OATML continues extending this line — "Uncertainty-Aware Step-wise Verification with Generative Reward Models" (Aichberger et al. 2025) is the natural follow-up.

## Open questions / PhD angles

- Extending semantic entropy to **multi-step reasoning** (per-step uncertainty).
- Integration with PRMs — can uncertainty replace or augment learned process rewards?
- Efficient semantic entropy — the sampling cost is non-trivial.
- **Semantic entropy for LLM agents** — abstention / help-seeking in agentic workflows.

## Bridges

- §8 alignment (hallucination detection as safety).
- §19 Bayesian DL (calibrated uncertainty).
- §14 evaluation (faithfulness metrics).
