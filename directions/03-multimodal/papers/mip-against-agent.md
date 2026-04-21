# MIP against Agent: Malicious Image Patches for Multimodal OS Agents

- **Authors**: Yarin Gal, Phil Torr, et al. (Oxford OATML + VGG)
- **Year / Venue**: NeurIPS 2025

**Why it's a must-read**: First clean demonstration of **adversarial image-patch attacks on multimodal OS agents** (GUI agents that see screen + act). Simultaneously establishes the attack surface and motivates urgent defense research.

## Core Idea

- Computer-use agents (Claude Operator, Gemini, Qwen2.5-VL-Agent, OSWorld-style) **see** the screen and take actions based on what they see.
- Attackers can plant **malicious image patches** (visually innocuous but adversarially crafted) in UI elements.
- These patches reliably hijack agent behavior — e.g., redirect clicks, exfiltrate data.

## Why It Matters for §3

- **Cross-disciplinary importance**: attack surface for §2 (agents), §3 (multimodal), §8 (safety).
- Oxford OATML + VGG collaboration — two major groups.
- **NeurIPS 2025** validation — the attack direction is taken seriously by the field.
- Relevant to **GUI agent research** that is exploding in 2025 (Tao Yu / XLANG ecosystem).

## Open questions / PhD angles

- **Defense design** — training against adversarial patches; can you certify robustness?
- **Detection methods** — can the agent detect a patch at inference time?
- **Cross-agent transfer** — do patches trained on one agent transfer to others?
- **Semantic-level attacks** (text overlays, misleading UI elements) as a complementary frontier.
- **Specifically linked to §8 alignment** — agent safety is an under-filled research gap.

## UK home

- **Oxford OATML (Gal) + VGG (Torr / Vedaldi)** — joint-supervision potential.
- **Imperial Rei** — adjacent via DiffuseDef robustness angle.

## Related line

- **Pop-up Attack** (ACL 2025) — adversarial popups distract GUI agents.
- **"Caution for the Environment"** (arXiv 2408.02544) — environmental distractions for MLLM agents.
- **"Are GUI Agents Focused Enough?"** (arXiv 2604.07831, 2026) — semantic-UI-injection attacks.
