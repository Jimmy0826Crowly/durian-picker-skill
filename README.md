# Durian Picker Skill

`durian-picker` is a Codex skill for playful durian selection assistance. It helps inspect durian photos, compare varieties, score visible buying signals, and produce a structured buy / wait / avoid style assessment.

## Disclaimer

**仅供娱乐和一般信息参考，不构成具体购买推荐。**

This skill does not guarantee freshness, food safety, authenticity, price fairness, ripeness, seller reliability, or final eating quality. Users should make their own purchase decisions after checking smell, texture, weight, seller policy, and local market conditions.

## What It Does

- Reviews whole durian, opened durian, frozen durian, and packaged durian photos.
- Scores visible signals such as shell condition, seams, stem, cracks, flesh quality, and defect risk.
- Matches common preferences such as sweet, bitter, creamy, mild, strong aroma, high yield, gift-ready, or budget.
- Covers common varieties including Golden Pillow, Mao Shan Wang, Black Thorn, D24, XO, and Red Prawn.
- Produces a concise verdict with confidence, risks, and the next best inspection step.

## Skill Layout

```text
durian-picker/
  SKILL.md
  agents/openai.yaml
  references/durian-selection.md
```

## Install

From this repository:

```bash
npx skills add Jimmy0826Crowly/durian-picker-skill --skill durian-picker
```

Or copy the `durian-picker` folder into your Codex skills directory.
