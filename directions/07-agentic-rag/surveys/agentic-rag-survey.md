# Agentic Retrieval-Augmented Generation: A Survey on Agentic RAG

- **Authors**: ?
- **Year / Venue**: arXiv 2025, updated April 2026
- **arXiv**: 2501.09136

**Why it matters here**: The go-to agentic-RAG survey. Traces the **Naïve → Advanced → Modular → Graph → Agentic** evolution. Core reading for §7 — this is what makes "agentic RAG" a coherent thing rather than a buzzword.

## Current State — Evolution of RAG

- **Naïve RAG**: static retrieval + generation; single-shot; dominant ~2020–2022.
- **Advanced RAG**: pre/post-processing (query rewriting, chunking strategies, re-ranking); still a fixed pipeline.
- **Modular RAG**: decomposed workflows with specialized retrieval/ranking/synthesis stages; composable but still static orchestration.
- **Graph-Based RAG** (HippoRAG, GraphRAG, LightRAG): structured reasoning over explicit relations; multi-hop capability; improves coherence.
- **Agentic RAG**: embeds an autonomous agent that **dynamically manages retrieval strategy**, iteratively refines context, adapts workflow based on intermediate results. This is where the frontier is.

## Taxonomy — Architectural Patterns

1. **Agent cardinality** — single-agent (ReasonRAG, Search-R1, unified planning) vs. multi-agent (separate planner / retriever / critic agents coordinating).
2. **Control structure** — sequential (fixed step-order) vs. hierarchical / adaptive orchestration (agent decides next action per state).
3. **Autonomy level** — pure tool-use vs. tool-use + self-reflection + self-correction loops.
4. **Knowledge representation** — vector embeddings, knowledge graphs, hybrid dense+graph retrieval.
5. **Notable methods**: A-RAG (hierarchical retrieval interfaces exposed to the model), Search-R1 (RL-trained retrieval), ReasonRAG (process-reward training), HippoRAG/GraphRAG (graph reasoning), LiCoMemory (CogniGraph).

## Open Challenges

- **Evaluation** — no unified benchmark for multi-step agentic retrieval quality; current evals (RAGAS, HotpotQA, MuSiQue) measure different things.
- **Agent coordination overhead** — multi-agent systems spend 30-60% of tokens on coordination; no clean way to amortize this.
- **Memory management** — balancing context window (finite) against long-horizon task retention (ever-growing); pairs with 2510.27246.
- **Efficiency & scalability** — iterative retrieval is 5-20× more expensive than single-shot RAG; practical deployment economics are unclear.
- **Trustworthiness** — explainability of retrieval decisions, hallucination detection in RAG outputs, provenance tracking.
- **Multimodal RAG** — extending agentic patterns to images/tables/video is largely unexplored.
- **Knowledge freshness** — agents operating on dynamic corpora face staleness; index update strategies are ad-hoc.

## Key shift to internalize

Naïve RAG = "retrieve then generate." Agentic RAG = "retrieval is a tool the reasoner calls as part of its plan." This shifts evaluation from IR metrics (precision/recall) to planning metrics (efficiency, coverage, correctness at answer level).

## PhD angles

- **Process-reward design for retrieval** — per-step evidence quality, not just final answer.
- **Multimodal agentic RAG** — under-explored, industry starting to push.
- **Memory × retrieval** — persistent editable memory as a retrieval backend (bridges §13 knowledge editing).
- **Faithfulness-aware agentic RAG** — abstention when evidence is insufficient (bridges §8, §19).
