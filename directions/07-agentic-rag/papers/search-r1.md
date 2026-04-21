# Search-R1: Training LLMs to Reason and Leverage Search Engines with Reinforcement Learning

- **Authors**: Bowen Jin et al.
- **Year / Venue**: arXiv 2025 (verify — early 2025 preprint)
- **arXiv**: 2503.09516 (verify)

**Why it's a must-read**: Canonical 2025 paper on **RL-trained retrieval policies** — training LLMs via GRPO to decide _when_ and _how_ to invoke search during reasoning. Defines the R1-style agentic-search paradigm.

## Core Idea

- Extend R1-style RL training (from DeepSeek-R1) to include a **search tool** as part of the action space.
- Reward signal: only for final answer correctness; learn search policy end-to-end.
- Model learns to formulate queries, iterate on them, and integrate retrieved information.
- No supervised training on search traces — pure RL from outcome rewards.

## Why It Matters for §7

- **Concrete demonstration** that agentic retrieval can be learned via RL, not prompt-engineered.
- **R1-style** — fits the dominant 2025 training paradigm.
- Served as the prototype for many follow-ups: R1-Searcher, ReSearch, ReasonRAG, ParallelSearch, WebDancer, WebSailor, ASearcher.

## Open questions / PhD angles

- **Sample efficiency** — R1-style RL for search is expensive (each trajectory = many web calls).
- **Process rewards for search** — reward good _query formulation_ per step, not just final answer.
- **Cross-domain generalization** — policies learned on Wikipedia-QA don't transfer to scientific / legal / enterprise search.
- **Safety** — RL-trained search agents can retrieve + act on adversarial content.
- **Multimodal search** — extending to image / table / video retrieval.

## Related lineage

- **R1-Searcher, ReSearch, WebDancer, WebSailor, ASearcher** — 2025 follow-ups; a whole family.
- **ReasonRAG** — process-reward version.
- **OSWorld agents** (Tao Yu) — computer-use agents that also use search, different setting.

## Closed systems to benchmark against

- OpenAI Deep Research, Perplexity Deep Research, Gemini DR, Kimi-Researcher — closed-source flagships in the same space. Academic open-source is closing the gap.

## Bridges

- §2 agentic RL — search as an RL-trainable tool.
- §1 reasoning — search augments reasoning.
- §8 alignment — search agents as potential attack surface.
