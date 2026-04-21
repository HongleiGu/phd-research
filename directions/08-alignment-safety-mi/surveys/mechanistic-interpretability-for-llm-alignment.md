# Mechanistic Interpretability for LLM Alignment

- **Authors**: ?
- **Year / Venue**: arXiv 2026 (Jan)
- **arXiv**: 2602.11180

**Why it matters here**: Maps the **MI → alignment pipeline**: probes, SAEs, circuit tracing, attribution graphs, and their (limited) coverage for detecting misalignment. Most conceptual of the §8 surveys — positions MI as necessary-but-insufficient for alignment.

## Current State (2026)

- **MI as alignment infrastructure** — circuit discovery, feature visualization, activation steering, causal intervention are now the methodological backbone.
- **Integration with established alignment** — MI augments RLHF, Constitutional AI, scalable oversight; doesn't replace them. The 2026 pipeline is MI + RLHF, not MI _or_ RLHF.
- **Opacity is the central unsolved problem** — despite progress, frontier models' internal decision-making remains largely opaque. MI peels the onion, slowly.
- **Scale-dependent interpretability** — MI techniques get harder at frontier scale; emergent behaviors lack clean mechanistic grounding.

## Taxonomy — MI Methods × Alignment Interventions

| MI method | Alignment application |
|---|---|
| Circuit discovery + activation steering | Causal intervention on unsafe behaviors, targeted model editing |
| Feature visualization + SAE variants | Polysemanticity resolution, mechanistic oversight |
| Causal intervention (ablation, patching) | Tracing decision pathways for Constitutional AI enforcement |
| Automated interpretability (LLM-as-interpreter) | Scaling oversight to frontier models |
| Cross-model circuit generalization | Transfer of safety circuits across model families |

## Open Challenges

- **Superposition** — multiple semantic features share individual neurons; undermines attribution and steering. The core research problem SAEs were built to address.
- **Polysemanticity** — one neuron encodes contradictory concepts; intervention has unpredictable side effects.
- **Coverage gaps** — Anthropic publicly reports ~25% of prompts yield satisfying attribution graphs; SAEs capture fractions of total model computation; full coverage would require billions of features at frontier scale.
- **CoT monitorability** — extending interpretability through multi-step reasoning without exponential complexity; reasoning models don't always verbalize their true reasoning.
- **Sleeper-agent detection** — deceptive alignment failures may use circuits that don't activate during training; current MI can't reliably detect.
- **Pluralistic alignment** — different stakeholders want different interpretability guarantees (transparency vs. control vs. causal attribution).
- **Emergent behaviors** — often lack clear mechanistic grounding; alignment forced to rely on post-hoc patches rather than principled interventions.

## Key takeaway

MI is _necessary but insufficient_ for alignment as of 2026. The pipeline depends on:
1. First: solving superposition + polysemanticity (active — SAE evolution).
2. Second: scaling + automation (in progress — Gemma Scope, LLM-as-interpreter).
3. Third: pluralistic guarantees (essentially open).

Anthropic's public target: "reliably detect most AI model problems by 2027." This survey is the roadmap.

## PhD angles

- **Superposition decomposition** — SAE variants that handle it better (Matryoshka, BatchTopK extensions).
- **CoT-aware interpretability** — new class of methods for reasoning models (ties §1 reasoning).
- **Sleeper-agent detection via probing + circuits**.
- **Automated interpretability at scale** — pairs with §25 ICL theory.
- **Transfer / universality theory** — formal results on when SAE features generalize.
