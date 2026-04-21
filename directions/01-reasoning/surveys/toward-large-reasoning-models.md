# Toward Large Reasoning Models: A Survey of Reinforced Reasoning

- **Authors**: ?
- **Year / Venue**: Patterns (Cell Press), Oct 2025
- **arXiv**: verify

**Why it matters here**: The most rigorous synthesis of RL-induced reasoning post-DeepSeek-R1. Recommended cover-to-cover starting point for §1.

### 1) Training-time (learning to reason)

- Use **reinforcement learning (RL)** to:
    - Generate and refine reasoning trajectories via trial-and-error
    - Improve correctness of multi-step reasoning
- Automatically create **high-quality reasoning data** instead of relying only on human annotations

---

### 2) Test-time scaling

- Let models **“think longer” at inference time**:
    - More tokens → better reasoning accuracy
- Introduces a trade-off:
    - **Compute vs. accuracy** (longer reasoning = more cost)

---

### 3) Data construction

- Methods to build datasets of reasoning steps:
    - Synthetic generation (self-play, self-improvement)
    - Filtering and selecting high-quality reasoning traces

## Challenges & open problems

- **Efficiency**: reasoning is computationally expensive
- **Data quality**: noisy or incorrect reasoning chains
- **Evaluation**: hard to measure true reasoning ability
- **Safety & reliability**: reasoning steps can be misleading or incorrect
- **Scalability limits**: balancing performance vs. cost

- The field is shifting from:
    - **“predict next token” → “learn to reason step-by-step”**
- Future progress likely depends on:
    - Better RL training
    - Smarter inference-time reasoning
    - Scalable ways to generate reasoning data