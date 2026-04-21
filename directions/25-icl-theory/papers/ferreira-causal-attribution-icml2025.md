# Causal Attribution for Reward Hacking (ICL-relevant view)

- **Authors**: Pedro Ferreira et al. (Edinburgh Titov group)
- **Year / Venue**: ICML 2025 Actionable Interpretability Workshop — **Outstanding Paper Award**

**Why it's a must-read (from §25 ICL-theory angle)**: Cross-referenced from §1 / §22 — the paper demonstrates **causal intervention on intermediate reasoning steps**, which is a concrete methodological tool for probing ICL mechanisms. If we can causally intervene on what the model learned in-context and show causal effect, we gain much stronger evidence for specific ICL mechanisms.

## Why It Matters for §25

- **Causal intervention is the strongest methodological tool** for claims about ICL mechanism.
- Current ICL theory debates (GD vs. Bayesian vs. induction heads) are stuck in correlational evidence.
- Papers like this provide a methodology to push ICL theory forward.

## Open questions / PhD angles

- **ICL mechanism verification** — use causal intervention to test GD/Bayesian/induction-head hypotheses.
- **ICL robustness** — use attribution to identify brittle ICL behaviors.
- **Causal sensitivity** — which intermediate ICL states are causally critical vs. redundant?

## Bridges

- §1 reasoning — methodology to verify reasoning-mechanism claims.
- §8 alignment — intervention-based interpretability for safety.
- §22 causal ML — primary direction.

_See §1 and §22 for fuller notes on this paper._
