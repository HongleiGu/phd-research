# OSWorld-Verified: Scaling + Agent S2.5

- **Authors**: Tao Yu / XLANG Lab (HKU) + collaborators
- **Year / Venue**: XLANG blog + arXiv 2025 (OSWorld updates)
- **Link**: [xlang.ai/blog/osworld-verified](https://xlang.ai/blog/osworld-verified)

**Why it's a must-read**: The **updated + corrected version** of OSWorld (NeurIPS 2024), the canonical computer-use-agent benchmark. Agent S2.5 achieves **56.0%** on the 100-step variant — the frontier result at time of writing.

## Core Contribution

- OSWorld-Verified fixes errors in the original OSWorld annotations and adds more diverse tasks.
- Serves as the de-facto standard benchmark for **computer-use agents**.
- Provides the evaluation backbone for agentic RL research on GUI / desktop tasks.
- Agent S2.5 — state-of-the-art agent hitting 56% (vs. ~72% human).

## Why It Matters for §2

- **Directly useful** for anyone doing agentic-RL research on GUI agents.
- Tao Yu's XLANG Lab is the **single strongest group globally** in computer-use agents.
- Benchmark-based research in this area means comparing against this specific setup.

## Open questions / PhD angles

- The 56% → 72% gap is largely **long-horizon failure** — errors compound over 50+ steps.
- **Credit assignment** at extended horizons is where agentic RL training pays off.
- **Safety** — GUI agents can make irreversible changes; exposure to adversarial UIs.
- **Real-world deployment** — OSWorld is still sandbox; bridging to production is open.

## Related XLANG papers

- **Aguvis** (ICML 2025) — unified VL action prediction.
- **Learn-by-Interact** (ICLR 2025) — data-centric agentic training.
- **OpenCUA** (NeurIPS 2025) — open computer-use agent dataset.
- **Spider2-V** (NeurIPS 2024) — text-to-SQL + visual agents.

## Why approach via XLANG

- Tao Yu **actively recruits PhDs** (per homepage).
- HKU ecosystem pairs well with agentic-RL training + industry collaboration.
- Research code + benchmarks are open-source, friendly to incoming students.
