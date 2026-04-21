# Argumentation-based Explainable AI — The Imperial Line (Toni / Leofante / Russo / Lomuscio)

- **Francesca Toni** (Prof of Computational Logic; AAAI Fellow; **IJCAI-ECAI 2026 General Chair**; JP Morgan/RAEng Chair in Argumentation for Interactive XAI).
- **Francesco Leofante** (Assistant Prof, Centre for Explainable AI) — **Springer book "Robust Explainable AI" (2025)** w/ Matthew Wicker.
- **Alessandra Russo** — ILASP / logic-based ML with intrinsic explanations.
- **Alessio Lomuscio** — formal verification of XAI.

**Why it matters here**: **Distinctive Imperial strength** — argumentation gives structured, _contestable_ explanations (not just scalar feature importance). Strong fit with §10 neurosymbolic, §18 legal NLP, §38 ethics/fairness.

## Key 2025–2026 Anchor Papers

- Toni et al. "Argumentation for Explainable and Globally Contestable Decision Support with LLMs" (arXiv 2603.14643, Mar 2026).
- Toni et al. "Strength Change Explanations in Quantitative Argumentation" (2026).
- Leofante & Wicker **"Robust Explainable AI"** (Springer Briefs in Intelligent Systems, 2025).
- Leofante et al. "Explainable AI, energy and critical infrastructure systems" (AI Magazine 2025).
- Leofante et al. Counterfactuals-for-Planning (KR 2025); 3 papers at IJCAI 2025.
- Lomuscio et al. "Dynamic Back-Substitution in NN Verification" (AAAI 2025).
- Lomuscio et al. "Probabilistic Neuro-Symbolic Robustness Verification" (NeSY 2025 **Outstanding Paper**).

## What Argumentation-Based XAI Offers

### Core idea
- Explanations are **argumentation graphs** — structured sets of arguments for/against a decision, with attack and support relations.
- Users can **contest** explanations — not just read them, but argue back.
- Provides structured, **formal** explanations rather than heuristic attributions.

### Key concepts
1. **Abstract Argumentation Frameworks (AAFs)** — nodes = arguments, edges = attacks.
2. **Assumption-Based Argumentation (ABA)** — supports / attacks grounded in assumptions.
3. **Quantitative argumentation** — arguments have strengths that propagate.
4. **Contestable AI** — users can dispute a classifier's output and get a principled response.
5. **Argumentative XAI for LLMs** — new frontier; 2603.14643 applies it to LLM decision support.

## Why This is a Distinctive Strength

- **Different from LIME/SHAP** — structured relations vs. scalar importance.
- **Different from mech interp (§8)** — user-facing vs. internal-mechanism.
- **Different from neurosymbolic (§10)** — focused on explanation, not just computation.
- **Imperial cluster is world-class** — Toni + Leofante + Russo + Lomuscio is 4 senior figures all publishing actively in this area.

## Open Challenges

- **Scaling to LLMs** — argumentation frameworks are classically small; applying to frontier LLMs requires extensions.
- **Human evaluation** — contestable explanations require human studies; expensive and noisy.
- **Robustness** — explanations themselves can be attacked (Leofante's 2025 book focus).
- **Integration with classical XAI** — when should you use argumentation vs. attribution?
- **Deployment tooling** — fewer production tools than LIME / SHAP.

## PhD angles

- **Argumentation for LLM decision support** — extending 2603.14643 line.
- **Robust argumentation-based counterfactuals** (Leofante Springer book extension).
- **Argumentation + mechanistic interp** — argumentation over SAE features (novel bridge with §8).
- **Legal / high-stakes XAI** via argumentation (bridges §18).
- **Formal verification of argumentation explanations** (Lomuscio's tradition).

## UK home

- **Imperial CXAI (Centre for Explainable AI)** — Toni, Leofante, Russo, Lomuscio quartet.
- **UKRI CDT in Safe and Trusted AI** (Imperial + KCL) — co-founded by Lomuscio; explicit home.
