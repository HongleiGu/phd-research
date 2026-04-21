# Uncertainty-Aware Step-wise Verification with Generative Reward Models (ICL view)

- **Authors**: Lukas Aichberger et al. (Oxford OATML)
- **Year / Venue**: 2025

**Why it's a must-read (from §25 angle)**: ICL + uncertainty as a combination. Shows that step-wise verification is hard because **reward models themselves exhibit uncertainty** — and this is a fundamentally Bayesian / ICL-theoretic question (when does the model know it doesn't know?).

## Why It Matters for §25

- ICL theory doesn't currently have a principled account of **uncertainty in demonstrations** — when examples imply contradictory tasks, what does the model do?
- This paper operationalizes that at the reward-model level, which is mechanistically informative.
- Pairs ICL uncertainty with reward-model uncertainty — both are under-theorized.

## Open questions / PhD angles

- **ICL uncertainty as mechanism** — can you detect when a model isn't sure which task is being demonstrated?
- **Abstention-ICL** — models that refuse to perform ICL when demonstrations are ambiguous.
- **Bayesian-ICL** — explicit Bayesian treatment of ICL as task-distribution inference + task identification.

## Bridges

- §19 Bayesian DL — primary direction.
- §1 reasoning — PRM reliability for reasoning.
- §8 alignment — uncertainty as a safety signal.

_See §1 and §8 for more focused notes._
