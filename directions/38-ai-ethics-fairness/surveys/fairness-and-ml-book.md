# Fairness and Machine Learning: Limitations and Opportunities

- **Authors**: Solon Barocas, Moritz Hardt, Arvind Narayanan
- **Year / Venue**: MIT Press 2023 (online since 2019)
- **Link**: [fairmlbook.org](https://fairmlbook.org)

**Why it matters here**: The **standard textbook** on algorithmic fairness. Foundational reading for anyone working in FAccT-style ML fairness, bias, or discrimination. Grounds the field in measurement theory and critical perspective.

## Core Argument

- **Fairness is not a technical property that can be optimized once** — it's a sociotechnical problem that requires domain knowledge, stakeholder input, and ongoing measurement.
- Common "fairness metrics" (demographic parity, equalized odds, counterfactual fairness) are **mutually incompatible** in most realistic settings (the impossibility theorems).
- **Data + measurement matter more than algorithms** — most unfairness originates in data collection, label definition, and deployment context, not in algorithmic choices.
- **Fairness-through-awareness vs. unawareness** — explicit use of protected attributes can improve fairness but raises legal/ethical issues.

## Framings / Key Concepts

1. **Individual fairness** (similar individuals treated similarly) vs. **group fairness** (aggregate statistics equalized across protected groups) — not the same, often conflicting.
2. **Demographic parity / equalized odds / equalized opportunity** — different formal definitions with trade-offs.
3. **Counterfactual fairness** (Kusner, Loftus, Russell, Silva NeurIPS 2017) — decisions don't change under counterfactual protected-attribute values.
4. **Representation / measurement** — biases in feature construction, label definition, data collection pipelines.
5. **Deployment context** — fairness is context-dependent; no universal fair model.
6. **Impossibility results** — you can't satisfy all fairness metrics simultaneously in general.

## Open Challenges

- **Intersectionality** — fairness across multiple overlapping protected attributes is mathematically hard.
- **Dynamic / deployment fairness** — ML systems shift the distribution they're evaluated on; fairness degrades over time.
- **Individual vs. group trade-offs** — no consensus on which to prioritize.
- **Causal vs. correlational fairness** — causal fairness (Russell, Silva) is rigorous but hard to apply.
- **Fairness in generative models / LLMs** — beyond classification; what does fairness mean for an open-ended text generator?
- **Pluralistic alignment** — whose values? (bridges recent Kirk / PRISM work).
- **Fairness of reasoning / LLM agents** — new surface area; open.

## Use as

Textbook reference + conceptual grounding. Read Chapters 1-3 before doing any fairness research. Then specialize:
- Chapter on causal fairness → §22 bridge.
- Chapter on measurement → §14 bridge.
- Chapter on deployment → real-world PhD projects.

## UK/HK home

- **Cambridge Weller** — Counterfactual Fairness (NeurIPS 2017 co-author); trustworthy ML.
- **UCL Silva / Kusner** — causal fairness foundations.
- **Oxford Russell** — counterfactual fairness + OII policy angle.
- **Oxford OII (Kirk, Binns, Webb)** — FAccT / pluralistic alignment.
- **KCL Chockler** — formal verification of fairness via actual causality.
