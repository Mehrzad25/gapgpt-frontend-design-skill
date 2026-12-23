<div align="right">

**🌐 Languages:** English (this page) · [فارسی](README.fa.md)

</div>

# Frontend Design — GapGPT Skill

Guidance for distinctive, intentional visual design when building new UI or reshaping an existing one. Helps with aesthetic direction, typography, and making choices that don't read as templated defaults.

> **A GapGPT skill** — This package distributes Anthropic's official [`frontend-design`](https://www.skills.sh/anthropics/skills/frontend-design) skill for use in [GapGPT](https://gapgpt.ir). The skill itself is unchanged (see "Attribution & upstream version" below); only the surrounding documentation — GapGPT installation instructions in English and Persian — was added for this repository.

This skill helps a design avoid looking templated or generic. Instead, it makes deliberate, opinionated choices about palette, typography, and layout that are grounded in the subject matter, audience, and primary job of the product.

## Installation (GapGPT)

1. Download `SKILL.md` (or the whole `frontend-design` folder) from this repository.
2. In GapGPT, upload the skill as a file:
   - Go to Skills and choose "Add a new skill", then select the file (in versions that support skill uploads), or
   - Start your message with: "Activate `SKILL.md` as a skill"
3. The skill name in the file's frontmatter is `frontend-design`; keep that name when installing.
4. Once installed, ask for a design like this:

   "Using the frontend-design skill, design a ... page"

## When this skill is used

- A new page or interface is requested, or an existing interface is being redesigned
- The user emphasizes a distinct visual identity, typography, color palette, or layout
- A previous output looked like a ready-made, generic template

## File structure

```
frontend-design/
├── SKILL.md       # Main skill body (installable in GapGPT)
├── LICENSE.txt    # Apache License 2.0 (Anthropic)
├── NOTICE         # Copyright & attribution for this GapGPT packaging
├── README.md      # This file — English (main)
└── README.fa.md   # Persian translation
```

## Attribution & upstream version

Anthropic's [`frontend-design`](https://www.skills.sh/anthropics/skills/frontend-design) skill, distributed with GapGPT-specific packaging/documentation (skill content unchanged).

This package tracks the following upstream version:

- **Repository:** [`anthropics/skills`](https://github.com/anthropics/skills)
- **Path:** `skills/frontend-design/`
- **Last upstream change to `SKILL.md`:** commit [`41bbe19d1a1a7eaab5e7bb9050a417e5c6cffc8f`](https://github.com/anthropics/skills/commit/41bbe19d1a1a7eaab5e7bb9050a417e5c6cffc8f) (2026-09-03) — "Update frontend-design skill to avoid generic design defaults (#1713)"
- **`SKILL.md` blob (git):** `a5333457c414d20d625f307df945842c0952ecc3`
- **Content check:** the bundled `SKILL.md` is byte-identical to upstream `main` at the time of packaging (SHA-256 `d91970639e9f5c37682ac7ab60094d35f1c7c1f38d731bd56396563aee10c1d3`); No changes were made to the skill's instructions; only GapGPT packaging/documentation (this README, in two languages, plus `NOTICE`) is added on top.

When upstream publishes a newer version, update this section and re-check `SKILL.md`/`LICENSE.txt` against upstream before releasing.

## License

Apache License 2.0 — see `LICENSE.txt` for the full text. This skill is based on Anthropic's `frontend-design` skill, distributed under the Apache License 2.0.
