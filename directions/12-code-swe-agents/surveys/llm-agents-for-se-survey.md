# Large Language Model-Based Agents for Software Engineering: A Survey

- **Authors**: (FudanSELab — Junjie Wang et al.)
- **Year / Venue**: arXiv 2024 (updated Dec 2025); ACM TOSEM
- **arXiv**: 2409.02977
- **Repo**: [github.com/FudanSELab/Agent4SE-Paper-List](https://github.com/FudanSELab/Agent4SE-Paper-List)

**Why it matters here**: Covers the **SWE-agent era** specifically — Devin, Agentless, SWE-RL, autonomous repo agents. Where 2308.10620 (Hou et al.) surveys LLMs-for-SE broadly, this focuses on the _agentic_ generation.

## Current State (2025)

- **Multi-capability systems** — LLM agents now substantially extend LLM versatility via external tool use, file-system access, test execution, git integration. The agentic layer is real, not vaporware.
- **Human-agent collaboration** as an explicit design axis — full autonomy vs. human-in-the-loop trade-off.
- **Breadth of application** — 124 papers across code gen, testing, debugging, program repair, requirements, design. Agents are mainstream.
- **Benchmark saturation on SWE-bench** is driving new suites (SWE-Bench Pro, Spider2-V, LiveCodeBench) for longer-horizon tasks.

## Taxonomy (two perspectives)

### SE perspective
1. Code generation
2. Testing / test generation
3. Debugging / bug fixing / program repair
4. Requirements + design
5. Maintenance (refactoring, migration, documentation)
6. Security (vulnerability detection / fix)

### Agent perspective
7. Architectural patterns — solo vs. multi-agent, planner-critic, ReAct-style
8. Tool use — git, IDEs, test runners, documentation
9. Reasoning strategies — CoT, RAG, iterative refinement loops
10. Collaborative paradigms — specialist-agent teams for interdependent subtasks

## Open Challenges

- **Planning scalability** — long-horizon SE tasks (multi-file refactors, migration) require coherent planning over dozens of steps; current agents lose context.
- **Multi-agent coordination** — synchronization, conflict resolution, communication overhead. Expensive in token + latency.
- **Benchmark saturation** — SWE-bench ≠ real engineering; ground-truth validation hard; SWE-Bench Pro and successors aim to close this gap.
- **Tool grounding** — reliably mapping agent outputs to IDE/repo actions; handling API errors, version drift, library changes.
- **Context-window management** — large codebases don't fit; retrieval + compression strategies are ad-hoc.
- **Human oversight models** — when should agents solicit help? Interrupt for clarification? Largely unspecified.
- **Generalization** — transfer from benchmark tasks to novel workflows is weak; cross-language, cross-framework.

## Reference landmarks

- **Devin** (Cognition) — first commercial autonomous SWE agent.
- **Agentless** (arXiv 2407.01489) — argues structured pipelines beat agentic frameworks on SWE-bench.
- **SWE-RL** (Meta) — RL fine-tuning on SWE trajectories.
- **SWE-Bench Pro** (arXiv 2509.16941, Nov 2025) — harder, long-horizon variant.

## PhD angles (given industry domination)

- **Formal verification of agent-generated code** (bridges §8, §10 neurosymbolic).
- **Benchmarks that expose real-world complexity** — SWE-bench's successor is an open niche.
- **Agent-less vs. agentic trade-off theory** — when is structured better than agentic?
- **Human-in-the-loop interaction models** — principled UX research (bridges §37).
- **Security / safety of code agents** — industry moves fast, safety lags (bridges §8).
