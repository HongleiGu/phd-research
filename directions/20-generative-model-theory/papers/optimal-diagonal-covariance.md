# Improving Probabilistic Diffusion Models with Optimal Diagonal Covariance Matching

- **Authors**: Zijing Ou, Mingtian Zhang, Andi Zhang, Tim Z. Xiao, Yingzhen Li, David Barber
- **Year / Venue**: ICLR 2025 **Oral** (top 1.5%)

**Why it's a must-read**: Principled upgrade to diffusion sampling — gets **optimal diagonal covariance** via closed-form matching. Plug-in improvement with no architectural changes. Demonstrates how principled Bayesian / probabilistic thinking beats "just train harder".

## Core Idea

- Standard diffusion models use isotropic Gaussian reverse transitions (convenient, suboptimal).
- Derive **optimal diagonal covariance** matching by exact objective optimization.
- Plug-in to existing diffusion model — better sample quality, no retraining.
- Unifies with classical Bayesian / amortized inference theory.

## Why It Matters for §20

- Principled diffusion theory — not "new architecture" but better objective understanding.
- **ICLR Oral** signal (1.5% acceptance).
- **Imperial Yingzhen Li** — active supervisor with ongoing line.

## Open questions / PhD angles

- **Full covariance matching** — beyond diagonal.
- **Extension to flow matching** — equivalent theory on flow-based models.
- **Discrete diffusion covariance** — analogous theory for categorical distributions.
- **Uncertainty-aware sampling** — use learned covariance for OOD detection.

## Bridges

- §19 Bayesian DL — principled uncertainty in diffusion.
- §4 VLA — diffusion policies (π0) could benefit from principled covariance.
