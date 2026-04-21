# From Perception to Cognition: A Survey of Vision-Language Interactive Reasoning in MLLMs

- **Authors**: ?
- **Year / Venue**: arXiv 2025
- **arXiv**: 2509.25373

**Why it matters here**: Frames the next phase of MLLMs as a **cognitive** problem, not just a connectivity problem. Core thesis: _the ability to process pixels does not yet confer the ability to construct a coherent, credible internal world model_. Good thesis-framing reference for anyone thinking about multimodal reasoning PhDs.

## Current State — the Perception/Cognition Gap

- MLLMs exhibit **shallow and incoherent integration** between visual extraction and reasoning — the two layers are trained together but don't cleanly support each other.
- **Perceptual deficit**: even frontier models (Qwen2.5-VL, InternVL 2.5, GPT-4o) misalign fine-grained visual detail with textual instruction. Counting, OCR under rotation, and small-object detection remain brittle.
- **Cognitive deficit**: multi-step reasoning decouples from grounded perception — the model "forgets" what it just saw, which manifests as hallucination and incoherent world models.
- Core problem is not scale of training data but the **absence of a feedback loop** between perceiving and reasoning.

## Taxonomy / Framing

1. **Two-layer model**: Foundational Perception → Higher-order Cognition. The paper argues most work optimizes one at the expense of the other.
2. **Observe-Think-Verify loop** as the unifying solution pattern — dynamic feedback that re-grounds cognitive steps in perceptual evidence.
3. **Low-level enhancements** — better visual representations, token-level alignment, visual-token compression.
4. **High-level reasoning paradigms** — visual-CoT, multimodal reasoning chains, multimodal PRMs (VisualPRM), benchmarks like ViLBench.
5. **Multimodal reward models** — unified reward models that score both perception fidelity and reasoning coherence, enabling self-correction.
6. **Benchmark-driven development** — measurement suites explicitly designed to separate perceptual from cognitive failures.

## Open Challenges

- **Hallucination persists** even with better training data and RLHF-V; the model generates confidently-grounded text even when the image doesn't support it.
- **Reasoning opacity** — intermediate cognitive steps are a black box; hard to debug which stage failed.
- **Verification-loop cost** — observe-think-verify loops are 2–3× more compute than a single forward pass.
- **Cross-modal brittleness** — fine-tuning language reasoning often destabilizes visual alignment you had before (a known trade-off, no clean solution).
- **Benchmark-reality gap** — ViLBench-style benchmarks measure isolated capabilities, not real-world multi-turn interactive reasoning (e.g., a user pointing at an image and refining a query).
- **Knowledge vs. perception entanglement** — when the model gets something wrong, it's unclear whether it failed to see or failed to reason from what it saw.
- **Long-horizon coherence** — multi-turn, multi-image reasoning (e.g., video analysis, document Q&A over many pages) is where current SOTA degrades most.

## Thesis-angles this suggests

- **Multimodal PRMs** as a PhD topic (overlaps §8 alignment): reward models that score perception grounding per-step.
- **Visual-CoT with explicit re-grounding** — not just generate reasoning steps, but mandate that each step references a verifiable visual feature.
- **Perceptual uncertainty quantification** — when the model is unsure about what it saw, abstain rather than confabulate (§19 Bayesian DL bridge).
- **Evaluation of perception vs cognition separately** — build benchmarks that pinpoint which layer failed (§14 evaluation science bridge).
