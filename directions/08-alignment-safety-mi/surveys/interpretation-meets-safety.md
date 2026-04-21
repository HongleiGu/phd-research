# Interpretation Meets Safety

- **Authors**: ?
- **Year / Venue**: arXiv 2025
- **arXiv**: 2506.05451

**Why it matters here**: The explicit bridge between **mech interp** and **safety/alignment**. Where the SAE survey (2503.05613) covers the interpretability side and the LRM safety survey (2504.17704) covers the safety side, this one argues they should be the same research program.

## Current State

- **Overlooked connection** — interpretation techniques exist, safety mitigations exist, but few works operationalize their connection as an integrated pipeline.
- **Practical gap** — methods are siloed; SAE-based feature analysis and jailbreak-defense research live in different venues.
- **Deployment drives urgency** — as LLMs see broader real-world adoption, understanding causes (not just symptoms) of unsafe behaviors becomes critical.
- **No prior systematization** — the survey covers ~70 works across Software Engineering, AI, Computational Linguistics to build the first unified taxonomy.

## Taxonomy (Workflow-Stage Organization)

1. **Methods** — interpretation techniques (SAEs, circuit tracing, attribution, probes).
2. **Safety enhancements** — how interpretation insights feed into safety interventions (steering, filtering, retraining).
3. **Operationalizing tools** — actual deployable tools (circuit tracers, SAE libraries, monitor frameworks).
4. **Workflow-stage vs. capability** — organizes by pipeline phase rather than by technique, which emphasizes the interp→safety flow.
5. **Cross-disciplinary spread** — the useful methods aren't all in one field; survey aggregates from SE, AI, CL.

## Open Challenges

- **SAE-based safety classifiers** — using SAE features for pre-deployment detection of unsafe behaviors is still early-stage.
- **Circuit-level backdoor / trojan detection** — mechanistic identification of malicious edits is nascent.
- **Real-time trade-offs** — deep interpretation is expensive; production systems need safety monitors that run inline.
- **Generalization across models** — methods validated on one architecture don't cleanly transfer; universality claims need empirical backing.
- **Tool maturity** — few user-friendly tools for practitioners; research code dominates.
- **Causal attribution** — moving from correlation (feature X activates on unsafe outputs) to causation (feature X _causes_ unsafe outputs) needs stronger methods.
- **Scaling** — techniques that work on GPT-2/Gemma-2B strain at frontier model scale.

## PhD angles

- **Operational SAE-safety classifiers** — build one that works at deployment latency. Very IC/Oxford-compatible (Lomuscio + Gal).
- **Causal interpretability for alignment** — pair §22 causal ML + §8 SAE.
- **Interp-tool maturation** — developmental interpretability pipelines for safety labs.
- **Cross-model transfer** — theory + empirical study of feature universality.

Read together, 2503.05613 (SAE survey) + 2504.17704 (LRM safety) + 2506.05451 (this one) form the thesis framework: **interpretability is the only scalable route to safety, and SAEs are the current best tool**.
