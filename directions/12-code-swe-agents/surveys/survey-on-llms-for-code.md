# A Survey on Large Language Models for Code

- **Authors**: Juyong Jiang et al.
- **Year / Venue**: arXiv 2024
- **arXiv**: 2311.10372

**Why it matters here**: **ML-research view** of code LLMs — model families, training data, architectures, benchmarks. Complements Hou et al. (ACM TOSEM 2024) which takes the SE-practitioner view.

## Current State (ML View)

- **Model lineage** — code LLMs are derived from general LLMs through fine-tuning; Code Llama / StarCoder / DeepSeek-Coder / Qwen-Coder trace clear genealogies.
- **Training data diversity** — open-source repositories, academic benchmarks, synthetic data (execution-filtered). Heterogeneous training regimes drive downstream behavior differences.
- **Benchmark proliferation** — HumanEval, MBPP, SWE-bench, APPS, LiveCodeBench, MultiPL-E, etc. Fragmentation rather than consensus.
- **Base-model dependency** — performance variations reflect transformer architecture and initialization; code specialization layers onto pretrained foundation.

## Taxonomy / Framings

1. **Publisher-centric organization** — academic vs. industry models reveal resource asymmetries.
2. **Task-specific performance hierarchy** — no single architecture dominates all code tasks.
3. **Fine-tuning vs. prompting trade-off** — parameter updates vs. in-context learning as a spectrum.
4. **Generalist-to-specialist continuum** — general LMs vs. narrow code-specialized models.
5. **Scaling laws** — do code follow general scaling laws or exhibit task-dependent saturation?
6. **Evaluation-vs-capability** gap — models that ace HumanEval can fail on realistic repo-level tasks.

## Open Challenges (ML-research angles)

- **Architectural innovations for code semantics** — syntax-aware attention, control-flow reasoning; current models lack these.
- **Efficient fine-tuning** — parameter-efficient adaptation (LoRA, adapters, prompt tuning) for code is under-compared.
- **Benchmark saturation + adversarial evaluation** — distribution-shifted + adversarial test sets for robustness.
- **Multi-task learning trade-offs** — code-gen + repair + summarization together risks catastrophic forgetting; few principled approaches.
- **Interpretability for code understanding** — mechanistic interpretability for code-specific reasoning patterns is sparse (bridge §8).
- **Compositional generalization** — novel API compositions, library updates; models struggle outside training distribution.
- **Agent-based code workflows** — static LLM inference → iterative reasoning + tool use + env interaction is a systems + ML challenge.

## PhD angles (ML-shaped)

- **Code-specific mechanistic interpretability** — what features / circuits does a code LLM learn? (§8 bridge).
- **Repo-level compositional generalization** — new benchmarks + inductive biases.
- **Diffusion LMs for code** — HKU Kong's DiffuCoder (2025) opens this direction.
- **Agent-framework theory** — when / why do agentic workflows beat static inference for code?
- **Safety / security of code agents** — pairs with §8 for code-specific alignment.
