# StateAct: Enhancing LLM Base Agents via Self-prompting and State-tracking

- **Authors**: Nikolai Rozanov, Marek Rei (Imperial College London)
- **Year / Venue**: arXiv 2024, updated 2025
- **arXiv**: 2410.02810

**Why it's a must-read**: **Imperial-flagship agentic-reasoning paper**. Combines self-prompting (reinforcing task goals every step) with chain-of-states (extending CoT to track state info over time). Base-agent improvements of +10% on Alfworld, +30% on Textcraft, +7% on Webshop — all without RL training.

## Core Idea

- **Self-prompting** — at each agent step, re-inject the task goal as a prompt, preventing drift.
- **Chain-of-states** — extends chain-of-thought with explicit tracked state (what have I done, what's left).
- Both are **prompting techniques** — no weights touched, no RL needed.
- Shows that base agent capability has substantial untapped room via better prompting.

## Why It Matters for §2

- **IC entry point** — Rei is the natural supervisor for agentic-NLP at Imperial, and this paper is his flagship agent work.
- **Baseline for RL comparisons** — before doing expensive RL training, you should beat StateAct with prompting.
- Shows that many "agent failures" are actually **prompting failures**, not capability failures.

## Open questions / PhD angles

- **State-tracking + RL** — learn a state-tracking policy with RL instead of prompting.
- **Faithfulness of self-reported state** — does the model's stated state match its internal state? (bridges §8).
- **Scaling to longer horizons** — StateAct tested at tens of steps, not hundreds.
- **Integration with memory systems** (bridges §7) — persistent state across episodes.

## Related / companion

- **Meta-Reasoning Improves Tool Use** (Rei, NAACL 2025) — complementary prompting approach.
- **Fine-tuning with RAG for New Skills** (Rei, ICLR 2026) — RL / fine-tuning contrast.
- **AgentCoMa** (Alazraki + Rei) — compositional benchmark.

## Imperial pipeline

Rei's agentic-reasoning pipeline = StateAct (prompting) + Meta-Reasoning (tool use) + RAG-for-Skills (ICLR 2026 learning-from-retrieval). Strong multi-paper student pipeline, reproducible at smaller scale, suitable for MEng/FYP-to-PhD progression.
