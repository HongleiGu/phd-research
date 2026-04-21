# Large Language Models for Software Engineering: A Systematic Literature Review

- **Authors**: Xinyi Hou, Yanjie Zhao, Yue Liu, Zhou Yang, Kailong Wang, Li Li, Xiapu Luo, David Lo, John Grundy, Haoyu Wang
- **Year / Venue**: ACM TOSEM 2024
- **arXiv**: 2308.10620

**Why it matters here**: **Systematic, citation-heavy SE-focused survey** — 395 papers analyzed (Jan 2017–Jan 2024). Important counterpoint to ML-focused code surveys: this is written from the _software-engineering_ perspective (what tasks, what evaluation, what deployment).

## Current State

- **Broad empirical coverage** — 395 papers across 7 years document how LLMs have transformed SE tasks.
- **Practitioner tuning focus** — most cited work concentrates on optimizing and evaluating LLM performance on specific SE tasks, not on foundational deployment research.
- **Selective domain applicability** — the survey identifies _specific_ SE tasks where LLMs succeed, rather than claiming universal utility.
- **Early-stage understanding** — authors explicitly note that comprehensive understanding of LLM application/effects/limitations on SE is still nascent.

## Taxonomy / SE Phases Covered

1. **Model characterization** (RQ1) — categorizes LLMs by distinctive features + SE use case.
2. **Data-centric methodology** (RQ2) — dataset collection, preprocessing, application; well-curated datasets are critical infrastructure.
3. **Optimization strategies** (RQ3) — phase-specific tuning (prompting, fine-tuning, RL).
4. **End-to-end pipeline** — spans requirements → design → coding → testing → maintenance.
5. **Task-to-method mapping** — specific evaluation methodologies and datasets per task.
6. **Artifact transparency** — public repository for reproducibility.

## Open Challenges

- **Evaluation standardization** — no unified benchmarks across SE tasks; comparability of papers is weak.
- **Hallucination in code generation** — LLMs produce plausible-but-incorrect code, especially in specialized domains; no mature detection.
- **Deployment reality gap** — production-scale LLM-for-SE integration remains rare; research code ≠ industrial code.
- **Dataset curation bottleneck** — labor-intensive data preparation is the blocker for specialized SE LLMs.
- **Domain specificity** — no universal LLM-for-SE; costly fine-tuning needed per language/framework.
- **Methodological rigor** — 7-year meta-analysis reveals inconsistent evaluation protocols.
- **Rapid obsolescence** — "state-of-the-art" framing ages fast; survey findings need continual refresh.

## PhD angles

- **Evaluation frameworks for code LLMs** beyond functional correctness — security, maintainability, style.
- **Hallucination detection in code** — pairs with §8 mech-interp + §42 XAI.
- **Specialized-domain SE** (legacy code, embedded, critical systems) where generic LLMs underperform.
- **SE-integrated safety** — deployment-aware LLM safety for code agents (combines §8 + §12).

_Caveat:_ as of 2026, code is one of the most industry-dominated AI directions (Anthropic Claude Code, Cursor, Cognition Devin, GitHub Copilot, Replit). Academic PhD viability depends on picking a niche industry isn't already servicing.
