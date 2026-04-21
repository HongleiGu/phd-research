# LIGHT Architecture + BEAM Benchmark for Long-Term Memory

- **Authors**: (from the 2510.27246 paper)
- **Year / Venue**: arXiv 2510.27246, updated Feb 2026

**Why it's a must-read**: Provides both the **benchmark** (BEAM — up to 10M token conversations) and the **architecture** (LIGHT — tripartite episodic / working / scratchpad memory). One-paper-two-contributions; directly defines the state of the art in LLM long-term memory.

## Core Contributions

### BEAM benchmark
- Automated generation of **coherent 10M-token conversations** with validated probe questions.
- Probes specific memory abilities (episodic recall, fact aggregation, temporal reasoning).
- Exposes that **even 1M-token context models fail** at realistic multi-session coherence.

### LIGHT architecture
- Tripartite memory: **long-term episodic**, **short-term working**, **scratchpad for salient facts**.
- Cognitive science-inspired design.
- 3.5%–12.69% average gains across backbones vs. context-only baselines.

## Why It Matters for §7

- **Benchmark** — reliable evaluation for long-term memory / agentic RAG work.
- **Architecture** — reference point for any memory-system design.
- Directly addresses the "**long context ≠ memory**" thesis that's gaining traction in 2025.

## Open questions / PhD angles

- **Forgetting mechanisms** — LIGHT doesn't model principled decay.
- **Cross-conversation interference** — multi-user/multi-task memory isolation.
- **Compute overhead** — Pareto trade-off with memory size.
- **Temporal reasoning over memory** — causal/sequential inference, not just recall.
- **Compressed memory** — SAE-based memory, or latent memory tokens (MemGen lineage).
- **Memory for agents** — MIRIX, MemAgent, MemBench are adjacent.

## Related lines

- **MIRIX** — multi-agent persistent memory.
- **MemAgent** — RL-trained memory controller.
- **MemBench** — memory-specific evaluation.
- **LiCoMemory / CogniGraph** — long-context graph memory.

## Bridges

- §8 alignment — memory as an attack surface (can you poison memory?).
- §13 knowledge editing — memory as a form of knowledge.
- §2 agentic RL — memory for long-horizon agents.

## UK home

- No single UK flagship group on memory systems — emerging area.
- Adjacent: Rei (IC) via agentic memory angle; Yulan He (KCL) via long-context QA.
