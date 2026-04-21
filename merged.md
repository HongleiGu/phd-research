# AI Research Directions — UK/HK PhD Landscape

Each entry: **What** · **Staff** · **Papers** · **Notes**, plus a tag line:

- **interesting** — user-marked (your own interest).
- **hybrid** — sits at the intersection of AI/LLM with another field.
- **phd** — viable UK/HK PhD direction in 2026 (supervisor + funding + open problems).

---

## LLM / NLP core

### 1. Reasoning & Test-Time Compute
_Tags: phd_
- **What**: long-CoT, PRMs, verifier-based test-time scaling, RL-induced reasoning (DeepSeek-R1 lineage).
- **Staff**: Yarin Gal (Ox/OATML), Mirella Lapata (Ed), Yulan He (KCL), Lingpeng Kong (HKU), Marek Rei (IC); Toni/Russo (IC, neurosymbolic side).
- **Papers**: _Toward Large Reasoning Models_ (Patterns, Oct 2025); _A Survey on Test-Time Scaling in LLMs_ (2503.24235); _Frontiers in LLM Reasoning_ (2504.09037); _Reasoning on a Budget_ (2507.02076).
- **Notes**: saturated at the frontier; industry iterates fast. Best as PhD when paired with safety/verification/efficiency angle.

### 2. Agentic RL & LLM Agents
_Tags: interesting · phd_
- **What**: multi-turn MDPs, GRPO-family algorithms; planning + tool-use + memory trained via RL.
- **Staff**: Jakob Foerster (Ox FLAIR), Tao Yu (HKU XLANG), Ping Luo (HKU), Yulan He (KCL), Rei + Shanahan (IC).
- **Papers**: Zhang et al. _The Landscape of Agentic RL for LLMs_ (TMLR 2026, 2509.02547); _Training Recipes for Agentic RL_ (TechRxiv 2026); _RL-based Agentic Search_ (2510.16724).
- **Notes**: Oxford AIMS CDT or HKU are cleanest routes. Imperial weaker — realistic as Rei co-supervision only.

### 3. Multimodal LLMs
_Tags: interesting · phd_
- **What**: vision-language, unified any-to-any generation, visual-CoT, hallucination grounding.
- **Staff**: Lucia Specia (IC LAMA), Marek Rei (IC), Ping Luo + Lingpeng Kong (HKU), Mirella Lapata (Ed), Phil Torr (Ox).
- **Papers**: _Vision Language Models: Survey of 26K Papers_ (2510.09586); _Perception to Cognition_ (2509.25373); _Efficient Multimodal LLMs_ (Visual Intelligence, Dec 2025).
- **Notes**: Specia takes students but bandwidth split; Specia + Rei co-supervision cleanest at IC.

### 4. VLA & Embodied AI
_Tags: hybrid · phd_
- **What**: vision-language-action models for robotics; action tokenization; dual-system (System 1 + System 2) designs.
- **Staff**: Edward Johns + Andrew Davison (IC), Ping Luo + Lingpeng Kong (HKU), Murray Shanahan (IC).
- **Papers**: _VLA Models: Action Tokenization Perspective_ (2507.01925); _Pure VLA Models_ (2509.19012); _Efficient VLA_ (2510.24795); Helix / π0 / GR00T N1 model papers.
- **Notes**: Imperial Johns/Davison pipeline world-class; HKU strong too. Best PhD fit in your shortlist for physical-AI lean.

### 5. World Models
_Tags: interesting_
- **What**: video gen as simulation, action-conditioned diffusion, Cosmos/Genie/Dreamer lineages.
- **Staff**: Murray Shanahan (IC), Ping Luo + Lingpeng Kong (HKU), Ronald Clark (Ox), Ayush Tewari (Cam).
- **Papers**: _World Models for Embodied AI_ (2510.16732); _Simulating the Visual World: A Roadmap_ (2511.08585); _Embodied Intelligence from Physical Simulators_ (2507.00917).
- **Notes**: UK academic presence thin — industry-led (DeepMind Genie, Wayve, NVIDIA Cosmos). Skip as standalone PhD; consider only as bridge into §4 or §2.

### 6. Efficient Architectures & Long Context
_Tags: phd_
- **What**: linear attention, SSMs, MoE, quantization, KV-cache compression, diffusion LMs.
- **Staff**: Edoardo Ponti (Ed), Lingpeng Kong (HKU), Yingzhen Li (IC, probabilistic side), Cambridge MLG, Minervini (Ed).
- **Papers**: _Speed Always Wins_ (2508.09834); _Efficient Attention Mechanisms_ (2507.19595); _Taming the Titans: Efficient LLM Inference Serving_ (INLG 2025).
- **Notes**: pure architecture work iterates too fast for 4-year thesis. Yingzhen Li's principled-probabilistic angle is more PhD-friendly.

### 7. Agentic RAG & Memory Systems
_Tags: interesting · phd_
- **What**: retrieval as a tool in reasoning loops, graph-RAG, persistent/editable memory.
- **Staff**: Sebastian Riedel (UCL), Tao Yu (HKU), Nigel Collier (Cam), Jeff Pan (Ed), Yulan He (KCL), Rei (IC).
- **Papers**: _Agentic RAG: A Survey_ (2501.09136, updated Apr 2026); _Benchmarking Long-Term Memory in LLMs_ (2510.27246); _RL-based Agentic Search_ (2510.16724).
- **Notes**: UCL historical home; HKU Tao Yu for agentic side. Imperial path via Rei is secondary.

### 8. Alignment, Safety & Mechanistic Interpretability
_Tags: interesting · phd_
- **What**: SAEs, circuit tracing, CoT monitorability, jailbreak defence, formal verification, reward modelling.
- **Staff**: Yarin Gal (Ox OATML), Alessio Lomuscio (IC SAIL), Pasquale Minervini (Ed, SpARE), Yulan He (KCL), de Montjoye (IC privacy), Leofante + Toni (IC), Adrian Weller (Cam).
- **Papers**: Shu et al. _Sparse Autoencoders Survey_ (Findings of EMNLP 2025); _Mechanistic Interpretability for LLM Alignment_ (2602.11180); _Safety in Large Reasoning Models_ (2504.17704); _Interpretation Meets Safety_ (2506.05451).
- **Notes**: UK's strongest area. OATML or UKRI Safe & Trusted AI CDT (IC + KCL). Your highest-leverage PhD bet. Closely related to §42 (XAI).

### 9. LLMs for Science / AI Scientists
_Tags: hybrid · phd_
- **What**: LLM-as-tool → analyst → scientist; hypothesis/experiment loops; biomedical and domain agents.
- **Staff**: Mihaela van der Schaar (Cam), Sophia Ananiadou (Man NaCTeM), Yulan He (KCL, AI4Health), Rueckert + Kainz + Rei (IC), Pietro Liò (Cam), Jakob Foerster (Ox, Sakana collab).
- **Papers**: _From AI for Science to Agentic Science_ (2508.14111); _From Automation to Autonomy_ (EMNLP 2025); _A Survey of AI Scientists_ (2510.23045); _Why LLMs Aren't Scientists Yet_ (2601.03315).
- **Notes**: AI4Health CDT is obvious route; Cambridge for medical-ML; Manchester for biomedical text mining.

### 10. Neurosymbolic AI
_Tags: hybrid · phd_
- **What**: integrating logic/symbolic reasoning with neural nets — probabilistic logic programming, differentiable logic, neurosymbolic RL.
- **Staff**: Francesca Toni + Alessandra Russo + Francesco Leofante (IC), Vaishak Belle (Ed), Mateja Jamnik (Cam); Lomuscio-adjacent for verification.
- **Papers**: Garcez & Lamb _"Neurosymbolic AI: The 3rd Wave"_ (AI Review 2023); Marra et al. _"From Statistical Relational to Neuro-Symbolic AI"_ (AIJ 2024); Hitzler et al. _"Neuro-Symbolic AI: Current Trends"_ (2022); Yu et al. _"Survey on Neural-Symbolic Learning Systems"_ (IEEE TNNLS 2023).
- **Notes**: genuine UK depth; fewer industry competitors; thesis-scale open problems. Strong Imperial fit via Toni/Russo/Leofante.

---

## LLM / NLP extensions

### 11. Speech & Audio LLMs
_Tags: phd_
- **What**: speech-native foundation models, audio-in audio-out LLMs (GPT-4o style), Qwen-Audio lineage.
- **Staff**: Edinburgh CSTR (Simon King, Peter Bell, Catherine Lai); Björn Schuller (IC, affective audio).
- **Papers**: Cui et al. _"Recent Advances in Speech Language Models"_ (2024); _WavLLM / Speech-LLM surveys_ 2024–2025; Qwen2-Audio tech report (Chu et al. 2024).
- **Notes**: only Edinburgh is competitive; good if you want speech + alignment or speech + multimodal.

### 12. Code Generation & SWE Agents
_Tags: interesting_
- **What**: repo-level RL (SWE-RL), SWE-bench agents, tool-rich coding assistants.
- **Staff**: Shay Cohen (Ed), Lingpeng Kong (HKU, DiffuCoder), Marek Rei (IC, tool-use).
- **Papers**: Hou et al. _"LLMs for SE: Systematic Literature Review"_ (ACM TOSEM 2024); Jiang et al. _"Survey on LLMs for Code"_ (2024); _"LLM Agents for SE: A Survey"_ (2024–2025).
- **Notes**: industry-dominated (Anthropic, Cursor, Cognition). Hard PhD unless focused on evaluation/safety/theory.

### 13. Knowledge Editing & Continual Learning
_Tags: phd_
- **What**: ROME/MEMIT/WISE; targeted model edits; lifelong learning without catastrophic forgetting.
- **Staff**: Pasquale Minervini (Ed); Cambridge MLG lightly; Rei via robustness.
- **Papers**: Yao et al. _"Editing LLMs: Problems, Methods, Opportunities"_ (EMNLP 2023); Zhang et al. _"Comprehensive Study of Knowledge Editing for LLMs"_ (2401.01286); Wang et al. _"Knowledge Editing for LLMs: A Survey"_.
- **Notes**: niche but publishable; defensible micro-specialty.

### 14. Evaluation Science / Construct Validity
_Tags: phd_
- **What**: benchmark design, measurement theory applied to LLMs, pluralistic evals.
- **Staff**: Hannah Rose Kirk (Ox), Adel Bibi (Ox), Scott Hale (Ox), Helen Yannakoudakis (KCL).
- **Papers**: Chang et al. _"Survey on Evaluation of LLMs"_ (ACM TIST 2024); Liu et al. _"Trustworthy LLMs: Survey and Guideline"_ (2024); Kirk et al. NeurIPS 2025 construct-validity work.
- **Notes**: meta-crisis is real across fields; great if you like rigor + cross-field leverage.

### 15. Low-resource & Multilingual NLP
_Tags: phd_
- **What**: cross-lingual transfer, endangered-language LMs, efficient multilingual adaptation.
- **Staff**: Anna Korhonen + Ivan Vulić (Cam), Riza Batista-Navarro (Man), Mirella Lapata (Ed).
- **Papers**: _"Survey on Multilingual LLMs"_ (2404.04925); Winata et al. cross-lingual LLM reviews.
- **Notes**: mature; good fit if linguistic diversity > capability frontier for you.

### 16. Dialogue & Conversational AI
_Tags: (absorbed into §2)_
- **What**: task-oriented + grounded dialogue; open-ended chat evaluation.
- **Staff**: Alessandro Suglia + Helen Hastie (Heriot-Watt/Ed adj).
- **Papers**: 2023–2024 dialogue surveys; _"Conversational AI Agents Survey"_ 2024.
- **Notes**: has largely been absorbed into §2; rarely standalone now.

### 17. Computational Social Science / Social NLP
_Tags: hybrid_
- **What**: NLP on social media, misinformation, cultural variation, human–AI discourse.
- **Staff**: Scott Hale + Hannah Rose Kirk (Ox), Helen Yannakoudakis (KCL).
- **Papers**: CSS + NLP surveys 2023–2024; _"Social AI" reviews_.
- **Notes**: impactful but often not counted as "core AI" for hiring; pair with §8/§14.

### 18. Legal / Policy / Financial NLP
_Tags: hybrid_
- **What**: legal QA, contract analysis, policy agents, compliance LLMs.
- **Staff**: Francesca Toni (IC, law argumentation); KCL law school partnerships.
- **Papers**: _"Survey on Legal Applications of LLMs"_ (2024); ChatLaw line of work.
- **Notes**: narrow; best pursued via neurosymbolic framing under Toni.

---

## ML foundations (feed LLM work)

### 19. Probabilistic / Bayesian Deep Learning
_Tags: phd_
- **What**: BNNs, approximate inference, uncertainty quantification, deep ensembles, SMC for test-time sampling.
- **Staff**: Cambridge MLG (Richard Turner, José Miguel Hernández-Lobato, Adrian Weller, Hong Ge); Yingzhen Li (IC); Yarin Gal (Ox).
- **Papers**: Papamarkou et al. _"Position: Bayesian Deep Learning Is Needed in the Age of Large-Scale AI"_ (ICML 2024); Jospin et al. _"Hands-on BNNs"_ (IEEE CIM 2022); Yingzhen Li NeurIPS 2020 + UAI 2025 tutorials.
- **Notes**: feeds §8 directly (uncertainty → safety is OATML's toolkit); high-leverage adjacency.

### 20. Generative Model Theory (diffusion, flow matching)
_Tags: phd_
- **What**: score-based models, flow matching, discrete/categorical diffusion, consistency models.
- **Staff**: Yingzhen Li (IC), Ayush Tewari (Cam), Ferenc Huszár (Cam), Lingpeng Kong (HKU diffusion LMs).
- **Papers**: Yang et al. _"Diffusion Models: Comprehensive Survey"_ (ACM CSUR 2023); Lipman et al. _"Flow Matching for Generative Modeling"_ (ICLR 2023); 2025 diffusion-LM surveys.
- **Notes**: good theory-PhD; pairs naturally with §3, §4, §5.

### 21. Geometric Deep Learning / GNNs
_Tags: phd_
- **What**: graph/manifold learning, equivariant networks, foundations of structure in DL.
- **Staff**: Michael Bronstein (Ox/IC), Pietro Liò (Cam), Petar Veličković (DeepMind + Cam adj).
- **Papers**: Bronstein et al. _"Geometric Deep Learning"_ (arXiv 2104.13478, 2021); Wu et al. _"Comprehensive Survey on GNNs"_ (IEEE TNNLS 2021); Mao et al. _"Graph Foundation Models: A Survey"_ (2024).
- **Notes**: underpins protein/materials/chem; less saturated than LLM work.

### 22. Causal ML / Causal Representation Learning
_Tags: interesting · hybrid · phd_
- **What**: interventional + counterfactual inference, causal discovery, causal-aware LLMs, causal-attribution interpretability.
- **Staff**: Mihaela van der Schaar (Cam), Chris Russell (Ox), Ricardo Silva (UCL); Minervini (Ed) adjacent.
- **Papers**: Kaddour et al. _"Causal ML: A Survey and Open Problems"_ (arXiv 2206.15475, 2022); Kıcıman et al. _"Causal Reasoning and LLMs"_ (TMLR 2024); Zečević et al. _"Causal Parrots"_ (TMLR 2023); recent _"Causal Inference Meets LLMs"_ surveys.
- **Notes**: feeds §8 (causal attribution for MI, reward hacking) + §9. Underrated PhD fit for principled-safety lean.

### 23. Federated / Privacy-Preserving ML
_Tags: phd_
- **What**: federated learning, differential privacy, unlearning, memorization analysis, security of LLM agents.
- **Staff**: Yves-Alexandre de Montjoye (IC AISP); Nicolas Papernot (Toronto, UK collabs).
- **Papers**: _"Federated Learning: Comprehensive Overview"_ (IEEE 2024); _"Privacy in LLMs: A Survey"_ 2024–2025; Nguyen et al. _"Machine Unlearning Survey"_ (2024).
- **Notes**: AISP lists "security of LLM-based agents" — clean bridge into §8.

### 24. Model Merging / Weight Arithmetic
_Tags: (sub-topic)_
- **What**: task arithmetic, TIES-merging, model souping, weight-space interpolation.
- **Staff**: emerging; Minervini + Ponti (Ed) adjacent; HKU groups touching.
- **Papers**: Ilharco et al. _"Task Arithmetic"_ (ICLR 2023); Yadav et al. _"TIES-Merging"_ (NeurIPS 2023); _"Model Merging: A Survey"_ 2024–2025.
- **Notes**: active mini-field; best as sub-topic of §6 or §13, not standalone PhD.

### 25. In-Context Learning Theory
_Tags: interesting · phd_
- **What**: why ICL works; induction heads; ICL as gradient descent.
- **Staff**: Adrian Weller (Cam); OATML group (Ox).
- **Papers**: Dong et al. _"A Survey on In-Context Learning"_ (EMNLP 2024); Garg et al. (NeurIPS 2022) + von Oswald et al. (ICML 2023) foundational ICL-theory.
- **Notes**: narrow but prestigious; mostly theoretical/empirical ML.

---

## Reinforcement Learning (beyond LLM)

### 26. Deep RL / Offline RL
_Tags: phd_
- **What**: policy optimization, offline datasets, conservative-Q lineage.
- **Staff**: Shimon Whiteson (Ox), Jakob Foerster (Ox).
- **Papers**: Levine et al. _"Offline RL: Tutorial, Review, Perspectives"_ (2020); recent offline-RL + LLM surveys.
- **Notes**: classical RL — consider only if genuinely RL-first, not LLM-first.

### 27. Multi-Agent RL / Game Theory
_Tags: interesting · phd_
- **What**: cooperative/competitive MARL, mechanism design, emergent communication.
- **Staff**: Jakob Foerster (Ox FLAIR), Francesca Toni (IC argumentation side).
- **Papers**: _"Landscape of Multi-Agent RL"_ (JAIR 2022); _"LLM-based Multi-Agent Systems: A Survey"_ 2024.
- **Notes**: Foerster is the UK pick; bridges into §2.

### 28. RL for Robotics (non-VLA)
_Tags: phd_
- **What**: sim-to-real, residual RL, fine-tuning manipulation policies.
- **Staff**: Edward Johns (IC), Ingmar Posner (Ox).
- **Papers**: Kroemer et al. _"Review of Robot Learning for Manipulation"_ (JMLR 2021); _"Sim-to-Real Transfer in Deep RL for Robotics: A Survey"_ (2024).
- **Notes**: merges with §4 in practice; Johns is the IC anchor.

---

## Computer Vision (beyond multimodal)

### 29. 3D Vision & Neural Rendering
_Tags: phd_
- **What**: NeRF → Gaussian Splatting, differentiable rendering, SLAM + generative 3D.
- **Staff**: Andrew Davison (IC, GSplat SLAM), Ayush Tewari (Cam), Ronald Clark (Ox), Bronstein (Ox 3D side).
- **Papers**: Tewari et al. _"Advances in Neural Rendering"_ (Eurographics STAR 2022); Kerbl et al. Gaussian Splatting (SIGGRAPH 2023); Davison Gaussian-SLAM line.
- **Notes**: Imperial Dyson Lab world-class; feeds §4 and §5.

### 30. Video Understanding & Generation
_Tags: phd_
- **What**: long-video modeling, action recognition, controllable video generation.
- **Staff**: Ping Luo (HKU), Laura Sevilla + Hakan Bilen (Ed), Hao Tang (Ed).
- **Papers**: _"Video Understanding with LLMs: A Survey"_ (2024); _"Video Diffusion Models: A Survey"_ 2024–2025.
- **Notes**: overlaps §3 and §5; HKU Ping Luo is the strongest UK/HK supervisor here.

### 31. Medical & Scientific Imaging
_Tags: hybrid · phd_
- **What**: medical segmentation/reconstruction, foundation models for medical imaging.
- **Staff**: Daniel Rueckert + Bernhard Kainz + Ben Glocker (IC), Alison Noble (Ox), Chen Qin (IC I-X).
- **Papers**: Shamshad et al. _"Transformers in Medical Imaging"_ (Medical Image Analysis 2023); SAM / SAM-2 medical adaptations 2024.
- **Notes**: Imperial world-class; obvious fit if §9 pulls you toward clinical.

---

## AI for Science verticals

### 32. AI for Biology / Proteins / Drug Discovery
_Tags: hybrid · phd_
- **What**: protein LMs (ESM, AlphaFold lineage), molecular generation, binding prediction.
- **Staff**: Pietro Liò (Cam), Charlotte Deane (Ox Stats/Bio), DeepMind London collaborations.
- **Papers**: Lin et al. ESM-2 (Science 2023); Abramson et al. AlphaFold 3 (Nature 2024); Ferruz & Höcker _"Controllable Protein Design with LMs"_ (Nat MI 2022); _"Foundation Models in Molecular Biology"_ reviews (Nat Methods / Nat Biotech 2024–2025).
- **Notes**: cleanest extension of §9 with UK depth; DeepMind collaboration realistic.

### 33. AI for Chemistry / Materials
_Tags: hybrid · phd_
- **What**: GNN interatomic potentials (MACE), Boltzmann generators, autonomous chem labs.
- **Staff**: Volker Deringer (Ox Materials), Gábor Csányi (Cam Engineering, MACE co-author), Bronstein (Ox).
- **Papers**: Batatia et al. MACE (NeurIPS 2022); _"Review of LLMs and Autonomous Agents in Chemistry"_ (Chemical Science 2025); Boiko et al. CoScientist (Nature 2023).
- **Notes**: pairs §21 + §32; strong Oxford/Cambridge cluster.

### 34. AI for Physics / Climate / Fluids
_Tags: hybrid · phd_
- **What**: physics-informed NNs, climate emulation, ML for turbulence/weather.
- **Staff**: Yarin Gal (Ox, climate arm), Tom Rainforth (Ox), Scott Hosking (Cam climate), Luca Magri (IC Aero).
- **Papers**: Kochkov et al. _"ML-Accelerated CFD"_ (PNAS 2021); Lam et al. GraphCast (Science 2023); Bodnar et al. Aurora (2024).
- **Notes**: climate-AI growing fast; Gal group is the cleanest UK entry.

### 35. AI for Neuroscience
_Tags: hybrid · phd_
- **What**: NeuroAI, brain-inspired architectures, BCIs, latent-dynamics models.
- **Staff**: Aldo Faisal (IC), Christopher Summerfield (Ox), Matthias Hennig (Ed).
- **Papers**: Zador et al. _"Catalyzing Next-Generation AI through NeuroAI"_ (Nat Comm 2023); _"Large-Scale Neural Data Foundation Models"_ surveys 2024–2025.
- **Notes**: niche but growing; Faisal is the IC anchor.

### 36. AI for Math / Theorem Proving
_Tags: hybrid_
- **What**: Lean/Isabelle autoformalization, AlphaProof-style RL for proofs.
- **Staff**: Kevin Buzzard (IC Maths, Lean community); DeepMind London.
- **Papers**: DeepMind AlphaProof / AlphaGeometry (Nature 2024); Lu et al. _"Survey on Deep Learning for Mathematical Reasoning"_ (ACL 2023).
- **Notes**: thesis-unfriendly in UK academia; industry-led.

---

## Human-facing & societal

### 37. Human-AI Interaction / HCI
_Tags: (thin UK CS)_
- **What**: UX of AI systems, AI-assisted writing, human-AI teaming.
- **Staff**: John Williamson (Glasgow); thin at top UK AI departments.
- **Papers**: Amershi et al. _"Guidelines for Human-AI Interaction"_ (CHI 2019); HCI + AI surveys 2024.
- **Notes**: skip unless HCI is your primary identity.

### 38. AI Ethics / Fairness / Pluralistic Alignment
_Tags: hybrid · phd_
- **What**: fairness metrics, cultural variation in AI, participatory + pluralistic alignment.
- **Staff**: Adrian Weller (Cam Turing), Hannah Rose Kirk (Ox), Hana Chockler (KCL), Miri Zilka (Cam).
- **Papers**: Barocas, Hardt, Narayanan _"Fairness and Machine Learning"_ (book, 2023); _"Pluralistic Alignment: A Survey"_ 2024; Kirk et al. NeurIPS 2025 construct-validity work.
- **Notes**: pairs with §8, §14, §42.

### 39. AI Policy / Governance
_Tags: hybrid_
- **What**: model evaluations for policy, risk frameworks, institutional AI safety.
- **Staff**: Oxford GovAI + Internet Institute; Leverhulme CFI (Cam); UK AISI.
- **Papers**: Bengio et al. _"International Scientific Report on the Safety of Advanced AI"_ (2024); GovAI/AISI policy papers.
- **Notes**: policy-PhD track, not CS-PhD — different hiring pipeline.

---

## ML Systems (thin UK academia)

### 40. ML Compilers & Kernels
_Tags: (industry-led)_
- **What**: XLA/Triton, FlashAttention-lineage kernels, GPU-kernel research.
- **Staff**: Paul Kelly (IC software systems); mostly industry (NVIDIA Cambridge, DeepMind infra).
- **Papers**: Dao et al. FlashAttention-2/3 (2023–2024); _"Survey of ML Compilers"_ (2024).
- **Notes**: industry-led; UK academic depth thin.

### 41. Distributed Training & Serving
_Tags: (industry-led)_
- **What**: pipeline/tensor/data parallelism, inference routing (PagedAttention, NVIDIA Dynamo).
- **Staff**: very thin UK academia; Microsoft Research Cambridge adjacent.
- **Papers**: _"Efficient LLM Inference Serving"_ (INLG 2025); NVIDIA Dynamo technical reports.
- **Notes**: skip for academic PhD.

---

## Interpretability & Explanation (bridges §8)

### 42. Explainable AI (XAI)
_Tags: hybrid · phd_
- **What**: post-hoc and intrinsic explanation methods — feature attribution (LIME, SHAP, Integrated Gradients), counterfactual explanations, concept-based explanations (TCAV, CBMs), argumentation-based XAI, attention interpretability. Adjacent to §8 but focused on **user-facing** explanations (not internal mechanisms).
- **Staff**: Francesca Toni + Francesco Leofante + Alessandra Russo (IC, argumentation + logic-based XAI), Mateja Jamnik (Cam, explanations for reasoning), Ricardo Silva (UCL, causal explanations), Adrian Weller (Cam, FAccT-adjacent), Hana Chockler (KCL, formal verification of explanations), Vaishak Belle (Ed, neurosymbolic explanations).
- **Papers**: Rudin _"Stop Explaining Black Box ML Models for High Stakes Decisions and Use Interpretable Models Instead"_ (Nature MI 2019); Linardatos et al. _"Explainable AI: A Review of ML Interpretability Methods"_ (Entropy 2021); Guidotti et al. _"A Survey of Methods for Explaining Black Box Models"_ (ACM CSUR 2018); recent _"Explainable AI for LLMs: A Survey"_ 2024.
- **Notes**: Imperial has unusual depth via Toni/Leofante/Russo — argumentation-based XAI is a distinctive UK strength. Pairs strongly with §8 (MI), §10 (neurosymbolic), §38 (fairness). Good PhD direction with clear supervision.

---

## PhD-fit summary

**Best bets — your shortlist:**
1. **§8 Alignment/Safety/MI** — UK world-class, clear CDTs, safety-career tailwind.
2. **§4 VLA** — Imperial Johns/Davison + HKU Ping Luo are globally competitive.
3. **§10 Neurosymbolic** — genuine UK depth, underbid field, thesis-scale open problems.
4. **§9 LLMs for Science (medical)** — AI4Health CDT, clinical data moat.
5. **§2 Agentic RL** — Foerster (Ox AIMS) or Tao Yu (HKU).

**High-leverage adjacencies to weave in:**
- **§19 Bayesian DL** (Cambridge MLG) — feeds §8 directly.
- **§22 Causal ML** (van der Schaar, Russell) — feeds §8 + §9.
- **§32 AI for Biology** (Liò, Deane, DeepMind) — extends §9.
- **§21 Geometric DL** (Bronstein) — feeds §32, §33.
- **§42 Explainable AI** (Toni, Leofante, Jamnik) — Imperial's hidden strength, bridges §8 + §10.

**Skip for UK/HK PhD:** §5 World Models, §12 Code Agents, §16 Dialogue, §36 Math/Theorem, §37 HCI, §40–41 ML Systems — industry-dominated or academically thin.

**Not currently recruiting:** Pontus Stenetorp (UCL, 25/26–26/27); David Krueger (on leave from Mila 2026); Zoubin Ghahramani (Cam academic leave).

**CDT routes to prioritize:** UKRI Safe & Trusted AI (IC+KCL), AI4Health (IC+KCL), Oxford AIMS, Edinburgh UKRI CDT in Responsible & Trustworthy NLP, StatML (IC+Ox), ELLIS, Cambridge MLG Advanced ML, Cambridge-Tübingen, Meta/UCL.
