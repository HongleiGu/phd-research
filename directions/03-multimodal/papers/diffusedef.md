# DiffuseDef: Improved Robustness to Adversarial Attacks via Iterative Denoising

- **Authors**: Zhenhao Li, Marek Rei, Lucia Specia (Imperial College LAMA)
- **Year / Venue**: ACL 2025

**Why it's a must-read**: **Imperial LAMA 2025 flagship**. Demonstrates that **diffusion-style iterative denoising** can be repurposed as a **robustness mechanism** for multimodal LMs. Cross-cuts §3 multimodal × §8 alignment/robustness.

## Core Idea

- Adversarial attacks on multimodal inputs (visual perturbations, crafted prompts) bypass standard defenses.
- DiffuseDef uses **iterative denoising** — repeatedly "clean up" the input representation before inference.
- Achieves improved robustness across several attack types **without changing the model weights**.

## Why It Matters for §3

- **Imperial entry point** — Specia + Rei co-supervised; this is the joint flagship.
- Bridges §3 (multimodal) with §8 (alignment/robustness) — Specia is the most active IC supervisor on this cross.
- **Training-free defense** — practically useful and elegant.

## Open questions / PhD angles

- **Cost trade-off** — iterative denoising adds inference cost; can it be amortized?
- **Adaptive attackers** — does this robustness persist when attackers know the defense?
- **Generalization** — which attack classes does it cover, and which bypass?
- **Integration with training-time robustness** (e.g., certified training from §8 Lomuscio).

## Bridges

- §8 alignment (adversarial robustness).
- §20 generative model theory (diffusion as defense mechanism).

## Imperial pipeline

- **Specia + Rei** — the cleanest multimodal supervision route at IC.
- **LAMA Lab** takes FYP/MEng/PhD students regularly.
- Note: Specia is split across IC / Sheffield / Dublin / Epic / Contex.ai — verify availability.
