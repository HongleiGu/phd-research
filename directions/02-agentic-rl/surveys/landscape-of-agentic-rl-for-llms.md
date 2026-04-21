# The Landscape of Agentic Reinforcement Learning for LLMs: A Survey

- **Authors**: Zhang et al.
- **Year / Venue**: TMLR 2026 (with Survey Certification)
- **arXiv**: 2509.02547

**Why it matters here**: The canonical survey framing agentic RL as a paradigm shift from single-step RLHF MDPs to temporally extended, partially observable MDPs. Organizes the field around planning, tool use, memory, reasoning, self-improvement, and perception. Read cover-to-cover to frame §2.

## Core Framing

- Reframes RL-on-LLMs from **PBRFT** (single-turn, deterministic, reward-on-final-answer) to **Agentic RL** — LLMs as policies in multi-turn, partially observable **POMDPs** with dynamic environments, structured action spaces (text + tool/environment actions), and long-horizon credit assignment.
- Synthesizes 500+ papers into a two-axis taxonomy: **capabilities** × **task domains**, plus an environments/frameworks compendium.

## Current State — Capability View

- **Planning:** RL used either as an _external guide_ for search (MCTS + learned value heuristics, e.g., RAP, LATS) or as an _internal driver_ that directly updates the LLM's planning policy (ETO via DPO, VOYAGER, Planner-R1).
- **Tool use:** evolution from ReAct-style prompting → SFT on tool traces (Toolformer, AgentTuning) → outcome-driven **Tool-Integrated Reasoning (TIR)** trained with RL (ToolRL, ReTool, ARTIST, DeepEyes); now baseline in o3, Kimi K2, QwQ-32B, GLM Z1.
- **Memory:** moving from passive RAG stores toward RL-controlled memory — RL-guided retrieval (Memory-R1, Mem-α), token-level read/write policies (MemAgent, MEM1, ReSum), and latent memory tokens (MemoryLLM, MemGen).
- **Self-improvement:** three tiers — verbal self-correction (Reflexion, Self-Refine), RL-internalized self-correction (KnowSelf, SWEET-RL, DuPo), and full self-training loops (R-Zero, Absolute Zero, TTRL, SiriuS).
- **Reasoning:** split into fast/System-1 and slow/System-2 styles; RL-trained long-CoT models (o1, o3, R1, Qwen3) dominate slow reasoning, with hybrid fast-slow approaches as the open frontier.
- **Perception:** RL extending beyond text into vision (Visual-RFT, Vision-R1, R1-V), grounding-driven active perception (GRIT, Ground-R1, DeepEyes), tool-driven perception (VisTA, Pixel Reasoner), generation-driven perception (Visual Planning, GoT-R1), and audio (Omni-R1, EchoInk-R1).

## Current State — Algorithm View

- **PPO family** still the stability workhorse; **DPO family** sidesteps the reward model but is tied to static preference data; **GRPO family** (and derivatives: DAPO, GSPO, GMPO, Dr.GRPO, Step-GRPO, ProRL) has become the default for agentic RL thanks to critic-free group-relative advantages.

## Task Domains

- **Search/Research agents:** Search-R1, R1-Searcher, ReSearch, WebDancer, WebSailor, ASearcher on the open side; OpenAI Deep Research, Perplexity, Gemini DR, Kimi-Researcher on the closed side — closed systems still dominate BrowseComp.
- **Code agents:** outcome-reward RL (AceCoder, DeepCoder-14B, CURE, Absolute Zero) → iterative refinement → full software engineering (SWE-RL, DeepSWE, Qwen3-Coder).
- **Math agents:** informal (ToRL, 1-shot RLVR, Satori) and formal (DeepSeek-Prover, Kimina-Prover, Seed-Prover).
- **GUI agents:** progressing from RL-free (SeeAct) through static-screen RL (UI-R1, GUI-R1) to interactive environments (ZeroGUI, UI-TARS, DiGiRL).
- **Vision / embodied / multi-agent** and emerging domains like time-series, SQL, and scientific discovery all show rapid RL adoption. (embodied seems likee applicable to me, not robotics)

## Emerging Trends

- **Tool-integrated reasoning is becoming the default** rather than an add-on; theoretical work (ASPO) argues TIR breaks the "invisible leash" of pure-text RL.
- **Structured memory + RL** (temporal graphs, atomic notes, hierarchical graphs) is the next memory frontier.
- **Self-play and execution-grounded curricula** (Absolute Zero, Self-Evolving Curriculum, TTRL) point toward unbounded self-improvement without human labels.
- **Active visual cognition** — models that see, crop, zoom, sketch, and generate as steps of reasoning, not just caption.
- **Process rewards and segment-level preference learning** (EPO, AgentPRM, RLVMR, SDPO) replacing sparse trajectory-level rewards for long-horizon tasks.

## Open Challenges / Future Directions

- **Trustworthiness:** RL-trained agents inherit and sometimes amplify hallucination, reward hacking, and unsafe tool use — robustness and alignment lag capability gains.
- **Scaling agentic training:** long rollouts, multi-turn interactions, and tool calls make on-policy RL expensive; asynchronous training (ASearcher), group-based methods, and inference-aware optimizations are partial fixes, not solutions.
- **Scaling agentic environments:** realistic, verifiable, diverse environments are the key bottleneck — current benchmarks (SWE-bench, GAIA, BrowseComp, WebArena) are still far from covering real-world task distributions.
- **Temporal credit assignment** in long-horizon TIR remains largely unsolved — turn-level advantage methods (GiGPO, SpaRL) are nascent.
- **Meta-learning the reflection process itself** — learning _when_ and _how_ to self-correct, not just correcting.
- **Hybrid fast–slow reasoning** that adaptively allocates compute per problem without overthinking or underthinking.
- **RL for structured memory management** (insertion, pruning, abstraction over graphs) is essentially unexplored.
- **Mechanistic debate:** open question whether RL is genuinely teaching new capabilities or primarily sharpening behaviors already latent from pretraining.

The authors' thesis: RL is the mechanism that turns planning, memory, tool use, reasoning, and perception from brittle heuristic modules into adaptive, composable agentic behavior — and the field's scaling bottlenecks are now environments and credit assignment, not algorithms.

I have to say self-evolving RL seems interesting