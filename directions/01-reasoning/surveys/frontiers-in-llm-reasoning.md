# A Survey of Frontiers in LLM Reasoning

- **Authors**: ?
- **Year / Venue**: arXiv 2025
- **arXiv**: 2504.09037

**Why it matters here**: Broad overview of open frontiers — latent reasoning, non-verifiable domains, process vs outcome rewards. Good for thesis-framing breadth.

## Current State:

Two dominant regimes, now converging: 
- Inference Scaling -> structured search, verifier-guided selection and tool/retrival augmentation
Architecture moving up the ladder:
- Standalone LLMs as default, but single-agent systems now routinely add verifiers, retrival and tool use. + Multi-agent systems
Verifiers are a first-class research object

## Emerging Trends the Authors Highlight

1. **Shift from inference scaling to learning-to-reason.** DeepSeek-R1 showed you can bake in long, reflective reasoning through training rather than paying for it every call at inference.
2. **From standalone models to agentic workflows.** Reasoning is increasingly a property of compound systems, not a single forward pass.
3. **Inference- and cost-aware training.** Methods that jointly optimize training policy _and_ the inference-time compute budget, rather than treating them as separate problems (Balashankar, Chow, Damani, Yue et al.).
4. **Agent–human regimes and automated workflow design** — learning _how_ to structure the reasoning system itself, not just the model inside it.
5. **Domain-specific reasoners.** Mathematical reasoning and code generation are the most mature; tabular reasoning and game/strategic reasoning are highlighted as the next frontiers where dedicated methods pay off.

## Open Challenges / Future Research Directions

- **Evaluation.** Benchmarks are saturating, leak into training data, and mostly measure final-answer accuracy rather than the quality of the reasoning trace itself. Better process-level and contamination-resistant evaluation is called out as a core bottleneck.
- **Understanding reasoning.** The authors separate this into formal analysis (what can these systems provably do?) and empirical analysis (studies like Sprague et al. and Dutta et al. probing where CoT actually helps vs. where it's cargo-culted) — both are underdeveloped relative to capability papers.
- **Data quality and trajectory scarcity.** High-quality step-level annotations are expensive; MCTS-based auto-labeling overfits to the sampling policy, while human labels don't scale. A durable recipe for diverse, verifiable trajectories at scale is still missing.
- **Reward hacking and verifier reliability.** Verifier-guided pipelines are vulnerable to the reasoner exploiting loopholes, and false positives get worse as inference compute scales up (Stroebl et al.).
- **Over-refinement.** Generator-critic-refiner loops can degrade performance through excessive iteration — when to stop is an open question.
- **Coordination and communication in multi-agent systems.** Centralized vs. decentralized protocols, failure modes, and principled ways to reach consensus rather than majority-vote heuristics.
- **Generalizing beyond math and code.** Extending reliable reasoning to tabular, scientific, financial, and game-theoretic domains where verification signals are weaker or more ambiguous.