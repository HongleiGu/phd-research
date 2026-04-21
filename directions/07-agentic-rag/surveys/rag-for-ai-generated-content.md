# Retrieval-Augmented Generation for AI-Generated Content: A Survey

- **Authors**: Zhao, Zhang, Yu, Wang, Geng, Fu, Yang, Zhang, Jiang, Cui
- **Year / Venue**: Data Science and Engineering (Springer), Jan 2026 (arXiv 2402.19473, v4)
- **arXiv**: 2402.19473
- **Repo**: [github.com/hymie122/RAG-Survey](https://github.com/hymie122/RAG-Survey)

**Why it matters here**: Broadens RAG beyond text. Where 2501.09136 covers agentic-RAG workflows, this paper covers **what you retrieve for** — code, image, video, 3D, molecular content. The modality axis.

## Current State

- **RAG has moved well beyond text**: code generation (retrieve similar code/API), image synthesis (retrieve visual references, style anchors), video production, 3D content, molecular generation.
- **The addressable problems are consistent across modalities**: knowledge staleness, long-tail data, data leakage/memorization, training + inference cost.
- **Retrieval as robustness mechanism** — retrieved context gives higher accuracy and better robustness even in generative tasks where "correctness" isn't well-defined.
- **Cross-modal retrieval patterns** share abstractions — the retriever-augments-generator template generalizes, even when modalities differ.

## Taxonomy (Retriever-Generator Augmentation)

1. **Foundational classification** — categorize by _how_ the retriever augments the generator (not by modality or domain).
2. **Pre-generation retrieval** — retrieve first, condition generation on retrieved context.
3. **In-context augmentation** — interleave retrieval steps during generation (agentic-RAG overlaps here).
4. **Post-hoc refinement** — generate first, retrieve to critique/refine.
5. **Modality-aligned retrieval** — text-to-code, text-to-image, text-to-video, molecular-similarity retrieval.
6. **Engineering enhancement methods** — query rewriting, re-ranking, chunking, indexing optimizations apply across modalities.

## Open Challenges

- **Knowledge freshness** — index staleness is worse in fast-moving domains (code libraries, video content).
- **Long-tail coverage** — sparse examples in corpus = poor retrieval = poor generation for rare cases.
- **Computational cost** — retrieval + generation training and inference is 3-10× pure generation.
- **Quality / relevance assessment** heterogeneous data — no unified scoring for "is this retrieved item useful for this generation?"
- **Multimodal benchmarks** — most RAG evals are still text-only; image / video / 3D RAG evaluation is under-standardized.
- **Integration complexity** — combining multiple retrieval + generation modalities creates systems that are hard to train and debug.
- **Provenance / attribution** — for AIGC (generated content), knowing which retrieved items influenced which generated parts matters for copyright / credit / safety.

## PhD angles

- **Multimodal agentic RAG** — pairs this survey with 2501.09136 (agentic) and 2510.27246 (memory). Retrieval over figures/tables/video is essentially unexplored.
- **Provenance-preserving retrieval** — for regulated domains (medical, legal, financial AIGC).
- **Cross-modal process rewards** — RL-trained retrieval where the reward assesses cross-modal relevance.
