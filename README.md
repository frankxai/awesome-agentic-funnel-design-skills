# Awesome Agentic Funnel Design Skills

Curated, evaluated skills, readiness rubrics, and verification checklists for **technical growth, answer-engine authority, SSRF-safe diagnostics, honest demand validation, and human-gated digital commerce**.

> Canonical upstream source: [`frankxai/claude-skills-library`](https://github.com/frankxai/claude-skills-library) (`MIT` licensed).

## Included Skills

| Skill | Funnel Stage | Verification |
|---|---|---|
| [`aeo-geo-entity-authority`](skills/aeo-geo-entity-authority/SKILL.md) | Canonical JSON-LD `@id` graphs, 40-75 word SSR answer blocks, RSC payload budgets | [Checklist](skills/aeo-geo-entity-authority/references/checklist.md) |
| [`agentic-diagnostic-lead-magnets`](skills/agentic-diagnostic-lead-magnets/SKILL.md) | Ungated 0-100 readiness diagnostic + `AGENT-READY-KIT` with DNS-pinned SSRF protection | [Checklist](skills/agentic-diagnostic-lead-magnets/references/checklist.md) |
| [`demand-signal-waitlist-funnels`](skills/demand-signal-waitlist-funnels/SKILL.md) | Two-step progressive `DemandSignal` waitlists with `PAID_PRICE_BANDS` & 30-day build/kill rules | [Checklist](skills/demand-signal-waitlist-funnels/references/checklist.md) |
| [`polar-whop-human-gated-commerce`](skills/polar-whop-human-gated-commerce/SKILL.md) | Polar & Whop BYOK digital products with idempotent SHA-256 `RELEASE_MANIFEST.json` & human gates | [Checklist](skills/polar-whop-human-gated-commerce/references/checklist.md) |
| [`autonomous-brand-org-ops`](skills/autonomous-brand-org-ops/SKILL.md) | Lean `AGENTS.md`, `LOW_RISK_ALLOWLIST` + `FRANK_PATHS` fail-closed classifier, edge canary probes | [Checklist](skills/autonomous-brand-org-ops/references/checklist.md) |

## Install

```bash
npx skills add frankxai/claude-skills-library --skill aeo-geo-entity-authority
npx skills add frankxai/claude-skills-library --skill agentic-diagnostic-lead-magnets
npx skills add frankxai/claude-skills-library --skill demand-signal-waitlist-funnels
npx skills add frankxai/claude-skills-library --skill polar-whop-human-gated-commerce
npx skills add frankxai/claude-skills-library --skill autonomous-brand-org-ops
```

## Rubrics & Rankings

- [Agent readiness 2026 rubric (0-100 + Pillar 6 safety gate)](rubrics/agent-readiness-2026-rubric.md)
- [Ranked agentic funnel architecture suite](rankings/agentic-funnel-architecture.md)
- [Machine-readable skill registry](registry/registry.json)

## Validate Locally

```bash
node scripts/validate.mjs
```

## License

MIT — see [LICENSE](LICENSE).
