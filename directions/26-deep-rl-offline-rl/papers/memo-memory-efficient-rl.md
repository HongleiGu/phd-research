# Memo: Training Memory-Efficient Embodied Agents with Reinforcement Learning

- **Authors**: Yarin Gal group (Oxford OATML)
- **Year / Venue**: NeurIPS 2025 **Spotlight**

**Why it's a must-read**: OATML 2025 flagship on **memory efficiency during RL training** — a classical-RL systems problem made urgent by long-horizon LLM-agent training.

## Core Idea

- Long-horizon RL training has exploding memory due to recurrent state + long rollouts.
- Memo introduces techniques to **compress / retain only critical state** during training.
- Scales RL to longer horizons than previously feasible.

## Why It Matters for §26

- Addresses a **deep RL bottleneck** (long-horizon training) with novel techniques.
- **NeurIPS 2025 Spotlight** (top 3%).
- **Oxford OATML** — Bayesian RL flavour; cross-cuts §19.

## Open questions / PhD angles

- **Memory-vs-accuracy trade-offs** — what's lost by compressing training trajectories?
- **Low-precision training × long horizon** — where the practical pain is.
- **Uncertainty-aware memory compression** — which state points to compress? (§19 bridge).
- **Memory efficiency for MARL** — same problem × N agents.

## Bridges

- §19 Bayesian DL — Gal is Bayesian-heavy; uncertainty guides compression.
- §2 agentic RL — most important application.
- §27 MARL — multi-agent extensions.

## UK home

- **Oxford OATML (Yarin Gal)** — AIMS CDT, actively recruiting.
