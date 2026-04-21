# SpARE: SAE-based Representation Engineering for Knowledge Selection

- **Authors**: Pasquale Minervini group (Edinburgh / Miniml.AI)
- **Year / Venue**: NAACL 2025

**Why it's a must-read**: Bridges **§7 agentic RAG** with **§8 mech interp**. Uses **SAE features** to identify and control which retrieved knowledge the model actually uses during generation. Clean cross-cutting paper showing how mech interp enables better RAG.

## Core Idea

- RAG retrieves multiple passages; the model doesn't use all of them equally.
- SpARE uses **sparse autoencoders** to identify the features that activate on retrieved vs. parametric knowledge.
- By **steering** these features at inference time, you control how much the model relies on retrieved context vs. its own weights.

## Why It Matters for §7

- **Mechanistic view of RAG behavior** — moves beyond black-box retrieval → answer evaluation.
- **Controllable knowledge selection** — fine-grained control over hallucination-vs-faithfulness trade-off.
- **Edinburgh supervisor entry** — Minervini is active, ELLIS Edinburgh, Miniml.AI co-founder.

## Open questions / PhD angles

- **Scaling SAE-based control to frontier models**.
- **Process rewards based on SAE features** — reward generation that uses retrieved knowledge faithfully.
- **Adversarial robustness** — can attackers manipulate retrieved knowledge via feature-level attacks?
- **Multi-document reasoning** — extending to compositional knowledge integration.

## Bridges

- §8 alignment / mech interp — SAE-based control is the common primitive.
- §13 knowledge editing — SAE features as the editing lever.
- §22 causal ML — causal identification of knowledge-selection features.

## Edinburgh pipeline

- **SpARE** (this one, NAACL 2025).
- **Atomic Inference for NLI** (Minervini, 2024).
- **MMLU-Redux** — benchmark work on faithfulness.
- Minervini + Titov + Lapata form Edinburgh NLP core — ELLIS Edinburgh.
