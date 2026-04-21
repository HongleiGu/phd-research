# Training Recipes for Agentic Reinforcement Learning in LLMs: A Survey

- **Authors**: Ching Chang et al.
- **Year / Venue**: TechRxiv 2026 (also ACL 2026 submission)
- **DOI**: 10.36227/techrxiv.176972131.13438500/v1
- **Code/resources**: [github.com/blacksnail789521/Agentic-RL-Training-Recipes](https://github.com/blacksnail789521/Agentic-RL-Training-Recipes)

**Why it matters here**: Practitioner-oriented complement to Zhang et al.'s landscape survey — concrete recipes for GRPO-family training, multi-turn rollouts, and infrastructure choices. Reads as the "how do you actually train these things" companion.

## Current State

- The field has converged on a **four-layer stack**: training schemes (algorithms) → training infrastructure (systems) → training environments (tasks) → benchmarks (evaluation). Recipes are rarely portable across layers.
- **GRPO + derivatives** are the default optimizer. PPO is losing share. DPO-lineage methods are preferred only when a static preference dataset is available (classic RLHF, not agentic).
- **Trajectory curation is a bottleneck** — rejection sampling, ReST-style iterative filtering, and tree-structured credit assignment (VinePPO) matter more than the optimizer once data is noisy.
- **FP8/FP4 training is production-ready** but introduces training-inference numerical mismatch that can collapse entropy; this is now a named failure mode.

## Taxonomy the Authors Use

1. **Rollout & Data Strategy** — ReST, rejection sampling, group sampling (GRPO's G), tree rollouts, failure-trajectory mining. The "what data do you train on" decision dominates outcomes.
2. **Feedback & Credit Assignment** — outcome-only vs. process rewards (PRMs), VinePPO-style per-step value estimation, LLM-as-judge for trajectory critique, Shortest-Path Reward Estimation.
3. **Policy Optimization** — PPO as stability baseline; GRPO / DAPO / GSPO / Dr.GRPO for critic-free group-relative updates; adaptive stability tricks (clip range, KL scheduling) to survive long rollouts.
4. **Training-Time Memory** — Self-RAG-style reflection tokens, memory-manager agents, persistent state across episodes.
5. **Infrastructure** — actor-learner architectures (synchronous vs. IMPALA/V-trace async), low-precision training, training-inference consistency correction.
6. **Environments & Benchmarks** — single-domain gyms (WebArena, OSWorld) vs. multi-domain unified interfaces; certification benchmarks (MMLU, SWE-bench, math) for release gating.

## Open Challenges / Practical Pain Points

- **Credit-assignment fidelity under long horizons** — outcome-only rewards are noisy at 50+ tool-call depth; process rewards need their own training data and can be gamed.
- **Reward-model drift** during long online training — the evaluator you trained against is not the evaluator you end up with.
- **Rollout-generation throughput** is the practical cost bottleneck — agentic multi-turn rollouts don't parallelize like single-shot generation; async frameworks (ASearcher, AReaL, AgentRL) help but complicate debugging.
- **Training-inference numerical mismatch** — low-precision training changes the policy at decode time enough to collapse entropy if not corrected.
- **Stability under GRPO at scale** — group-relative advantages have poorly understood variance in long-horizon settings; failure-to-train incidents remain common.
- **Environment fidelity gap** — gyms (WebArena, OSWorld) don't match deployment environments; policies overfit to benchmark peculiarities.
- **Benchmarking portability** — certification benchmarks (SWE-bench, MMLU) measure isolated skills, not end-to-end agentic capability; no standard measures long-horizon reliability.

## Practical take

A good reading order: this paper for _how_ to train, Zhang et al. (2509.02547) for _what_ to train. Treat the four-layer stack as a decision checklist when scoping any agentic-RL PhD project — most failures happen at the data/environment layers, not the optimizer.
