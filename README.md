<div align="center">

<a href="https://www.frankx.ai/guides/agentic-web-architecture-2026">
  <img src="assets/readme/hero.webp" width="100%" alt="Mini Frank and a rust-coloured robot join two strips of metal under a lamp">
</a>

<h1>Awesome Agentic Funnel Design Skills</h1>

<p>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-111827?style=flat-square" alt="MIT License" /></a>
  <a href="https://github.com/frankxai/claude-skills-library"><img src="https://img.shields.io/badge/Built_on-SIP-10b981?style=flat-square" alt="Built on SIP" /></a>
  <a href="https://www.frankx.ai/guides/agentic-web-architecture-2026"><img src="https://img.shields.io/badge/2026_Guide-Agentic_Web-0ea5e9?style=flat-square" alt="2026 Guide" /></a>
  <a href="https://www.frankx.ai/agent-ready"><img src="https://img.shields.io/badge/Live_Diagnostic-frankx.ai%2Fagent--ready-0057ff?style=flat-square" alt="Live Diagnostic" /></a>
</p>

</div>

---

Every product page now serves two buyers: the human deciding whether to trust you, and the research agent summarizing your offer before they click. These five skills give your agent **verifiable entity markup, SSRF-safe diagnostics, honest waitlist validation, and fail-closed Polar/Whop checkout gates.**

## Quickstart

```bash
npx skills add frankxai/awesome-agentic-funnel-design-skills
```

## Funnel Pipeline at a Glance

<div align="center">
  <img src="assets/architecture-infographic.jpg" alt="The Honest Agentic Funnel: AEO/GEO, Diagnostic, DemandSignal, and Human Commerce" width="100%" />
</div>

## Included Skills

| Skill | What it builds | Verify |
|---|---|---|
| **[`aeo-geo-entity-authority`](skills/aeo-geo-entity-authority/SKILL.md)** | Canonical JSON-LD `@id` graphs, 40–75 word SSR answer blocks & RSC payload budgets | [Checklist](skills/aeo-geo-entity-authority/references/checklist.md) |
| **[`agentic-diagnostic-lead-magnets`](skills/agentic-diagnostic-lead-magnets/SKILL.md)** | Ungated 0–100 readiness diagnostic with pinned-DNS IPv4/IPv6 SSRF guards & hard deadlines | [Checklist](skills/agentic-diagnostic-lead-magnets/references/checklist.md) |
| **[`demand-signal-waitlist-funnels`](skills/demand-signal-waitlist-funnels/SKILL.md)** | Two-step progressive `DemandSignal` waitlists (`captured` + `qualified`), `PAID_PRICE_BANDS` & 30-day build/kill rules | [Checklist](skills/demand-signal-waitlist-funnels/references/checklist.md) |
| **[`polar-whop-human-gated-commerce`](skills/polar-whop-human-gated-commerce/SKILL.md)** | Polar & Whop BYOK digital products with idempotent SHA-256 `RELEASE_MANIFEST.json` & human checkout gates | [Checklist](skills/polar-whop-human-gated-commerce/references/checklist.md) |
| **[`autonomous-brand-org-ops`](skills/autonomous-brand-org-ops/SKILL.md)** | Lean `AGENTS.md`, `LOW_RISK_ALLOWLIST` + `FRANK_PATHS` fail-closed classifier & edge canaries | [Checklist](skills/autonomous-brand-org-ops/references/checklist.md) |

## External skills worth installing

Maintained by others, checked 2026-12-29. We read the licence and sampled the skill files; we did not measure any marketing result.

| Project | Licence | Reach for it when | Know before installing |
| --- | --- | --- | --- |
| [marketingskills](https://github.com/coreyhaines31/marketingskills) | MIT | You are improving signup, onboarding, pricing or paywall pages | The README carries disclosed sponsor listings |
| [claude-seo](https://github.com/AgriciDaniel/claude-seo) | MIT | You need technical SEO, schema or hreflang checks | Some extensions call paid APIs; includes a hook |
| [claude-blog](https://github.com/AgriciDaniel/claude-blog) | MIT | Several posts compete for one search intent | The paid data mode asks for approval first |
| [claude-ads](https://github.com/AgriciDaniel/claude-ads) | MIT | You are auditing paid campaigns and budget maths | Runs a bundled Python package |
| [seo-skills](https://github.com/everyinfra/seo-skills) | Apache-2.0 | You want SEO skills that come with their own test suite | Documented installer pipes curl to bash; includes a session hook |

Skills that scrape personal profiles or post in bulk were left out.

## Live References & Rubrics

- **Live References:** [`frankx.ai/agent-ready`](https://www.frankx.ai/agent-ready) · [`frankx.ai/guides/agentic-web-architecture-2026`](https://www.frankx.ai/guides/agentic-web-architecture-2026) · [`docs.starlightintelligence.ai/agentic-web-standard`](https://docs.starlightintelligence.ai/agentic-web-standard)
- **Rubric & Rankings:** [`rubrics/agent-readiness-2026-rubric.md`](rubrics/agent-readiness-2026-rubric.md) · [`rankings/agentic-funnel-architecture.md`](rankings/agentic-funnel-architecture.md)
- **Companion Catalog:** [`frankxai/awesome-agentic-webdesign-skills`](https://github.com/frankxai/awesome-agentic-webdesign-skills) · [`frankxai/claude-skills-library`](https://github.com/frankxai/claude-skills-library)

<details>
<summary>Local validation</summary>

```bash
node scripts/validate.mjs
```

</details>

The character artwork in this README is not covered by the repository license. See the [artwork notice](assets/readme/NOTICE.md).
