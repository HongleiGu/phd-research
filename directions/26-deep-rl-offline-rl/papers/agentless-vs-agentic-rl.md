# Agentless: Demystifying LLM-based Software Engineering Agents

- **Authors**: Chunqiu Steven Xia et al.
- **Year / Venue**: arXiv 2407.01489, 2024 (continues to be referenced in 2025)

**Why it's a must-read (from §26 Deep RL angle)**: Provocative counter-argument to the "agentic RL" default — shows that for SWE-bench tasks, **well-structured non-agentic pipelines** often beat agentic frameworks trained with RL. Makes the case that Deep RL may not always be the right tool.

## Core Claim

- Agentic frameworks (AutoGPT, Devin-style) add complexity that often hurts performance.
- A simple three-phase pipeline (localization → repair → validation) beats agents on SWE-bench.
- The real improvements come from **model capability**, not agent scaffolding.

## Why It Matters for §26

- Forces a critical question: **when does RL-trained agency add value over structured pipelines?**
- Methodological humility — RL-trained agents aren't automatically better than prompted pipelines.
- Informs thesis-framing for anyone tempted to "just do RL" on a new problem.

## Open questions / PhD angles

- **Systematic agentic-vs-agentless comparison** — when does each win?
- **Hybrid systems** — structured pipeline + RL-trained sub-components.
- **Task taxonomy** for agentic-RL benefit — which tasks genuinely need learned autonomy?

## Bridges

- §12 code agents — primary domain.
- §2 agentic RL — provocative counter-example.
- §14 evaluation — questions standard agentic benchmarks.

## Take-away for §26 specifically

Deep RL PhD students should read this as a reality check. RL is a powerful tool but not always the right tool. Good RL-based research contributions should **show** where RL beats simpler alternatives, not assume it.
