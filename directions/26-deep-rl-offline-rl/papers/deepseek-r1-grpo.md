# DeepSeek-R1 (GRPO lineage) — Deep RL View

- **Authors**: DeepSeek-AI
- **Year / Venue**: arXiv 2501.12948 (Jan 2025); Nature 2025

**Why it's a must-read (from §26 Deep RL angle)**: **Group Relative Policy Optimization (GRPO)** emerged from this paper as the new default policy optimization algorithm for LLM RL. For Deep RL researchers in 2025–2026, understanding GRPO is as essential as PPO was in 2017–2022.

## GRPO vs. PPO

- **PPO**: policy gradient + clipped surrogate + critic model.
- **GRPO**: policy gradient + clipped surrogate + **group-relative advantages** (no critic needed).
- Key: sample multiple completions for the same prompt, use their mean/std as a within-group baseline.
- Advantages: **no critic training**, simpler infrastructure, often better stability.

## Why It Matters for §26

- GRPO is now dominant in LLM RL training; PPO is legacy.
- Understanding GRPO's variance characteristics, exploration behavior, and failure modes is active research.
- Families of derivatives: **DAPO, GSPO, GMPO, Dr.GRPO, Step-GRPO, ProRL** — all 2025.

## Open questions / PhD angles

- **Theoretical analysis of GRPO** — convergence, variance reduction, connection to natural gradient.
- **GRPO for continuous control / classical RL** — does it help in non-LLM settings?
- **Adaptive group size** — how many samples per prompt?
- **GRPO + exploration** — combining with entropy regularization / curiosity.

## Bridges

- §1 reasoning — R1-style training of reasoning.
- §2 agentic RL — GRPO for agent training.
- §27 MARL — GRPO in multi-agent settings.

## Companion reading

- **Training Recipes for Agentic RL** (TechRxiv 2026) — covers GRPO + derivatives systematically.
- **DAPO** — distributed asynchronous GRPO variant.
- **Step-GRPO** — step-level credit assignment extension.
