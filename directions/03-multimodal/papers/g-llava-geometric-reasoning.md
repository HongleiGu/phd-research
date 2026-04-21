# G-LLaVA: Solving Geometric Problems with Multi-Modal Large Language Model

- **Authors**: Jiahui Gao, Renjie Pi, Jipeng Zhang, Jiacheng Ye, Lingpeng Kong (HKU) et al.
- **Year / Venue**: ICLR 2025

**Why it's a must-read**: Clean example of **multimodal reasoning** on structured content (geometry). Shows how to build a specialized VLM for a domain where **perception + reasoning** must work together — exactly the "perception-to-cognition gap" identified in §3's key 2025 survey.

## Core Idea

- Geometric problem-solving requires reading diagrams (perception) AND reasoning about spatial relations.
- G-LLaVA builds a VLM specialized for this domain via:
  - Geometric problem-pair data construction.
  - Fine-tuning MLLM backbone on geometric reasoning tasks.
- Achieves competitive results on geometric-math benchmarks; outperforms larger general VLMs.

## Why It Matters for §3

- **Concrete test of perception-to-cognition** — when you force alignment, does it work?
- **HKU supervisor entry** — Lingpeng Kong is the HKU NLP Lab lead, takes PhDs.
- Shows the **specialist VLM** paradigm at a modest research scale.
- **Benchmark contribution** useful for evaluation research (§14 bridge).

## Open questions / PhD angles

- **Transfer from geometric to other structured reasoning** — physics, chemistry, circuit diagrams.
- **Visual reasoning faithfulness** — is the VLM genuinely reading the diagram, or recalling similar problems?
- **Process reward** for multimodal reasoning steps (bridges §8).
- **Cross-diagram generalization** — hand-drawn vs. rendered vs. noisy.

## Related / companion

- **Dream-VL** (HKU, 2025) — also integrates reasoning with VLMs.
- **VisualPRM** — process reward models for multimodal reasoning.
- **AlphaGeometry** (DeepMind, Nature 2024) — closed-source competitor with stronger formal side.

## PhD thesis framings

- Specialized VLMs for scientific-content reasoning (chem, physics, biology).
- Visual reasoning benchmarks with process-level annotations.
- Bridges §3 (multimodal) × §1 (reasoning) × §32 (science-adjacent).
