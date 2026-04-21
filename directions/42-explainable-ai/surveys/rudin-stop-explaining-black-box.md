# Stop Explaining Black Box Machine Learning Models for High Stakes Decisions and Use Interpretable Models Instead

- **Author**: Cynthia Rudin (Duke)
- **Year / Venue**: Nature Machine Intelligence 2019
- **DOI**: 10.1038/s42256-019-0048-x
- **arXiv**: 1811.10154

**Why it matters here**: The **manifesto** that split XAI into "post-hoc explanation" vs. "intrinsically interpretable" camps. Forcefully argues: for high-stakes decisions (medicine, criminal justice, lending), don't use a black-box + explanation — use a model that's interpretable by construction.

## Core Argument

- **Post-hoc explanations can be misleading** — they approximate a complex model's behavior locally, but the approximation isn't guaranteed faithful.
- **Interpretable models often match black-box performance** on high-stakes tabular/structured data — the accuracy gap people assume exists often doesn't.
- **The "accuracy-interpretability trade-off" is largely a myth** for many domains; it's cultural preference for complex models, not a fundamental trade-off.
- **For high-stakes applications, interpretable-by-design should be the default** — compas/recidivism prediction, medical diagnosis, credit scoring.

## Key Framing

1. **Interpretable by design**: sparse linear models, rule lists, decision sets, small decision trees, generalized additive models.
2. **Post-hoc XAI (LIME, SHAP, attention maps)** — useful for debugging but not for deployment justification.
3. **High-stakes vs. low-stakes domains** — different interpretability requirements.
4. **Accuracy-interpretability trade-off**: exists for complex unstructured data (images, text); less so for tabular.
5. **Legal / ethical obligation** — right to explanation (GDPR) demands interpretability, not approximation.
6. **Model class matters** — some model classes are inherently interpretable; choose them when you can.

## Implications for the XAI Research Landscape

- **Reorients the field** — post-hoc XAI got much of the research attention in 2016-2019; Rudin argued this was misdirected effort.
- **Legitimizes interpretable-model research** as a distinct, important research area.
- **Critiques** saliency maps, LIME, SHAP as potentially misleading tools.
- **Sets up the field's ongoing tension** between post-hoc methods (LIME/SHAP/attribution) and intrinsic interpretability (rule lists, GAMs, interpretable neural nets).

## Open Questions

- **Can neural networks be made interpretable by design?** Concept Bottleneck Models, Neural Additive Models, Deep Concept Reasoner (Jamnik lineage) are attempts — partial success.
- **When is the "no trade-off" claim true vs. false?** For images/text/video, interpretability still costs.
- **Argumentation-based XAI** (Toni line) — a different path to interpretability-by-design.

## How to read it

Read it once carefully. Treat as the canonical contrarian voice in XAI. When someone says "just use SHAP", this paper is why that's often insufficient.

## UK angle

Rudin is at Duke (US), not UK. But the "interpretable-by-design" argument aligns with:
- **Imperial Toni / Russo / Leofante** — argumentation + logic-based XAI (interpretable by design).
- **Cambridge Jamnik** — Deep Concept Reasoner; neural-symbolic interpretable models.
- **Imperial Lomuscio** — verification over interpretable neural structures.
