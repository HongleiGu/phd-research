# LLM-based Multi-Agent Systems: A Survey

- **Authors**: (multiple 2024 surveys exist; verify specific arXiv)
- **Year / Venue**: arXiv 2024

**Why it matters here**: Bridges **classical MARL → LLM-multi-agent systems**. Where the 2022 JAIR MARL survey covers classical RL-based multi-agent training, this covers the 2023-2024 LLM-based multi-agent paradigm: AutoGen, CAMEL, multi-agent debate, LLM agent committees.

## Current State

- **LLM multi-agent systems are mostly prompting-based** — classical MARL training (RL, CTDE) is rarely applied to LLM agents at scale.
- **AutoGen, CAMEL, MetaGPT** define the engineering patterns: role-playing agents, conversation-driven orchestration, specialist-agent teams.
- **Multi-agent debate / reflection** — multiple LLM instances argue or critique each other to improve output quality.
- **The classical MARL → LLM-MA translation is incomplete** — concepts like CTDE, value decomposition, emergent communication don't cleanly transfer to LLM-based agents yet.

## Architectural Patterns

1. **Role-playing multi-agent** — LLMs assume personas (Manager, Coder, Reviewer) and coordinate via conversation.
2. **Debate / critic architectures** — generator + critic + refiner loops; sometimes multiple generators.
3. **Hierarchical orchestration** — manager LLM delegates to worker LLMs.
4. **Committee / ensemble voting** — multiple LLMs independently solve, aggregated via voting.
5. **Specialist teams** — domain-specialized LLMs collaborating on interdependent subtasks (MetaGPT for software).
6. **Self-improvement loops** — agents refine via reflection (Reflexion, Self-Refine) — borderline single/multi-agent.

## Open Challenges

- **Coordination overhead** — multi-agent systems spend 30-60% of tokens on meta-coordination; efficiency is poor.
- **Emergent behavior** — deceptive collusion, groupthink, and instability in LLM agent committees.
- **Credit assignment** — same classical MARL problem, now in language-action space.
- **When is multi-agent better than single-agent?** — unclear; multi-agent often loses to a strong single agent on same compute.
- **LLM-MA × classical MARL** — can we train LLM agents with MARL algorithms rather than just prompting? Mostly open.
- **Safety of LLM multi-agent systems** — new attack surfaces when agents can collude or manipulate each other (bridges §8).
- **Benchmarking** — no standard benchmarks; papers report on custom tasks.

## Companion to read

- **Foerster LOLA / COMA** (classical MARL with opponent modeling) — what principled MARL could bring to LLM-MA.
- **AutoGen (Microsoft, 2023)** — reference implementation of role-playing multi-agent.
- **CAMEL (Li et al.)** — role-playing conversational multi-agent framework.
- **Multi-agent debate (Du et al., 2023)** — LLMs arguing improves output quality.

## PhD angles

- **Classical MARL × LLM-MA** — train LLM agents with GRPO/CTDE (Foerster FLAIR fit, HKU Tao Yu fit).
- **Safety of LLM multi-agent collusion / deception** — pairs with §8.
- **Emergent communication in LLM agent teams** — do natural-language protocols reduce or converge?
- **Coordination-efficient LLM-MA** — when is multi-agent worth the token cost?
- **Argumentation-based multi-agent reasoning** — Imperial Toni's tradition applied to LLM agents.

## UK/HK home

- **Oxford FLAIR (Foerster)** — natural cross between §2 and §27.
- **HKU Tao Yu** — multi-agent LLM systems (OpenAgents).
- **Imperial Toni** — multi-agent argumentation.
- **Imperial Lomuscio** — verification of multi-agent systems.
