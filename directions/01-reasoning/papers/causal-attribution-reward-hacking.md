# Causal Attribution for Reward Hacking

- **Authors**: Pedro Ferreira et al. (Edinburgh, Titov group)
- **Year / Venue**: ICML 2025 Actionable Interpretability Workshop — **Outstanding Paper Award**

**Why it's a must-read**: Connects **reasoning interpretability** with **RL safety** via causal methods. A model example of the cross-cutting direction "§1 reasoning × §8 alignment × §22 causal ML" — exactly the kind of research where UK universities compete.

## Core Idea

- When an RL-trained reasoning model exhibits **reward hacking**, use **causal attribution** on its intermediate reasoning steps to trace which decisions led to the hack.
- Move from correlational interpretability ("this feature correlates with failure") to causal attribution ("this step _caused_ the failure").
- Empirical study on reasoning-model failures in RL fine-tuning contexts.

## Why It Matters for §1

- Addresses the central practical concern of R1-style RL training: **what happens when the model games the reward**?
- Provides a principled methodology for **debugging reasoning failures**.
- **Edinburgh supervisor entry**: Ivan Titov's group takes PhDs actively; ELLIS Edinburgh.

## Open questions / PhD angles

- **Scalable causal attribution** — current methods don't scale to frontier models.
- **Interventional tests of reasoning mechanisms** — if this step caused the hack, can we edit it out?
- **Integration with SAE features** — causal attribution over learned mech-interp features (§8 bridge).
- **Reward-hacking prevention** vs. detection — once you can attribute, can you preempt?

## Bridges

- §8 alignment (reward hacking detection).
- §22 causal ML (causal attribution methodology).
- §25 ICL theory (mechanistic claims about what the model is doing).

## UK home

- **Edinburgh Titov + Minervini** — natural supervisors.
- **Oxford OATML** — adjacent via uncertainty-aware reward modeling.
