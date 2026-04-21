# Beyond Autoregression: Discrete Diffusion for Complex Reasoning and Planning

- **Authors**: Lingpeng Kong group (HKU NLP Lab)
- **Year / Venue**: ICLR 2025

**Why it's a must-read**: **Systematic study** of when discrete diffusion beats autoregressive LMs on reasoning + planning tasks. Moves the field past "can diffusion LMs work?" to "when should we prefer them?"

## Core Idea

- Discrete diffusion LMs produce outputs non-causally — they can revise earlier tokens given later context.
- **For complex reasoning + planning**, this non-causality is advantageous: the model can plan, revise, and correct earlier decisions in light of later constraints.
- Empirical study across reasoning + planning benchmarks shows discrete diffusion ≥ AR in many settings.

## Why It Matters for §20

- **Thesis-defining paper** — makes the case for diffusion LMs as a distinct research direction.
- Complements **Diffusion of Thoughts** (NeurIPS 2024) — same group, earlier paper.
- **HKU Kong supervisor entry**.

## Open questions / PhD angles

- **Mechanistic account** — why exactly does non-causal revision help reasoning?
- **Hybrid AR + diffusion** — when to use which; most natural frontier.
- **Scaling** — do these advantages persist at frontier scale?
- **Planning-specific diffusion LMs** — structured planning tasks where revision is essential.

## Bridges

- §1 reasoning — non-causal reasoning architecture.
- §4 VLA — planning via diffusion (Dream-VLA extension).
- §2 agentic RL — planning in agentic contexts.
