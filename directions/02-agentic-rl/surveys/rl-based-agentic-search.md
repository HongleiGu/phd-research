# A Comprehensive Survey on RL-based Agentic Search

- **Authors**: (multi-author; maintained GitHub list)
- **Year / Venue**: arXiv 2025
- **arXiv**: 2510.16724
- **Resource**: [Awesome-RL-based-Agentic-Search-Papers](https://github.com/ventr1c/Awesome-RL-based-Agentic-Search-Papers)

**Why it matters here**: Narrow deep-dive into RL-trained retrieval/search agents (Search-R1, ReasonRAG, ParallelSearch). Bridges §2 (agentic RL) with §7 (agentic RAG). Read alongside the Agentic RAG survey (2501.09136) for the retrieval-first view.

## Current State

- **RAG → Agentic Search paradigm shift** — moving from single-turn retrieval + generation to multi-turn "plan, retrieve, reflect" loops where the LLM decides _when_, _how much_, and _what_ to retrieve.
- **RL is now the default training mechanism** for retrieval policies, replacing hand-tuned heuristics (when-to-retrieve thresholds, query-rewriting rules).
- **Dominant methods:** Search-R1, R1-Searcher, ReasonRAG, ParallelSearch, WebDancer, WebSailor, ASearcher — all outcome-reward or process-reward RL on multi-turn tool-calling trajectories.
- **Closed systems still lead on BrowseComp** — OpenAI Deep Research, Perplexity Deep Research, Gemini DR, Kimi-Researcher — open research hasn't caught up yet.

## Taxonomy (Three Axes)

1. **Functional Role** — what RL is optimizing: the retrieval policy (when to query), the query-formulation policy (what to ask), or the evidence-aggregation policy (how to compose retrieved chunks).
2. **Optimization Strategy** — outcome rewards (final answer), process rewards (per-step quality), LLM-as-judge rewards, or hybrid. Process rewards dominate for long-horizon search but cost more to collect.
3. **Scope** — domain-specific (code, math, biomedical) vs. open-web general-purpose. Cross-domain generalization is still weak.
4. **Grounding vs. reasoning split** — RAG addresses factual grounding; agentic RL extends this to reasoning _about_ when to ground.
5. **Self-improvement loops** — search trajectories generate their own training data when outcome can be scored (answer verification, code execution).

## Open Challenges

- **Evaluation protocols** — BrowseComp, GAIA, HotpotQA, MuSiQue all capture different aspects; no unified metric for "agentic search quality" that controls for compute and retrieval budget.
- **Reward hacking on retrieval** — agents learn to retrieve a lot to pad context without improving correctness; process rewards help but can themselves be gamed.
- **Sample efficiency** — real web-based environments are slow and costly; sim-to-real gap between cached/offline retrieval and live search is real.
- **Cross-domain generalization** — policies trained on Wikipedia/web don't transfer to scientific literature, legal, or proprietary domains without substantial re-training.
- **Theoretical understanding** — we lack convergence/optimality results for multi-turn retrieval RL; everything is empirical.
- **Human-agent alignment** — user preferences on search behavior (depth vs. speed, coverage vs. precision) aren't cleanly encoded in current reward signals.
- **Modular architecture** — cleanly separating controller / LLM-reasoner / retriever is an open systems problem; current SOTA agents blur these.

## PhD angles this opens

- Process-reward design for retrieval specifically (not just answer-level).
- Cross-domain generalization benchmarks for agentic search.
- RL-trained retrieval with _explicit_ uncertainty / abstention (pairs with §19 Bayesian DL and §8 alignment).
- Multimodal agentic search (retrieval over tables, figures, video) — essentially unexplored.
