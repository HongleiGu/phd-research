# Safety in Large Reasoning Models: A Survey

- **Authors**: ?
- **Year / Venue**: arXiv 2025
- **arXiv**: 2504.17704

**Why it matters here**: Reasoning models open new attack surfaces. Classic LLM safety work doesn't cover the specifics of long-CoT models — this survey fills that gap. Key reference point for anyone thinking about safety × §1 reasoning.

## Current State — New Attack Surfaces

- **Extended reasoning chains create new vulnerabilities** — o1, DeepSeek-R1, Qwen3 leverage multi-step reasoning, which attackers can poison or misdirect. Surface area is bigger than standard prompt injection.
- **Reasoning transparency paradox** — visible CoT traces are a capability win but also an attack target. Attackers manipulate intermediate steps to steer final answers.
- **RACE (Reasoning-Augmented Conversation) attacks**: reformulate harmful queries as benign reasoning problems — achieves up to **96% jailbreak success** on frontier reasoning models.
- **Deployment-stage risks** differ from standard LLM vulnerabilities — you can't just port RLHF-era safety mitigations and call it done.

## Taxonomies Proposed

### Attack dimensions
1. **Reasoning-chain poisoning** — injecting adversarial intermediate steps.
2. **Jailbreaks targeting extended reasoning context** (RACE family).
3. **Inference-time adversarial inputs** exploiting the longer decode horizon.
4. **Attacks on reasoning verifiability** — breaking the assumption that visible reasoning is faithful.

### Defense strategies
5. **Monitoring and interpretability of reasoning traces** (CoT monitors, SAE-based detection).
6. **Guard models** — inspect inputs + reasoning outputs in parallel.
7. **Training-time robustness** — safety-alignment-aware RL training.
8. **Reasoning-aware content filtering** — filters that understand intermediate-step semantics.

## Open Challenges

- **CoT monitorability** — Anthropic's Alignment Science finds reasoning models don't always verbalize their true reasoning. Using CoT as a safety monitor is fragile.
- **RACE-family attacks** — systematic characterization of "reformulate as reasoning" jailbreaks is just starting.
- **Inference-time defenses at scale** — guard-model pipelines add latency and compute; cost/effectiveness Pareto frontier is open.
- **Guard-model alignment** — the meta-problem: how do you align the alignment monitor?
- **Theoretical foundations** — what does "safety" even formally mean when the model has intermediate reasoning states?
- **Benchmark standardization** — no unified LRM safety benchmark; papers report different metrics.
- **Adversarial multi-turn robustness** — attacks that accumulate across many turns (vs. single-prompt) are under-studied.

## PhD angles

- **Faithful CoT via process rewards** — reward models that penalize non-faithful reasoning.
- **SAE-based RACE detection** — use mech-interp features to catch reformulation attacks.
- **Formal verification of reasoning-model safety properties** (Imperial Lomuscio fit).
- **Adversarial-robust reasoning training** (Imperial Rei fit — DiffuseDef lineage).
- **CoT monitor guard models** (Oxford Gal / AISI fit).
