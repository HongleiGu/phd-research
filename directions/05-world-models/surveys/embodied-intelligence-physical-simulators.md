# A Survey: Learning Embodied Intelligence from Physical Simulators and World Models

- **Authors**: Long et al.
- **Year / Venue**: arXiv 2025
- **arXiv**: 2507.00917

**Why it matters here**: Contrasts physics-based simulators (Isaac, MuJoCo, Habitat) with learned world models. Useful when deciding between "simulator + policy" vs "world-model + policy" research thrust — they're different design points, not alternatives.

## Current State

- **Simulators and world models as complementary infrastructure**: simulators provide controlled high-fidelity training grounds; world models provide internal predictive representations. Modern systems use both.
- **Simulator-model integration** is the practical recipe — train in Isaac/MuJoCo/Habitat with physics ground truth, then distill into a learned world model for deployment (where the simulator isn't available).
- **Sim-to-real remains the core unsolved problem** — the field's central challenge is the gap between training-time physics and deployment-time reality.
- **Active areas**: domain randomization, reality grounding, hybrid physics+ML simulators.

## Taxonomy / Framings

1. **Embodied intelligence** requires three capabilities: perception, reasoning, and acting within physical environments — grounded cognition, not abstract tokens.
2. **External vs. internal**: simulators are external sandboxes; world models are internal predictive machinery. They're interdependent but not interchangeable.
3. **Three pillars**: advanced perception + control mechanisms + grounding reasoning in world interactions.
4. **Generalization through duality**: pair simulators (safe, efficient) with world models (adaptive, scalable) to get robust embodied agents.
5. **Simulator tiers**: classical (MuJoCo analytical physics) → hybrid (Isaac + ML contact models) → fully learned (Cosmos-like).

## Open Challenges

- **Sim-to-real transfer** — the oldest problem in robotics, still not solved; domain randomization + real-world fine-tuning is the working recipe but not principled.
- **Fidelity-speed trade-off** — high-fidelity physics is too slow for real-time control; fast simulators lose accuracy. No clean frontier.
- **World-model scalability** — learning accurate predictive models at realistic dimensionality (hundreds of objects, complex lighting) is both a theory and compute problem.
- **Cross-embodiment generalization** — a policy/world-model trained on one robot morphology rarely transfers to another without re-training (π0 was a proof of concept, not a general solution).
- **Grounding abstract reasoning** — long-horizon task reasoning (symbolic, semantic) doesn't cleanly connect to low-level physical predictions; the two live in different representations.
- **Hybrid architecture design** — no principled framework for combining simulators and world models; most integrations are ad-hoc.
- **Evaluation fragmentation** — embodied-AI benchmarks measure different things (task success, sample efficiency, generalization); not comparable.

## PhD angle

Sim-to-real + fidelity-speed trade-off is the forever problem. PhD-useful angles: **principled domain-randomization theory**, **uncertainty-aware world models** that know when their prediction is unreliable (§19 Bayesian bridge), **cross-embodiment foundation world models** (pairs with §4 VLA).
