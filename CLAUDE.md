# CLAUDE.md — MARMOR working guide

MARMOR is a modular fitness web app that helps people build their own fitness system. Philosophy: **the app adapts to the user, not the other way around.** Tagline (working): *Shape yourself.*

Read before substantial work:
- [PROJECT.md](PROJECT.md) — vision, principles, audience, the "System" concept
- [DESIGN.md](DESIGN.md) — visual language, tokens, contrast rules, geometry
- [ARCHITECTURE.md](ARCHITECTURE.md) — stack, data model, widget contract, decision log
- [ROADMAP.md](ROADMAP.md) — current phase, MVP scope, deferrals, open questions

## Current state

- Phase 0 (foundation) complete; **stack and dashboard layout model are PROPOSED, not yet approved.**
- No application code or dependencies yet. Do not scaffold or `npm install` until the stack is approved (check ARCHITECTURE.md §11 decision log).

## Working agreement

- The user is the product owner; Claude is a long-term dev partner (product, UX/UI, architecture, implementation).
- Iterate. Think before building. Explain significant decisions *before* making them; when a task is clear, just do it.
- Don't build features that haven't been discussed or justified. Check ROADMAP.md "Explicitly deferred" before adding scope.
- Don't silently change the product vision, palette roles or principles — propose, then update the docs.
- Keep docs current: when a decision is made, update the relevant doc and the decision log (ARCHITECTURE.md §11). Mark roadmap items as they complete.

## Git rules

- Remote: `https://github.com/IbexCreativeLabs/Marmor.git` (`origin`), default branch `main`.
- Commit locally as checkpoints when sensible. **Never push without explicit approval.**
- No destructive operations (reset --hard, force push, branch deletion, history rewrites) without explicit approval.
- Inspect files before overwriting or deleting them.
- Never commit secrets (`.env*`, credentials).

## Environment

- Windows 11, VS Code + Claude Code. Shells: PowerShell and Git Bash. Node 26, npm 11 (pnpm not installed).
- Keep all work inside `C:\Central\Projects\MARMOR`.

## Product guardrails (quick reference)

- No gamification (XP, badges, leaderboards, streak pressure). Progress, not points.
- Community = inspiration and adaptable systems, not comparison or vanity metrics.
- Beginner-legible, expert-capable: progressive disclosure.
- Every stat/chart must answer a real user question.
- Workout mode is mobile-first: one-handed, ≥48px targets, minimal typing.

## Design guardrails (quick reference)

- Colors via **semantic tokens only**, never raw hex in components.
- Accent roles: lime = activity/progress, violet = discovery/community, orange = primary action/rare emphasis.
- **Accents are fills, not text, on light surfaces** (lime/violet/orange fail contrast on `#FEF9F5`). Use charcoal text on accent fills, or `*-ink` tokens for accent text.
- Stepped (pixel) corners + hard offset "plinth" shadow for modules; avoid pill/rounded-SaaS look. Pixel motifs are subtle accents, never videogame aesthetics.
- 4px grain, 8px spacing base. Tabular numerals for all data. WCAG 2.2 AA, full keyboard support, `prefers-reduced-motion`.

## Architecture conventions (once scaffolded)

- TypeScript strict. Next.js App Router. Postgres via Drizzle. Zod for all input and widget config.
- Routes/components never query the DB directly — call `src/server/domain/*`, which scopes everything by the authenticated user.
- Canonical units in DB: kg, m, s. Convert at the UI edge.
- Widgets: one folder per widget in `src/widgets/`, defined via `defineWidget()` (type, version, sizes, configSchema, defaultConfig, migrate, load, Component). Register in `registry.ts`. Never rename a widget `type`; bump `version` + add `migrate` when config changes.
- Each widget renders in its own Suspense + error boundary; one widget failing must never break the dashboard.
- Every data view needs loading (shape-matched skeleton), empty, and error states.
- Pure logic (stats, units, migrations) lives in `src/lib` / domain and is unit-tested.
