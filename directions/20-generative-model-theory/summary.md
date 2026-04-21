# §20 Generative Model Theory — Summary

## What is this direction

The principled side of generative modelling — diffusion, flow matching, discrete diffusion, consistency models, GFlowNets — framing "how do we train a model that generates samples from a complex distribution" with clean theory rather than ad-hoc empirics.

## Hot subdirections (2025–2026)

- **Diffusion language models** — LLaDA, Dream-VL, DiffuCoder, Mercury 2. Genuinely new LM paradigm; closing quality gap with AR.
- **Flow matching + rectified flow** — cleaner theory than diffusion, few-step / one-step sampling (π0 VLA, SD3).
- **Discrete diffusion for structured data** — code, SQL, tabular (TabRep); action sequences (Dream-VLA).
- **Equivariant flow matching for science** — molecules, proteins (pairs with §21, §32).
- **Constrained / guided generation** — SMC sampling, classifier-free guidance extensions, RL-trained guidance.
- **Consistency + rectified models** — 1–4 step sampling from complex distributions.
- **GFlowNets** — alternative generative paradigm for discrete / structured data; Malkin's ongoing work.
- **Diffusion for VLA** (bridges §4) — discrete diffusion policies, action tokenization via diffusion.
- _Underexplored:_ theory of optimal probability paths; scaling laws for diffusion LMs; diffusion for long-horizon planning.

## PhD in this area

- **Strong UK/HK cluster**: Imperial (Yingzhen Li — ICLR 2025 Oral, NeurIPS 2025) is the principled-probabilistic anchor; Cambridge MLG (Tewari, Huszár, Hernández-Lobato) covers 3D generative + efficient. HKU (Lingpeng Kong) dominates diffusion LMs. Edinburgh (Malkin GFlowNets, Ponti diffusion for efficiency).
- **CDT routes**: StatML CDT (IC + Oxford) for probabilistic side; Cambridge MLG for pure theory.
- **Thesis shape**: principled method contribution + 1–2 strong applications. Diffusion/FM theory is close to its "lots of fast-follow papers" phase — hard to publish pure theory without an application hook.
- **Publication venues**: NeurIPS, ICML, ICLR (frontier); AISTATS, UAI (more principled).

## Recommendation

**Good for PhD, very good for research — but competitive**. The field has genuine algorithmic novelty and room for principled work, but it's also where a lot of talent is focused. Imperial Yingzhen Li is one of the best UK-side supervisors actively publishing.

**Where it shines**: when paired with a domain application — diffusion-for-VLA, diffusion-for-proteins, diffusion-LMs-for-reasoning. The application gives you a moat against the wave of generic "new sampler" papers.

**Where it struggles**: frontier quality is dominated by industry (Meta, Google DeepMind, OpenAI, Alibaba, HKU/industry hybrids). Pure "train a better diffusion LM" at frontier scale requires industry compute. Academic PhDs should either (a) stay principled/theoretical (Yingzhen Li fit, Malkin GFlowNets fit), or (b) pick an underexplored modality where structure matters (molecules, robotics, tabular, code).

**Verdict**: strong PhD direction. Pairs exceptionally well with §4 (VLA), §19 (Bayesian), §21 (geometric), §32 (biology) as a methodological lever. Best UK-specific home: **Imperial Yingzhen Li** or **Edinburgh Malkin**; **HKU Kong** for diffusion-LM specifically.
