# DiffuCoder: 7B Diffusion Language Model for Code

- **Authors**: Lingpeng Kong group (HKU NLP Lab)
- **Year / Venue**: 2025

**Why it's a must-read**: **Largest open diffusion LM for code** — 7B parameters. Shows diffusion LMs can close the quality gap with AR models in the **code** domain, where structured output + non-causal revision naturally pair.

## Core Idea

- Scale diffusion LM training to 7B on code data.
- Code is a natural fit for diffusion: structured, non-causal revision helps (refactoring, consistency).
- Competitive with similarly-sized AR code models (DeepSeek-Coder, StarCoder).

## Why It Matters for §20

- **Concrete scaling evidence** — diffusion LMs reach 7B with competitive quality.
- Opens the path for diffusion LMs at frontier code-model scale.
- **HKU Kong flagship** — combined with Dream-VL/VLA, defines HKU's diffusion-LM programme.

## Open questions / PhD angles

- **Do the advantages transfer to other structured domains** — SQL, formal proofs, chemistry?
- **Scaling beyond 7B** — compute required; industry territory mostly.
- **Diffusion LM + RL** — can you do R1-style training on diffusion LMs for code?
- **Integration with code agents** — diffusion-LM-based SWE agent.

## Bridges

- §12 code generation — obvious.
- §2 agentic RL — RL on diffusion LM for code agents.
- §4 VLA — Dream-VLA uses similar backbone for action sequences.

## Related HKU line

- **Dream-VL/VLA** (Dec 2025, arXiv 2512.22615).
- **Beyond Autoregression: Discrete Diffusion** (ICLR 2025).
- **Diffusion of Thoughts** (NeurIPS 2024).
