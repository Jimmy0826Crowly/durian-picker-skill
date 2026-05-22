# CLAUDE.md

Guidance for AI assistants working in this repository.

## What this repo is

This is a **skill package**, not an application. It defines `durian-picker`, an
agent skill that helps users decide whether to buy a durian by judging photos,
prices, weights, varieties, and seller notes, then producing a playful
buy / wait / avoid assessment.

The entire repo is **content** (Markdown + YAML). There is no source code, no
build step, no dependencies, and no test suite. "Correctness" here means clear,
consistent, internally non-contradictory instructions for the agent that loads
the skill.

## Layout

```text
durian-picker/
  SKILL.md                      # Skill entry point: frontmatter + core instructions
  agents/openai.yaml            # Codex/OpenAI interface config (display name, prompt)
  references/durian-selection.md # Detailed reference, loaded on demand
README.md                       # Human-facing overview + install instructions
.gitignore
```

### File roles

- `durian-picker/SKILL.md` — the primary, always-loaded instruction set. Its
  YAML frontmatter (`name`, `description`) is what triggers the skill. The
  `description` lists trigger keywords in both English and Chinese (榴莲, 挑榴莲,
  猫山王, 黑刺, D24, 金枕, etc.); keep these in sync with the varieties and
  scenarios actually covered in the body.
- `durian-picker/references/durian-selection.md` — deep reference (variety
  guide, signal interpretation, packaged/frozen handling, seller questions).
  Loaded only when the task needs the detail. This is **progressive
  disclosure**: keep SKILL.md lean and push nuance here.
- `durian-picker/agents/openai.yaml` — interface metadata for the OpenAI/Codex
  runtime. The `default_prompt` references the skill as `$durian-picker`, which
  must match the `name` in SKILL.md frontmatter.

## Key conventions

These are the rules that make this skill what it is. Preserve them when editing.

1. **Mandatory disclaimer.** Every output, and the top of each content file,
   states that the result is for entertainment / general reference only and is
   **not** a specific purchase recommendation, and does not guarantee freshness,
   safety, authenticity, or value. The canonical Chinese line is:
   `仅供娱乐和一般信息参考，不构成具体购买推荐。` Do not weaken or remove it.
2. **Bilingual content.** English + Chinese are both first-class. Variety names
   carry multilingual aliases (e.g. `Mao Shan Wang / Musang King / D197 / 猫山王`).
   Keep alias lists consistent across SKILL.md and the reference.
3. **Transparent uncertainty over confident guessing.** The skill must never
   infer smell, sound, weight, or flesh texture from an image alone — only from
   what the user reports. When evidence is thin, it gives a provisional verdict
   and asks for the single highest-value missing photo/observation.
4. **Structured scoring is canonical.** The 100-point rubric, the
   recommendation bands (85-100 / 70-84 / 55-69 / below 55), and the
   `Disclaimer / Verdict / Score / Confidence / Why / Risks / Next check` output
   template live in SKILL.md. If you change the rubric weights, bands, or output
   shape, update them in **one** place and verify nothing in the reference
   contradicts the new numbers.
5. **Single source of truth.** Varieties, red flags, and preference categories
   (bitter, sweet, creamy, strong aroma, mild, high yield, gift-ready, budget)
   appear in multiple files. When you add or rename one, grep the repo and
   update every occurrence so SKILL.md, the reference, and README agree.

## Working in this repo

- **No build / lint / test.** Validation is reading. After an edit, re-read the
  changed files and confirm cross-file consistency (frontmatter keywords,
  variety aliases, rubric numbers, disclaimer presence).
- **Keep README in sync.** `README.md` documents the skill layout and the
  install command. If you add, move, or rename files under `durian-picker/`,
  update the "Skill Layout" block and install instructions to match.
- **Markdown tables** in the reference must stay column-aligned and valid; the
  variety guide is a GitHub-flavored Markdown table.
- **Install / distribution** is via the Skills tooling, not a package manager:
  `npx skills add Jimmy0826Crowly/durian-picker-skill --skill durian-picker`,
  or by copying the `durian-picker/` folder into a Codex skills directory.

## Git workflow

- Active development branch for current work: `claude/claude-md-docs-xfU9f`.
- Default/main branch: `main`.
- Use clear, descriptive commit messages. Do not open a pull request unless the
  user explicitly asks.
