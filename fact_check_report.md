# Fact-Check Report
**Article Topic**: AutoResearch and LLM Self-Improvement
**Date of Check**: 2026-03-27

---

## Verified Claims

**Claim**: Andrej Karpathy is from Slovakia
**Status**: VERIFIED
**Source**: https://en.wikipedia.org/wiki/Andrej_Karpathy
**Notes**: Karpathy was born on October 23, 1986, in Bratislava, Slovakia. He is a Slovak-Canadian computer scientist who moved to Toronto with his family at age 15.

---

**Claim**: Karpathy got his bachelor's degree at the University of Toronto
**Status**: VERIFIED
**Source**: Wikipedia – Andrej Karpathy; AquariusAI
**Notes**: BSc at the University of Toronto in 2009, double major in Computer Science and Physics, minor in Mathematics. He also holds an MSc from UBC (2011).

---

**Claim**: Karpathy got his PhD at Stanford University in Computer Science
**Status**: VERIFIED
**Source**: https://cs.stanford.edu/people/karpathy/
**Notes**: PhD awarded in 2015. Dissertation: "Connecting Images and Natural Language."

---

**Claim**: His PhD advisor was famous in the field of computer vision (possibly Fei-Fei Li)
**Status**: VERIFIED
**Source**: Wikipedia – Andrej Karpathy; Wikipedia – Fei-Fei Li
**Notes**: Advisor was Fei-Fei Li — creator of ImageNet (14M+ labeled images), which catalyzed the deep learning revolution. Stanford professor and co-director of Stanford's Human-Centered AI Institute.

---

**Claim**: Karpathy worked at Tesla on self-driving car research (Autopilot)
**Status**: VERIFIED
**Source**: https://www.cnbc.com/2022/07/13/tesla-ai-leader-andrej-karpathy-announces-hes-leaving-the-company.html
**Notes**: Director of AI from June 2017 to July 2022, leading the computer vision team for Autopilot / FSD.

---

**Claim**: AutoResearch is a Python tool that allows AI to autonomously improve existing large language models
**Status**: VERIFIED
**Source**: https://github.com/karpathy/autoresearch; https://www.marktechpost.com/2026/03/08/andrej-karpathy-open-sources-autoresearch-a-630-line-python-tool-letting-ai-agents-run-autonomous-ml-experiments-on-single-gpus/
**Notes**: Open-sourced ~March 7–8, 2026. An AI agent runs propose-train-evaluate cycles autonomously on a single GPU. Ran 50 experiments overnight and 700 over 2 days in demos.

---

**Claim**: Shopify founder Tobi Lütke applied AutoResearch-like approach to improve Liquid template language (~53% faster)
**Status**: VERIFIED
**Source**: https://simonwillison.net/2026/Mar/13/liquid/; https://awesomeagents.ai/news/shopify-ceo-ai-agent-liquid-engine-53-faster/
**Notes**: Mid-March 2026. Used autoresearch.md + autoresearch.sh setup with "Pi" as coding agent, ~120 automated experiments across 93 commits. Result: 53% faster parse-and-render, 61% fewer object allocations.

---

**Claim**: Karpathy is interested in AI and education, creating tutorials on building language models from scratch
**Status**: VERIFIED
**Source**: https://karpathy.ai/zero-to-hero.html; https://techcrunch.com/2024/07/16/after-tesla-and-openai-andrej-karpathys-startup-aims-to-apply-ai-literacy-to-education/
**Notes**: "Neural Networks: Zero to Hero" YouTube series (since Aug 2022). Founded Eureka Labs (AI education startup) in July 2024.

---

## Contradicted Claims

**Claim**: Karpathy was involved in the early versions of ChatGPT
**Status**: CONTRADICTED
**Evidence**: Karpathy left OpenAI in 2017 — five years before ChatGPT launched (November 2022). He rejoined in February 2023 (post-launch) and contributed to GPT-4 work, then left again in February 2024. He is correctly called an "OpenAI co-founder" but NOT involved in ChatGPT development.
**Source**: Wikipedia – Andrej Karpathy; https://techcrunch.com/2024/02/13/andrej-karpathy-is-leaving-openai-again-but-he-says-there-was-no-drama/
**Load-bearing?**: YES — Suggested fix: "OpenAIの共同創業者（2015〜2017年）であり、2023年に復帰してGPT-4の改善に貢献した"

---

**Claim**: AutoResearch is "a few hundred lines" of Python
**Status**: CONTRADICTED (minor)
**Evidence**: The tool is specifically ~630 lines. "A few hundred" understates the actual size.
**Source**: https://x.com/karpathy/status/2030371219518931079
**Load-bearing?**: NO — Replace with "約630行"

---

## Summary

| | Count |
|---|---|
| Total claims checked | 9 |
| Verified | 7 |
| Contradicted (substantive) | 1 |
| Contradicted (minor) | 1 |
| Unverified | 0 |

**Load-bearing issues**:
1. **"ChatGPTの初期バージョン関与"** — LOAD-BEARING。要修正。正しくはOpenAI共同創業者（2015-2017）+ GPT-4貢献（2023-2024）。
2. **"数百行"** — NOT load-bearing。正しくは約630行。
