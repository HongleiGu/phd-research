# Memo: Training Memory-Efficient Embodied Agents with Reinforcement Learning

- **Authors**: Yarin Gal group (Oxford OATML)
- **Year / Venue**: NeurIPS 2025 — **Spotlight**

**Why it's a must-read**: **OATML's 2025 flagship agentic-RL paper**. Addresses a critical bottleneck — **memory cost during RL training of embodied LLM agents**. Practical breakthrough on training-infrastructure side of agentic RL.

## Core Idea

- During RL training of embodied agents, **memory footprint explodes** due to long rollouts + recurrent state.
- Memo introduces memory-efficient training mechanisms that scale RL training to **much longer horizons** without blowing up GPU memory.
- Empirical: trains agents on longer trajectories than previously feasible, with measurable performance gains.

## Why It Matters for §2

- **Infrastructure bottleneck paper** — fits the "Training Recipes for Agentic RL" survey focus.
- Addresses the **long-horizon credit-assignment** problem from the systems side.
- **Oxford OATML entry point** — Gal's group combines Bayesian/uncertainty expertise with embodied RL. Unusual combination.
- NeurIPS 2025 Spotlight — top 3% of accepted papers.

## Open questions / PhD angles

- **Memory vs. accuracy trade-offs** — what do you lose by truncating / compressing the training trace?
- **Integration with training-inference mismatch** — low-precision training (FP8/FP4) × long-horizon RL is where the pain is.
- **Memory-efficient multi-agent RL** — same problem compounds with N agents.
- **Uncertainty-aware memory** — which trace points are worth remembering? (bridges §19).

## UK supervisor entry

- **Yarin Gal** (OATML) — Turing AI Fellow, AISI advisor, actively recruits.
- **Oxford AIMS CDT** is the typical route.
- Pairs with Bayesian-DL focus (§19) since OATML is Bayesian-heavy.

## Related OATML 2025 line

- **Uncertainty-Aware Step-wise Verification** (Aichberger et al. 2025) — reward model reliability.
- **Open-weight risks editorial** (Gal + Casper, Nature 2024–2025).
- **TextCAVs** — concept activation vectors for VLMs.
