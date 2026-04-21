# Dynamic Back-Substitution in Bound-Propagation-Based Neural Network Verification

- **Authors**: Alessio Lomuscio group (Imperial SAIL)
- **Year / Venue**: AAAI 2025

**Why it's a must-read**: **Imperial SAIL 2025 flagship** on the formal-verification side of safety. Not SAE / mech interp — this is **provable** safety. Reference paper for anyone considering the verification-of-NNs path at Imperial.

## Core Idea

- Neural network verification via bound propagation is a standard technique for certifying robustness.
- Existing methods (IBP, CROWN, DeepPoly) differ on precision vs. speed.
- Dynamic back-substitution **adaptively** decides when to propagate bounds backward for precision — faster than always-backward, more accurate than never-backward.
- Applicable to robustness certification for classifiers and adjacent guarantees.

## Why It Matters for §8

- **Imperial SAIL entry point** — Lomuscio's lab; co-founder of UKRI CDT in Safe & Trusted AI.
- Represents the **formal verification** flavour of safety — provable, not probabilistic.
- Distinct from (and complementary to) mech-interp / SAE-based safety.

## Open questions / PhD angles

- **Scaling to LLM-sized networks** — current verification doesn't scale to billions of parameters.
- **Verification of reasoning** — can you certify properties of CoT outputs?
- **Probabilistic + formal verification hybrids** — Lomuscio's NeSY 2025 Outstanding Paper goes this route.
- **LLM-safety-specific properties** — beyond adversarial robustness; what else can we formally verify?

## UK supervisor entry

- **Alessio Lomuscio (IC SAIL)** — takes PhDs via UKRI CDT in Safe & Trusted AI (IC + KCL).
- Francesco Leofante (IC) — adjacent, XAI-verification bridge.
- **SAIL lab** plans PhD intake Oct 2026 (subject to funding).

## Related SAIL line

- **Probabilistic Neuro-Symbolic Robustness Verification** (NeSY 2025 Outstanding Paper).
- Certified training for ML systems.
- Robustness to frequency-domain perturbations.
- **Safe Intelligence** spinout — commercial application of SAIL research.
