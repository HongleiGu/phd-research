# Meta-Reasoning Improves Tool Use in Large Language Models

- **Authors**: Marek Rei et al. (Imperial College LAMA)
- **Year / Venue**: NAACL Findings 2025

**Why it's a must-read**: Direct **Imperial flagship paper** in the reasoning + tool-use intersection. Introduces meta-reasoning — having the model reason about _whether and how_ to use tools — and shows improvements on multi-step problem solving. Natural PhD entry point if you want IC supervision.

## Core Idea

- Extend chain-of-thought with an explicit **meta-level**: before each step, reason about what kind of reasoning / tool / retrieval is needed.
- Reduces inappropriate tool use (over-calling, unnecessary retrieval).
- Improves performance on compositional tool-use benchmarks.

## Why It Matters for §1

- Bridges **reasoning** and **agentic tool use** — the two biggest trends in 2025 LLM research.
- **Imperial supervisor entry**: Rei takes FYP + MEng thesis students regularly; this paper is a natural project starting point.
- Pairs well with §2 agentic RL — meta-reasoning as a learned skill, trained with RL.

## Open questions / PhD angles

- **RL-trained meta-reasoning** — learn when to think, when to tool, when to abstain.
- **Meta-reasoning faithfulness** — is the meta-step honest about what the model needs?
- **Compositional generalization** — transfers across tool ecosystems.
- **Integration with process rewards** (§8 bridge) — reward meta-reasoning steps, not just outcomes.

## Bridges

- §2 agentic RL (tool use as an agentic capability).
- §7 agentic RAG (meta-reasoning for when to retrieve).
- §8 alignment (meta-reasoning faithfulness as a safety property).

## Related Imperial pipeline

- **StateAct** (Rei + Rozanov, arXiv 2410.02810) — self-prompting + state-tracking for agents.
- **Fine-tuning with RAG for Improving LLM Learning of New Skills** (Rei, ICLR 2026).
- **AgentCoMa** (Alazraki, Rei) — compositional commonsense + math reasoning benchmark.
