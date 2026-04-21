# Benchmarking and Enhancing Long-Term Memory in LLMs

- **Authors**: ?
- **Year / Venue**: arXiv 2025, updated Feb 2026
- **arXiv**: 2510.27246

**Why it matters here**: Frames agentic memory (MIRIX, MemAgent, MemBench, LiCoMemory) — persistent, editable, temporally aware. Key insight: **long context ≠ memory**. Even 1M-token models fail at coherent multi-session retention. Introduces the **BEAM benchmark** (up to 10M tokens) and **LIGHT architecture** (tripartite episodic / working / scratchpad).

## Current State

- **1M-token context windows are insufficient** — the paper directly demonstrates that even at this scale, LLMs (with and without retrieval) fail as dialogues extend.
- **Benchmark gap** — existing memory evals are shallow: narrow domains, short conversations, recall-only. Don't test realistic memory.
- **Monolithic memory** — current LLM "memory" is a single undifferentiated context mechanism, not a system of specialized subsystems.
- **Retrieval alone doesn't solve it** — even with augmentation, multi-session coherence degrades at scale.

## Framing: LIGHT Tripartite Memory Architecture

1. **Long-term episodic memory** — event-based, dated, retrievable by temporal/contextual cues.
2. **Short-term working memory** — current task state, limited capacity.
3. **Scratchpad for salient facts** — aggregated high-importance info extracted from history.
4. **Cognitive grounding** — explicitly mirrors human memory systems (episodic vs. semantic vs. working).
5. **Model-agnostic** — LIGHT reportedly gives 3.5%–12.69% gains across backbones.
6. **BEAM benchmark** — automated 10M-token coherent conversation generation with validated probe questions.

## Open Challenges

- **Scale frontier** — BEAM pushes to 10M tokens but true human-like memory operates on much longer timescales (years of interaction); we don't know where performance plateaus.
- **Forgetting mechanisms** — current designs don't implement principled decay or importance-weighted retention; just FIFO or embedding-similarity.
- **Cross-conversation interference** — multi-user / multi-task systems risk memory bleeding between contexts; isolation strategies underdeveloped.
- **Compute overhead** — LIGHT-style memory systems add non-trivial inference cost; Pareto boundaries unclear.
- **Temporal reasoning** — memory is mostly treated as static retrieval; dynamic temporal reasoning (causal chains, sequence inference across time) is underdeveloped.
- **Domain generalization** — 100 conversations × 2000 questions is a narrow validation; legal/medical/scientific long-context is a different ballgame.
- **Comparison gaps** — not directly benchmarked against MIRIX, MemAgent, MemBench, LiCoMemory/CogniGraph, leaving relative merit unclear.

## Adjacent architectures to know

- **MIRIX** — multi-agent persistent memory.
- **MemAgent** — RL-trained memory controller.
- **MemBench** — memory-specific evaluation suite.
- **LiCoMemory / CogniGraph** — long-context graph memory.

## PhD angles

- **Principled forgetting / memory consolidation** — human-inspired decay curves.
- **Memory compression via SAEs** — pairs with §8 mech interp.
- **Temporal reasoning over memory** — not just recall, but causal/sequential inference across time.
- **Memory evaluation** — BEAM-like benchmarks for specialized domains (medical, legal, multi-agent).
- **Memory as first-class trainable module** with its own reward signal, rather than implicit in context.
