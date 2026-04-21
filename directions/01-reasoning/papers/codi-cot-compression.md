# CODI: Compressing Chain-of-Thought into Continuous Space via Self-Distillation

- **Authors**: Yulan He group (KCL NLP)
- **Year / Venue**: EMNLP 2025 — **Best Research Paper Award**
- **Recognition**: RAi UK AI & Robotics Awards 2026 — Best Research Paper

**Why it's a must-read**: Addresses the **"reasoning is too expensive"** problem head-on. Shows you can compress chain-of-thought reasoning into continuous latent representations via self-distillation — retaining reasoning quality at a fraction of the token cost.

## Core Idea

- Train the model to reason in a **continuous latent space** (Coconut-style) rather than externalizing every reasoning step as tokens.
- **Self-distillation** — teacher produces token-level CoT, student learns compressed continuous reasoning that matches.
- Retains reasoning quality while reducing inference cost.

## Why It Matters for §1

- Directly addresses the **overthinking / cost** problem identified in 2025 reasoning surveys (_Reasoning on a Budget_, 2507.02076).
- Part of the growing "**latent reasoning**" line — reasoning in internal representations rather than visible tokens.
- Best Research Paper at EMNLP 2025 — field-level signal that latent-reasoning is the next frontier.
- **KCL is UK-relevant**: Yulan He actively recruits; AI4Health CDT overlap.

## Open questions / PhD angles

- **Latent vs. visible CoT trade-offs** — visibility loss (CoT monitorability) vs. compute savings.
- **Safety implications** — latent CoT is harder for human / guard-model oversight; bridges §8.
- **Latent reasoning for agents** — compressed planning / tool-use trajectories.
- **Faithfulness of compressed reasoning** — does it represent what the full CoT "would have said"?

## Bridges

- §8 alignment (CoT monitorability trade-off).
- §6 efficient architectures (inference cost reduction).
- §25 ICL theory (latent-space reasoning mechanisms).
