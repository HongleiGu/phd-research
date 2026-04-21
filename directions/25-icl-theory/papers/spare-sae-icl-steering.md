# SpARE: SAE-based Representation Engineering (ICL view)

- **Authors**: Pasquale Minervini group (Edinburgh)
- **Year / Venue**: NAACL 2025

**Why it's a must-read (from §25 angle)**: **Uses SAE features to steer ICL-like behaviors** — demonstrates that ICL can be controlled at the feature level, not just the prompt level. Concrete evidence that ICL has identifiable mechanistic substrates that can be intervened on.

## Why It Matters for §25

- ICL is often treated as mysterious; SpARE provides a handle for **intervening on ICL** via SAE features.
- Makes mechanistic claims about ICL testable — and the tests can be performed at realistic model scale.
- Opens the research question: **are SAE features the atomic units of ICL?**

## Open questions / PhD angles

- **SAE features as ICL mechanism evidence** — systematic study.
- **Controllable ICL via feature steering** — application.
- **Cross-task ICL feature transfer** — do the same features support ICL across tasks?
- **Failure-mode analysis** — when ICL fails, which features are / aren't activated?

## Bridges

- §8 alignment — SAE-based feature control is the common primitive.
- §7 agentic RAG — SpARE was proposed for knowledge-selection; ICL view is a generalization.
- §22 causal ML — causal identification of ICL-relevant features.

_See §7 and §8 for more focused notes on this paper._
