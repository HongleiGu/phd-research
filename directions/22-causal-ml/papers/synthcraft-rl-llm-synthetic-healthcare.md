# SynthCraft: RL + LLM Orchestration for Synthetic Healthcare Data

- **Authors**: Mihaela van der Schaar group (Cambridge CCAIM)
- **Year / Venue**: 2025

**Why it's a must-read**: **Cambridge CCAIM 2025 flagship**. Combines RL-based reasoning engine with LLM orchestration to generate faithful synthetic healthcare data. Illustrates van der Schaar's approach: causal ML + LLMs + clinical application.

## Core Idea

- Healthcare data is scarce and privacy-sensitive; synthetic data is an alternative.
- Classical synthetic-data methods produce statistically-similar but **clinically-implausible** data.
- SynthCraft uses an LLM orchestrator + RL reasoning engine to generate **clinically plausible** synthetic records.
- Applicable for training / evaluation when real patient data is restricted.

## Why It Matters for §22

- **Cambridge CCAIM entry point** — van der Schaar's group, the leading UK AI-for-medicine lab.
- Shows the **clinical-applied causal ML** research style: methods need to survive medical scrutiny.
- Pairs §22 (causal ML) with §9 (LLMs for science/medicine) — van der Schaar spans both.

## Open questions / PhD angles

- **Causal faithfulness of synthetic data** — does counterfactual analysis on synthetic data transfer to real patients?
- **Bias propagation** — synthetic data can entrench biases from training data.
- **Validation without ground truth** — evaluating synthetic medical data is itself hard.
- **Cross-site generalization** — synthetic data trained at Hospital A for use at Hospital B.

## Bridges

- §9 LLMs for science — clinical applications.
- §23 privacy-preserving ML — synthetic data as privacy substitute.
- §8 alignment — synthetic-data-driven bias.

## UK home

- **Cambridge van der Schaar lab** — CCAIM is the flagship; 7 papers at ICLR 2026; actively recruits.
- **AI4Health CDT** (IC + KCL) — adjacent route.

## Related van der Schaar line

- **Synthcity** — synthetic data framework.
- **GANITE** (ICLR 2018) — counterfactual treatment effects.
- **SyncTwin** (NeurIPS 2021) — treatment-effect estimation with digital twins.
