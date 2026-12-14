# Repository Instructions

This repository is the standalone open-source curation and skill distribution mirror for agentic funnel engineering, answer-engine authority, diagnostic lead magnets, and human-gated commerce skills.

## Scope & Canonical Authority

- **Canonical skill source**: `frankxai/claude-skills-library` (`free-skills/<slug>`)
- **Audience**: external technical founders, growth engineers, and coding agents building honest, SSRF-safe, human-gated funnels (`MIT` license).
- Keep edits public-safe: zero private repository URLs, internal strategy notes, or secrets.

## Validation

Run before every commit or PR:

```bash
node scripts/validate.mjs
```

## Skill Hygiene

- Every `skills/<slug>/SKILL.md` must carry valid YAML frontmatter (`name` matching folder, `description`, `license`, `metadata.version`), `references/checklist.md`, and `evals/`.
- Never include dollar-sign followed by a digit in any `SKILL.md` file (use `USD 67` / `EUR 149`).
- Keep `registry/registry.json` in exact 1-to-1 parity with `skills/`.
