# Deep Multi-Agent Reinforcement Learning — Landscape Survey

- **Authors**: (survey area; multiple canonical references)
- **Year / Venue**: JAIR 2022 (selective overview); also see "Cooperative Multi-Agent Reinforcement Learning" (Foerster 2018 PhD thesis)
- **arXiv**: verify specific

**Why it matters here**: Canonical MARL survey — **CTDE (centralized training, decentralized execution)**, QMIX, MAPPO, value decomposition, emergent communication. Foundational for understanding where Jakob Foerster's FLAIR lab sits in the tradition.

## Current State of MARL (up to 2022, with 2023–2026 extensions)

- **CTDE is the dominant training paradigm** — centralized critic with global state during training, decentralized actors at execution. QMIX (ICML 2018), MAPPO, MAVEN lineage.
- **Value decomposition** — how to assign credit in cooperative MARL. IQL → VDN → QMIX → QPLEX progression.
- **Emergent communication** — agents develop language-like protocols when allowed to exchange messages (Foerster's thesis area).
- **Game-theoretic MARL** — general-sum, competitive, mixed-motive games. AlphaStar, CICERO represent frontier capability.

## Core Taxonomy

1. **Cooperative MARL** — shared reward; value decomposition is the core technical challenge.
2. **Competitive MARL** — zero-sum games; self-play (AlphaGo/Zero lineage) is the dominant approach.
3. **Mixed-motive / general-sum** — hardest; agents have both aligned and opposed interests (Diplomacy / CICERO).
4. **Fully / partially observable** — POMDPs amplify credit assignment difficulty.
5. **Emergent communication** — when agents can communicate, language-like protocols emerge.
6. **Opponent modeling** — LOLA (Foerster AAMAS 2018) explicitly accounts for how other agents learn.

## Open Challenges

- **Non-stationarity** — other learning agents make the environment a moving target; standard RL guarantees break.
- **Credit assignment** — in cooperative settings with shared reward, attributing contributions is hard.
- **Scalability** — number of agents + state space explodes; MARL methods rarely tested beyond tens of agents.
- **Exploration** — coordinated exploration in multi-agent settings is undersolved.
- **Transfer + generalization** — policies learned for fixed team sizes / compositions don't generalize.
- **Sim-to-real** for multi-agent settings.
- **Communication** — when / what to communicate under bandwidth constraints.

## 2023–2026 Extensions Worth Knowing

- **LLM-based multi-agent systems** — AutoGen, CAMEL, multi-agent debate. New frontier; classical MARL tools don't all transfer.
- **SAGEflex (FLAIR 2025)** — ARIA-funded MARL for power grids; Foerster's current flagship.
- **Safeguarded Multi-Agent AI** — safety/governance of emergent multi-agent behavior.
- **Emergent communication with LLMs** — natural-language communication between LLM agents.

## PhD angles

- **Agentic-RL × MARL intersection** — multiple LLM agents trained together with MARL algorithms.
- **Safety in multi-agent systems** (bridges §8).
- **Emergent communication in LLM agent teams** — natural language vs. learned protocols.
- **MARL for infrastructure** (SAGEflex-lineage; power grids, logistics).
- **Opponent modeling in LLM agents** — LOLA-style extensions.

## UK/HK home

- **Oxford FLAIR (Foerster)** — the flagship UK MARL lab.
- **Oxford WhiRL (Whiteson)** — classical MARL roots (QMIX).
- **Edinburgh Albrecht** — agent modelling, textbook on MARL (2024).
- **HKU Tao Yu** — LLM-multi-agent systems (OpenAgents line).
