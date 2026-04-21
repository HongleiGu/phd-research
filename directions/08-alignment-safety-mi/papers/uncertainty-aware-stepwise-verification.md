# Uncertainty-Aware Step-wise Verification with Generative Reward Models

- **Authors**: Lukas Aichberger et al. (Oxford OATML)
- **Year / Venue**: 2025 (arXiv, verify exact ID)

**Why it's a must-read**: **OATML 2025 flagship** on process reward reliability. Combines OATML's Bayesian / uncertainty strength with the process-reward-model (PRM) question that's central to §1 reasoning. Directly addresses the "verifiers drift and hallucinate" challenge.

## Core Idea

- Process reward models (PRMs) score intermediate reasoning steps to guide search / selection.
- **Problem**: PRMs themselves make mistakes — they can be over-confident on incorrect steps.
- **Solution**: make PRMs uncertainty-aware — they report both a score and a confidence.
- **Verification** can then use uncertainty to abstain or defer rather than trust a confident-wrong PRM.

## Why It Matters for §8

- Addresses a **critical practical problem** — PRM reliability for any RL-training pipeline using them.
- **OATML signature move**: combining uncertainty quantification with a hot capability area.
- **Oxford supervisor entry** — Gal is an AISI advisor; this line is actively growing.

## Open questions / PhD angles

- **Scaling to frontier** — uncertainty-aware PRMs at GPT-4 scale are under-studied.
- **Calibration under distribution shift** — reasoning tasks evolve; PRM uncertainty must adapt.
- **Uncertainty as reward signal** — can uncertainty itself be trained to detect reward hacking?
- **Integration with causal attribution** — combine with Ferreira et al. ICML 2025 Outstanding Paper line.

## UK home

- **Oxford OATML (Yarin Gal)** — Turing AI Fellow + AISI advisor.
- Pairs with §19 Bayesian DL focus (OATML is Bayesian-heavy).

## Bridges

- §1 reasoning — PRM design for reasoning.
- §19 Bayesian DL — uncertainty quantification methodology.
- §22 causal ML — causal reliability of reward models.

## Related OATML line

- **Semantic Entropy** (Kuhn, Nature 2024) — uncertainty for hallucination.
- **Memo** (NeurIPS 2025 Spotlight) — memory-efficient embodied RL.
- **Open-weight risks** editorial with Stephen Casper (Nature 2024–2025).
