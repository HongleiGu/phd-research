# What Features in Prompts Jailbreak LLMs? Investigating the Mechanisms Behind Attacks

- **Authors**: Daniel Kirch, Felix Weisser, Angus Field, Helen Yannakoudakis, Stephen Casper (King's College London + MIT)
- **Year / Venue**: BlackboxNLP Workshop at EMNLP 2025
- **arXiv**: 2411.03343

**Why it's a must-read**: **KCL × MIT mech-interp jailbreak paper**. Builds a dataset of 10,800 jailbreak attempts across 35 attack methods and probes LLM latent representations for jailbreak-success features. Directly useful mechanistic safety research — with Stephen Casper (MIT, Alignment Science community) as a co-author.

## Core Findings

- **Dataset**: 10,800 jailbreak attempts, 35 attack methods — resource contribution.
- Train **linear and non-linear probes** on LLM latent reps to classify jailbreak success from prompt features.
- Probes achieve high in-distribution accuracy.
- **Generalization to unseen attack methods is weak** — probes don't transfer across attack families.

## Why It Matters for §8

- **KCL entry point** — Helen Yannakoudakis; pairs with IC's SAIL (Lomuscio) and Oxford OATML for full UK safety-cluster coverage.
- Empirical claim: **simple linear probes see jailbreak success, but don't generalize** — this constrains defense design.
- Connection to **MIT Alignment Science community** (Casper is alumni of Anthropic Alignment Science).
- Links mechanistic interpretation with concrete safety failures.

## Open questions / PhD angles

- **Cross-attack generalization** — what feature representation would generalize?
- **SAE-based jailbreak detection** — probes are linear/non-linear but not SAE; a natural extension.
- **Causal vs. correlational jailbreak features** — are these features _causing_ jailbreak success? (bridges §22).
- **Defense design** — can probe features be used as inference-time classifiers?
- **Reasoning-model jailbreaks** (RACE-style) — do these probes work on R1-style CoT models?

## Bridges

- §1 reasoning (R1-style CoT as attack surface).
- §22 causal ML (causal attribution of jailbreak success).
- §14 evaluation (benchmark contribution).

## UK supervisor

- **Helen Yannakoudakis (KCL)** — actively recruits; links KCL into the mech-interp / safety picture.
- Yulan He also KCL — broader group.
