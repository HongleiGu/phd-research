# Learn-by-Interact: A Data-Centric Framework for Self-Adaptive Agents in Realistic Environments

- **Authors**: Tianbao Xie, Tao Yu et al. (HKU XLANG)
- **Year / Venue**: ICLR 2025
- **arXiv**: 2501.10893 (verify)

**Why it's a must-read**: Frames agent training as a **data problem, not an RL algorithm problem**. Shows that agents can self-adapt to new environments by **generating their own interaction trajectories** and distilling them — a data-centric alternative to hand-crafted RL rewards.

## Core Idea

- Agents collect their own interaction data via **instruction synthesis + trajectory filtering**.
- Distill successful trajectories back into the agent policy.
- Applies to diverse environments (web, desktop, code) without environment-specific RL setup.

## Why It Matters for §2

- **Alternative to GRPO-style RL** — shows what you can do without reward-based training.
- Bridges agentic training with **synthetic-data generation** — one of the biggest trends in 2025 LLM training.
- Informs the long-running **"when is RL needed vs. when is good data sufficient?"** debate.

## Open questions / PhD angles

- **When does RL beat data-centric training**, and vice versa? Still open.
- **Self-correction loops** — how to filter failures vs. learn from them (pairs with Agentless paper from §12).
- **Environment generalization** — do LLM-synthesized trajectories transfer across environments?
- **Safety of self-generated data** — can agents self-poison via confabulated trajectories?

## Related / companion

- **OSWorld** (NeurIPS 2024) — environment.
- **OpenCUA** (NeurIPS 2025) — large open agent dataset.
- **SWE-RL** (Meta 2025) — contrast: pure RL approach for same kinds of tasks.
