# §27 Multi-Agent RL / Game Theory — Summary

## What is this direction

Training multiple agents that learn and act together in a shared environment — cooperative, competitive, or mixed-motive. Classical MARL (QMIX, MAPPO, CTDE, self-play) now expanding into LLM-based multi-agent systems (AutoGen, CAMEL, multi-agent debate).

## Hot subdirections (2025–2026)

- **Classical MARL × LLM-MA** — applying GRPO-family / CTDE training to LLM agents (mostly open). FLAIR's SAGEflex is the flagship example.
- **Emergent communication in LLM agent teams** — do natural-language protocols converge, collapse, or exhibit classical emergent-comm phenomena?
- **Safety of multi-agent systems** — collusion, deception, groupthink between LLM agents (bridges §8).
- **Opponent modeling in LLM agents** — LOLA-style extensions for LLM-based competitive settings.
- **Multi-agent for infrastructure** — SAGEflex (power grids), logistics, traffic — ARIA Safeguarded AI funding is pushing this.
- **Coordination efficiency** — when does multi-agent beat single-agent on same compute budget?
- **Self-play for reasoning** — can LLMs improve via multi-agent self-play? (Reflexion-style loops; DeepSeek R1 self-play lineage).
- **Argumentation-based multi-agent reasoning** (Imperial Toni line) — structured deliberation as a multi-agent pattern.
- _Underexplored:_ formal verification of multi-agent LLM systems; mechanism design for LLM agent economies; game-theoretic alignment.

## PhD in this area

- **Strong UK cluster led by Oxford**: Jakob Foerster's FLAIR lab is the **founding-figure-level** MARL group in the UK; Shimon Whiteson (WhiRL) brings classical roots (QMIX, MAVEN, SMAC).
- **HKU Tao Yu** — LLM multi-agent systems (OpenAgents, Learn-by-Interact).
- **Imperial angles**: Toni (argumentation-based multi-agent), Lomuscio (verification of multi-agent), Shanahan (cognitive multi-agent).
- **Edinburgh Albrecht** — MARL algorithms + agent modelling; recently published MARL textbook.
- **CDT routes**: Oxford AIMS CDT is the obvious path (many FLAIR co-supervisions); Edinburgh UKRI CDT adjacent.
- **Thesis shape**: methods contribution (new MARL algorithm or training technique) + empirical validation on standard benchmarks (SMAC, Overcooked, Hanabi, Diplomacy). LLM-MA theses are shifting toward multi-LLM-agent environments.
- **Publication venues**: NeurIPS, ICML, AAMAS, AAAI.

## Recommendation

**Good for PhD, good for research — but location-dependent**. If you want MARL, **Oxford FLAIR is functionally mandatory**. Outside Oxford, MARL depth is thin in the UK; HKU Tao Yu is the LLM-multi-agent alternative.

**Where it shines**: at the **classical-MARL × LLM-MA boundary**. Most LLM-multi-agent work is prompt-engineering; bringing real MARL training (GRPO, CTDE, opponent modelling) to LLM agents is wide open and ripe for PhD-scale contributions.

**Where it struggles**: pure classical MARL (SMAC benchmarks, value decomposition) is getting saturated; most pure-classical theses have diminishing returns. Benchmark-design + LLM-MA integration is where new ground is.

**Verdict**: if agentic RL (§2) is your main draw, §27 is a strong complement — Foerster's lab spans both. If you're more game-theory-inclined, Oxford AIMS CDT + FLAIR is the cleanest path. **Consider §27 + §2 + §8 as a natural triangle**: multi-agent training, embodied in agentic RL, with safety analysis.
