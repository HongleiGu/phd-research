# §22 Causal ML / Causal Representation Learning — Summary

## What is this direction

Machine learning with explicit causal structure — modeling data as Structural Causal Models, reasoning about interventions and counterfactuals rather than purely observational patterns. Now expanding to LLM × causality (can LLMs do causal inference? can causal methods explain LLMs?).

## Hot subdirections (2025–2026)

- **Causal attribution for LLM behavior** — why did the model output X? Ferreira et al. ICML 2025 Outstanding Paper on causal attribution for reward hacking is the prototype.
- **SAE-based causal probing** (bridges §8) — do learned SAE features correspond to causal variables inside the model?
- **LLM-assisted causal discovery** — LLMs as domain-knowledge oracles for causal graph construction; classical methods for verification.
- **Medical causal inference at scale** — van der Schaar's CCAIM lineage: counterfactual treatment effects, synthetic data (Synthcity), digital twins.
- **Counterfactual benchmarks resistant to memorization** — the "Causal Parrots" critique needs better tests.
- **Causal representation learning** — discovering latent causal variables from unstructured data; Schölkopf-lineage.
- **Causal fairness** — decisions that respect causal pathways rather than surface correlations (Russell, Weller).
- _Underexplored:_ causal RL for LLM agents; counterfactual data augmentation for robustness; causal-aware SAE training.

## PhD in this area

- **Strong UK cluster but dispersed**: Cambridge (van der Schaar — flagship, 7 ICLR 2026 papers, CCAIM); UCL (Silva, Kusner — classical causal ML); Oxford (Russell counterfactual fairness, Rainforth experimental design); Edinburgh (Titov causal attribution, Belle probabilistic+causal, Minervini atomic inference).
- **CDT routes**: Cambridge CCAIM for medical-causal; StatML CDT (IC+Ox) for probabilistic+causal; Edinburgh UKRI CDT for NLP+causal.
- **Thesis shape**: typically one methods contribution (new causal method or benchmark) + application bridging to safety, medicine, or science. Pure classical causal ML theses exist but are becoming rare.
- **Recruitment**: van der Schaar and Silva actively recruit; Russell takes policy-shaped students; Weller has Turing affiliations.
- **Publication venues**: NeurIPS, ICML, ICLR (applied); JMLR, UAI (theoretical); plus domain venues (MedIA, JAMIA for medical).

## Recommendation

**Good for PhD, very good for research — underrated crossover potential**. Causal ML has a reputation as "niche" but its stock is rising sharply in two crossover areas: (1) medical AI (van der Schaar's cluster is world-class) and (2) mech-interp / alignment (causal attribution for reward hacking is the new frontier).

**Where it shines**: as a methodological lens applied to hot areas — causal attribution for SAEs, causal fairness for LLMs, counterfactual medical treatment effects, causal explanation for RL agents. The pure causal-ML + LLM intersection is growing fast.

**Where it struggles**: if pursued in isolation. "Just causal ML" is a narrower academic niche than "causal ML + X". The 2022 classical frame (Kaddour et al.) is becoming less relevant than the 2024-2026 LLM-inflected frame (Kıcıman, Zečević, Ferreira).

**Verdict**: strong PhD direction _when paired with a hot application_. Cambridge CCAIM (van der Schaar) for medical; Edinburgh (Titov/Minervini/Belle) for LLM × causality; UCL (Silva/Kusner) for classical foundations. Weakest as a standalone focus at the 2026 frontier — pair it with §8 alignment, §9 science, or §38 fairness for maximum leverage.
