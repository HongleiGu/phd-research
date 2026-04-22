# Research Proposal Drafts — Clusters A & B

Two draft PhD proposals aligned with the 2025–2026 surveys and staff catalogued in [merged.md](merged.md) and the `directions/` folders.

## How to read this

These are **starting points to react to**, not fully-scoped proposals. Each is:
- Tight enough to be one coherent PhD project.
- Wide enough for 2–3 distinct papers.
- Aligned with a specific supervisor + CDT funding route.

Use these drafts to test:
1. Do you actually care about the research question? (§2 of each proposal.)
2. Does the supervisor fit feel right? (§5.)

If both yes → you have an application-ready thesis direction. If no → iterate on the specific sub-direction before proposing to supervisors.

---

## Proposal A — Argumentative Mechanistic Interpretability for Contestable LLM Alignment

**Cluster**: A (Safe AI & Alignment). Touches §8 mech-interp, §22 causal ML, §42 XAI, §10 neurosymbolic.

### 1. Research question

Can we build LLM alignment methods whose explanations are **structured, causally attributed, and user-contestable** — rather than scalar attributions — and do such methods catch failure modes (jailbreaks, reward hacking) that current mech-interp misses?

### 2. Motivation (field-grounded)

- **Mech-interp is correlational, not causal**. The Shu et al. EMNLP 2025 SAE survey reports attribution graphs are satisfying for only ~25% of prompts; SAE features drift across contexts. [_Interpretation Meets Safety_ (arXiv 2506.05451)] explicitly calls for integration between interp methods and user-facing interventions.
- **Current XAI produces scalar attributions users cannot contest**. Rudin's Nature MI 2019 manifesto and Imperial's argumentation-based line (Toni, "Argumentation for Explainable and Globally Contestable Decision Support with LLMs", arXiv 2603.14643, Mar 2026) show structured, contestable explanations are tractable for LLM decision support.
- **Causal attribution is the missing methodological layer**. Ferreira et al. (ICML 2025 Outstanding Paper, Edinburgh Titov group) demonstrated causal intervention identifies reward-hacking decisions in reasoning chains.

### 3. Research aims (3 RQs over 3–4 years)

- **RQ1 (Y1)** — Formalise argumentation-based explanation framework over SAE features: map individual features to arguments, attack/support relations to logical interactions.
- **RQ2 (Y2)** — Develop causal attribution over argumentative structure: does intervention on a specific argument causally change the model's output?
- **RQ3 (Y3)** — Apply to concrete safety failures (RACE-style jailbreaks from §8; reward hacking in reasoning models); benchmark against standard mech-interp.

### 4. Methodology

- Train SAEs on open-weight reasoning models (extend Gemma Scope methodology).
- Map SAE features to argument graphs using Assumption-Based Argumentation (Toni's tradition).
- Develop causal-attribution procedures via interventional techniques.
- Evaluate on safety benchmarks (jailbreak datasets; reward-hacking testbeds; PRISM disagreement cases from Kirk NeurIPS 2024).

### 5. Target supervision

- **Primary**: Francesca Toni (IC, AAAI Fellow, IJCAI-ECAI 2026 General Chair). Argumentation-based XAI anchor.
- **Co-supervisor options**:
  - Francesco Leofante (IC CXAI) — robust counterfactual XAI (Springer book 2025).
  - Pasquale Minervini (Ed, ELLIS) — SAE representation engineering (SpARE NAACL 2025).
  - Alessio Lomuscio (IC SAIL) — verification + neurosymbolic.

### 6. Funding route

**UKRI CDT in Safe and Trusted AI** (Imperial + KCL) — co-founded by Lomuscio; explicit fit for this proposal.

### 7. Target venues

IJCAI / AAAI (argumentation side); NeurIPS / ICLR (SAE / mech-interp side); AIJ / JAIR (long-form theoretical).

### 8. Risks + alternatives

- **If SAE features don't map cleanly to argument structure**: fallback via Concept Bottleneck Models (Jamnik Cambridge) for intrinsically interpretable concepts.
- **If argumentation doesn't scale to frontier models**: stay at 7B–13B open weights, defer scale to a future project.
- **If Toni unavailable**: Oxford OATML (Gal) offers a Bayesian-flavoured version — _"Uncertainty-aware mechanistic interpretability"_ — swap §42 for §19.

---

## Proposal B — Principled Reward Reliability and Credit Assignment for Long-Horizon Agentic RL

**Cluster**: B (Agentic frameworks). Touches §2 agentic RL, §1 reasoning, §7 agentic RAG, §27 MARL.

### 1. Research question

How do we train LLM agents with **reliable reward signals** and **credit assignment over 50+ tool-call trajectories**, drawing on multi-agent RL, mechanistic interpretability, and uncertainty quantification?

### 2. Motivation (field-grounded)

- **Zhang et al. _Landscape of Agentic RL_ (TMLR 2026, 2509.02547)** identifies long-horizon credit assignment and reward-model reliability as the two core unsolved technical barriers.
- **Tao Yu's OSWorld-Verified (XLANG 2025)** — frontier agents at 56% vs. human 72%; gap is almost entirely long-horizon failure.
- **Reward models drift** — Aichberger et al. (Oxford OATML 2025) shows generative reward models exhibit uncertainty that, unaccounted for, causes reward hacking.
- **Process vs. outcome reward** — DeepSeek-R1 showed outcome-only RL works for single-turn reasoning, but unclear for multi-turn agents.

### 3. Research aims

- **RQ1 (Y1)** — Develop uncertainty-aware process-reward models for agentic trajectories; extend semantic-entropy line to per-step verification.
- **RQ2 (Y2)** — Design turn-level credit-assignment algorithms (Step-GRPO extensions) with theoretical variance guarantees; borrow from MARL opponent-modelling (LOLA/COMA lineage).
- **RQ3 (Y3)** — Apply to long-horizon GUI / search / coding agents; evaluate on OSWorld-Verified, BrowseComp, SWE-bench Pro.

### 4. Methodology

- Extend OATML's semantic-entropy / generative-reward-model work to multi-turn trajectories.
- Develop Step-GRPO variants with principled credit assignment (MARL-inspired).
- Use mech-interp (SAE features) to detect reward hacking during training.
- Evaluate on HKU XLANG environments (OSWorld-Verified, Learn-by-Interact).

### 5. Target supervision

- **Primary options** (pick one per application):
  - **Jakob Foerster** (Oxford FLAIR) — MARL founding figure; SAGEflex ARIA. Natural home if credit-assignment theory is your anchor.
  - **Tao Yu** (HKU XLANG) — OSWorld/OpenCUA lineage; actively recruiting. Home if computer-use-agent applications are your anchor.
- **Co-supervisor options**:
  - Yarin Gal (OATML) if uncertainty angle dominates.
  - Marek Rei (IC) if an NLP-flavoured scaled-down version (tool-use reasoning) fits better.

### 6. Funding route

- **Oxford AIMS CDT** (Autonomous Intelligent Machines and Systems) — co-supervised FLAIR projects common.
- **HKU direct PhD** (Tao Yu XLANG) — alternative if HKU chosen.

### 7. Target venues

NeurIPS / ICML / ICLR (mainline RL + agents); AAMAS (multi-agent); COLM (LLM-agent specific).

### 8. Risks + alternatives

- **Open RL training is compute-intensive** — fallback: emphasise algorithmic + theoretical contributions (variance analysis) over scale.
- **Benchmark obsolescence** — OSWorld-Verified may be solved by thesis completion; stay agile on benchmark choice.
- **If Foerster/Yu unavailable**: fall back to Imperial Rei's tool-use reasoning line — smaller scale, StateAct/MetaReasoning as starting points; a more NLP-flavoured PhD.

---

## Comparison

| Dimension | Proposal A (Cluster A) | Proposal B (Cluster B) |
|---|---|---|
| Primary supervisor | Toni (IC) | Foerster (Ox) / Tao Yu (HKU) |
| CDT / funding | UKRI Safe & Trusted AI (IC+KCL) | Oxford AIMS / HKU direct |
| Methodological flavour | Formal + argumentative + mech-interp | RL-theoretic + empirical + benchmark |
| Compute required | Moderate (7B–13B open weights) | High (multi-turn RL at scale) |
| Publication cadence | Slower, denser (AIJ / IJCAI) | Faster, empirical (NeurIPS / ICLR) |
| Industry / post-PhD | Strong to AISI, regulatory, Anthropic Alignment | Strong to DeepMind / OpenAI / Anthropic agents |
| Main risk | Does argumentation-MI scale? | Compute; benchmark obsolescence |
| Crossover with hot areas | Growing: safety-of-reasoning, SAE-for-safety | Central: every agent flagship (OSWorld, Devin, SWE-RL) |

## Which to lead with

- **If applying to Imperial first (UKRI Safe & Trusted AI CDT)**: lead with A. Mention B as secondary interest to show breadth.
- **If applying to Oxford AIMS first**: lead with B. Mention A as secondary.
- **If applying broadly (Imperial + Oxford + HKU + Edinburgh)**: lead with whichever supervisor you most want to work with — supervisor fit dominates cluster ranking at this stage.

## What to do next

1. Pick one of A / B to develop further (or both for different applications).
2. Read 2–3 target supervisor's recent papers _deeply_ (not just survey-level), using the `papers/` folders as an index.
3. Draft a 1-page version tailored to one specific supervisor — mention their recent work, propose a concrete Year-1 contribution that extends it.
4. Cold-email the supervisor with the 1-page version (late spring / summer 2026 is the right timing for 26/27 entry).

## Honest caveats

- These are **research sketches, not submission-ready proposals**. Turning one into a real application requires: narrower Year-1 scope, a feasibility pilot, stronger engagement with 1–2 specific gap in the cited work, and supervisor-matching wording.
- Proposal A is **more Imperial-centric**; Proposal B is **more Oxford/HKU-centric**. They don't compete with each other geographically.
- Both proposals _could_ be delivered by 2–3 different supervisors. Don't over-fit to one name before you've emailed.
