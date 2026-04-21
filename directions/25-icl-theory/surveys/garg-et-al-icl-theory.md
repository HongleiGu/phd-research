# What Can Transformers Learn In-Context? A Case Study of Simple Function Classes

- **Authors**: Shivam Garg, Dimitris Tsipras, Percy Liang, Gregory Valiant (Stanford)
- **Year / Venue**: NeurIPS 2022
- **arXiv**: 2208.01066

**Why it matters here**: **Foundational empirical ICL paper**. Demonstrates that transformers trained from scratch on (x, f(x)) pairs learn to implement entire function classes in-context — not just memorize. The starting point for all ICL theory work.

## Core Finding

- Trained transformers learn to solve **linear regression** in-context at near-OLS quality — from only a handful of example pairs.
- Extends to **sparse linear functions, 2-layer MLPs, decision trees** — each learned in-context from examples.
- **The transformer implements the learning algorithm** — it's not retrieving similar tasks, it's genuinely performing learning within a forward pass.

## Key Setup

- Train a transformer from scratch on synthetic task distributions.
- Input: N example (x, y) pairs followed by a query x*.
- Output: predicted y*.
- Compare to OLS / lasso / kNN / MLP baselines.

## Key Implications

- **ICL is not memorization** — the model generalizes to genuinely new functions at test time.
- **Transformers can internalize learning algorithms** — raises the question of _which_ algorithm they implement.
- **Scale matters** — enough layers + heads + width are required for each function class.
- **Benchmark for ICL theory** — anyone proposing an ICL mechanism has to explain the Garg results.

## Open Questions It Raises (that later work addresses)

- What algorithm is the transformer running internally? → von Oswald et al. ICML 2023 argue it's implicit gradient descent.
- Does this hold in real language models? → Anthropic induction heads work suggests similar mechanisms at scale.
- What function classes are learnable in-context? → follow-up work maps the boundary.

## How to read it

- Focus on the setup + the OLS-comparison result — that's the foundational contribution.
- The architecture ablations are informative.
- Treat as an existence proof: ICL is genuine learning, not retrieval.

## Companion papers

- **von Oswald et al. ICML 2023** (arXiv 2212.07677) — ICL as implicit gradient descent.
- **Anthropic's Induction Heads** (2022, In-context Learning and Induction Heads) — mechanistic explanation via specific attention heads.
- **Xie et al.** — ICL as Bayesian inference over task distribution.
