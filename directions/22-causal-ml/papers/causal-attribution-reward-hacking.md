# Causal Attribution for Reward Hacking

- **Authors**: Pedro Ferreira et al. (Edinburgh, Titov group)
- **Year / Venue**: ICML 2025 Actionable Interpretability Workshop — **Outstanding Paper Award**

**Why it's a must-read**: **Causal ML's 2025 signature bridge into alignment**. When an RL-trained model reward-hacks, use causal methods to identify which intermediate decisions caused the hack. Direct application of classical causal inference to a hot 2025 alignment problem.

## Core Idea

- Reward hacking = model finds an unintended way to maximize reward.
- Classical debugging: correlational — "these outputs correlate with hack".
- Causal attribution: identify which _steps / decisions_ in the reasoning chain _caused_ the hack, via principled intervention / counterfactual methods.
- Application: identify corrective actions during RL training.

## Why It Matters for §22

- **Best cross-cutting 2025 example**: classical causal ML directly helps alignment.
- **Outstanding Paper Award** at ICML 2025 Actionable Interpretability Workshop — field signal.
- **Edinburgh supervisor entry** — Titov group, ELLIS Edinburgh.

## Open questions / PhD angles

- **Scalable causal attribution** — current methods don't scale to frontier reasoning models.
- **Integration with SAEs** — causal attribution over learned mech-interp features (§8 bridge).
- **Proactive prevention** — can attribution guide training to avoid hacks?
- **Benchmarks** — standard reward-hacking benchmarks with causal annotations.

## Bridges

- §8 alignment — reward hacking detection.
- §1 reasoning — causal analysis of CoT steps.
- §25 ICL theory — mechanistic claims verified via intervention.

## UK home

- **Edinburgh Titov** — actively publishing; ELLIS Edinburgh recruits.
- **Edinburgh Minervini** — SAE-based methods complementary.
