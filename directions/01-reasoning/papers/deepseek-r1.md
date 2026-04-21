# DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning

- **Authors**: DeepSeek-AI (Guo, Yang, Zhang, et al.)
- **Year / Venue**: Nature 2025 (also arXiv 2501.12948, Jan 2025)
- **arXiv**: 2501.12948

**Why it's a must-read**: The paper that legitimized **pure outcome-reward RL for reasoning** — showed that GRPO with rule-based rewards alone (no process-reward model, no SFT on CoT) can induce long-CoT reasoning, reflection, and self-verification behaviors from a base model. Reshaped the field in 2025.

## Core Claim

- DeepSeek-R1-Zero: outcome-reward RL from base model produces emergent long CoT, "aha moments", self-reflection.
- DeepSeek-R1: SFT cold start + multi-stage RL gives frontier reasoning performance.
- Distillation to smaller models (1.5B–70B) transfers reasoning capabilities — the large RL model isn't strictly necessary at deployment.

## Why It Matters for §1

- **Decisively shifted the field** from process-reward-model (PRM) to outcome-reward-RL for reasoning training.
- Opened the door for the 2025 explosion of "R1-style" training recipes in agentic RL, code, math, science.
- DeepSeek-R1 is the reference point every reasoning paper now cites.

## Open questions / PhD angles it suggests

- When does **process reward** actually add value over outcome reward? (mostly open).
- How much of the "reasoning" is genuine vs. verbose pattern-matching? (see Yannakoudakis BlackboxNLP 2025, Anthropic faithfulness work).
- Distillation of reasoning: what transfers, what doesn't? Efficient reasoning models.
- **Adversarial robustness** of R1-style CoT — RACE attacks (2504.17704) exploit exactly this.
