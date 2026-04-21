# Simulating the Visual World with AI: A Roadmap

- **Authors**: ?
- **Year / Venue**: arXiv 2025
- **arXiv**: 2511.08585

**Why it matters here**: Roadmap-style complement to 2510.16732 (the taxonomy survey). Where the taxonomy paper maps _what exists_, this paper maps _what has to happen next_ for video-foundation models to become genuine world simulators.

## Current State

- Video generation is transitioning **from visually appealing clips to interactive virtual environments** with physical plausibility as a first-class requirement.
- Modern systems conceptualize themselves as **implicit world model + video renderer** — latent dynamics encoded in weights, rendered into pixels on demand.
- Video foundation models are being repurposed to encode **physical laws, interaction dynamics, and agent behavior** — not just aesthetics.
- Primary application targets are **robotics, autonomous driving, interactive gaming** — not just content creation. Sora / Veo / Cosmos / Genie 3 / Muse map to different points on this spectrum.

## Roadmap / Framings

1. **Four-generation progression** toward a world model with intrinsic physical plausibility, multimodal interaction, and multi-scale planning. Each generation adds a capability tier.
2. **World model as latent simulation engine** — coherent visual reasoning, long-term temporal consistency, goal-driven planning, all happening in a latent state space.
3. **Video as observation window** — pixel output is the rendered view of latent dynamics, not the primary representation.
4. **Structured knowledge encoding** — physics, agent-environment coupling, task-oriented behavior encoded systematically (not accidentally, as in current video-gen).
5. **Generational capability axes** — visual quality, temporal coherence, interaction support, planning horizon advance roughly in step.

## Open Challenges

- **Physical plausibility at scale** — long-horizon rollouts without compounding error.
- **Real-time multimodal interaction** — sub-second response in complex environments (current diffusion video is too slow for control).
- **Multi-scale planning** — bridging physics (microseconds) to task-reasoning (minutes) in a single model.
- **Agent-model coupling** — what does world-model "quality" mean when judged through the lens of a downstream agent rather than human perception?
- **Transfer across environments** — policies/world-models trained in one domain don't cleanly transfer without retraining.
- **Evaluation beyond visual fidelity** — FID/LPIPS don't measure planning coherence or physical correctness.
- **Compute efficiency for deployment** — research systems are 1000× slower than needed for robotic control.

## PhD angle

The "evaluation beyond visual fidelity" and "agent-model coupling" angles are **academia-shaped problems** — they require rigor rather than scale. That's the realistic academic entry point into a field otherwise dominated by DeepMind/Wayve/NVIDIA compute.
