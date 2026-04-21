# Atomic Inference for NLI: Cross-Document Inference as Compositional Causal Reasoning

- **Authors**: Pasquale Minervini group (Edinburgh)
- **Year / Venue**: NAACL 2024 (carried forward into 2025 extensions)

**Why it's a must-read**: **Compositional causal framing** for NLI. Breaks NLI into atomic inferences that can be composed causally. Minervini's signature approach — bridge classical NLP with causal ML lens.

_Note: 2024 rather than 2025/26 but included as Minervini's method paper that 2025 work extends._

## Core Idea

- Multi-hop natural language inference (NLI) is often treated as a black-box classification.
- **Atomic Inference**: decompose NLI into atomic, composable inference steps.
- Compositional causal framing: each atomic step has causal status (does A imply B?) — the whole chain is a causal structure.
- Improves faithfulness of multi-hop NLI reasoning.

## Why It Matters for §22

- **Minervini's NAACL 2024** — foundational for his 2025 SpARE + SAE line.
- Concrete method connecting **classical NLP (NLI) + causal-inference lens**.
- Edinburgh entry point.

## Open questions / PhD angles

- **Scaling** — atomic inference doesn't yet run at frontier scale.
- **Integration with SAE features** (§8) — causal atomic inference over mech-interp features.
- **Cross-domain** — extend from NLI to general multi-step reasoning verification.
- **Causal NLI benchmarks** — resistant-to-memorization causal reasoning tests.

## Bridges

- §1 reasoning — compositional reasoning faithfulness.
- §8 alignment — SAE-based causal atomic inference.
- §14 evaluation — benchmark contribution.

## UK home

- **Edinburgh Minervini** — actively recruits; ELLIS Edinburgh.
- Pairs naturally with Titov (Ferreira reward-hacking line).
