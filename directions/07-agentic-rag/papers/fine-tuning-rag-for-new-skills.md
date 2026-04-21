# Fine-tuning with RAG for Improving LLM Learning of New Skills

- **Authors**: Marek Rei group (Imperial College LAMA)
- **Year / Venue**: ICLR 2026

**Why it's a must-read**: Imperial flagship ICLR 2026 paper on the **retrieval-as-teacher** idea — use RAG at training time to distill new skills into the model, so inference-time retrieval becomes unnecessary. Addresses a key cost concern with persistent agentic RAG.

## Core Idea

- Inference-time RAG is **expensive** and creates deployment dependencies.
- Instead: use RAG **during fine-tuning** — let the model look up examples, then distill the retrieved-context knowledge into weights.
- At inference, the model can use new skills **without retrieval** — cheaper, self-contained.

## Why It Matters for §7

- **Imperial supervisor entry** — Rei + LAMA lab; direct PhD-pipeline paper.
- Addresses the central practical tension: RAG's flexibility vs. its cost.
- Bridges §7 (agentic RAG) with §13 (knowledge editing / continual learning) and §6 (efficient architectures).
- **ICLR 2026** — top venue, recent signal.

## Open questions / PhD angles

- **Selective distillation** — which retrieved knowledge is worth distilling vs. keeping as RAG?
- **Catastrophic forgetting** — does RAG-distilled knowledge overwrite other skills?
- **Faithfulness** — does distilled knowledge stay accurate post-training?
- **Incremental updating** — can you distill new knowledge into an already-deployed model?

## Imperial pipeline

- **StateAct** — prompting-based agentic reasoning.
- **Meta-Reasoning Improves Tool Use** — tool-use reasoning.
- **Fine-tuning with RAG** (this one) — RAG × training.
- Rei's group offers a multi-paper PhD pipeline; StateAct/MetaReasoning are good MEng starting points.

## Bridges

- §13 knowledge editing — distilled RAG is a form of model update.
- §6 efficient architectures — reducing inference-time RAG cost.
- §2 agentic RL — RAG-trained agents that don't need retrieval at deployment.
