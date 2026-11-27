# MARMOR — Architecture

Status: **PROPOSED — awaiting approval.** Nothing has been installed yet. Sections marked *(decision)* need sign-off before scaffolding. Once approved, update the status and the decision log (§10).

---

## 1. Requirements that drive the architecture

| Requirement | Architectural implication |
|---|---|
| Responsive web app, mobile-critical logging | Fast client interactions, installable (PWA), resilient to bad gym connectivity |
| User accounts, private fitness data | Server-side auth, strict per-user authorization, health-adjacent privacy |
| Relational fitness data (sessions → exercises → sets) | Relational database with strong integrity and aggregation queries |
| Flexible, user-configured dashboards | Document-shaped config (JSON) with schema validation and versioning |
| Future sharing, copying, remixing | Configs must be portable, self-contained snapshots with lineage |
| Extensible widget set | A stable widget contract + registry; widgets are plugins, not special cases |
| Public share pages later | Server rendering for link previews and discoverability |
| Small team, iterative MVP | One deployable, one language, minimal infrastructure |

## 2. Recommended stack *(decision)*

| Layer | Choice | Why |
|---|---|---|
| Language | **TypeScript** (strict), end to end | One language across UI, server, schemas and widget contracts. |
| Framework | **Next.js (App Router), React** | Server Components stream each dashboard widget independently; server actions/route handlers remove the need for a separate API service in MVP; SSR available for future public share pages. Largest ecosystem for the UI libraries we need. |
| Database | **PostgreSQL** | Relational integrity for training data, strong aggregates/window functions for stats, `JSONB` for dashboard/widget configs. Portable across hosts. |
| ORM / migrations | **Drizzle ORM + drizzle-kit** | SQL-close, type-safe, lightweight, plain SQL migrations under version control. |
| Auth | **Better Auth** (self-hosted library, data in our Postgres) | No per-user vendor cost or lock-in; email + OAuth; sessions in our DB. Alternatives: Supabase Auth (if we choose Supabase as host), Clerk (fast but vendor-locked, paid at scale). |
| Validation | **Zod** | Single source of truth for form input, server action input, and widget config schemas. |
| Styling | **Tailwind CSS v4 + CSS custom properties** for design tokens | Tokens in `tokens.css` (semantic, themeable); Tailwind for layout speed. Stepped corners/plinth as small utilities. |
| Accessible primitives | **React Aria Components** (unstyled) | Best-in-class accessibility (keyboard, focus, screen readers) with zero imposed visual style — essential for a distinctive design. |
| Dashboard drag & drop | **dnd-kit** | Sortable lists/grids with keyboard sensors and screen-reader announcements. |
| Charts | **visx** or hand-rolled SVG for sparklines *(evaluate in Phase 2)* | Low-level, fully styleable to our geometry; avoids "default chart library look". |
| Client state | React state + **Zustand** (persisted to IndexedDB) for the active workout session only | Local-first logging; everything else stays server-driven. |
| Testing | **Vitest** (units: stats, units, migrations), **Playwright** (critical flows: log a workout, edit dashboard) | |
| Hosting | **Vercel** (app) + managed Postgres (**Neon** or **Supabase**) *(decision)* | Zero-ops for MVP; Postgres stays portable. |
| Package manager | **npm** (already installed) | Single app; no monorepo needed yet. |

### Alternatives considered

- **Vite SPA + separate API (e.g., Hono/NestJS):** cleaner client/server split, but two deployables and no SSR for share pages. Revisit if a native app needs a public API — mitigated by keeping domain logic framework-agnostic (§4).
- **SvelteKit:** excellent, but smaller ecosystem for accessible primitives, drag & drop and charts.
- **Supabase as full backend (Auth + RLS + client SDK):** fastest start, but pushes authorization into RLS policies and couples the client to the vendor SDK. Using Supabase *only as Postgres host* remains a good option.
- **Native mobile app:** deferred. PWA first; revisit after MVP based on logging UX feedback.
- **Forking an existing open-source fitness app:** see §9.

## 3. High-level architecture

```
Browser (desktop / mobile PWA)
 ├─ React Server Components ── render dashboard, history, library (server data)
 ├─ Client components ──────── workout mode, dashboard edit mode, forms
 │    └─ Active session store (Zustand → IndexedDB)  ⇄  sync via server action
 │
Next.js server
 ├─ app/ routes, server actions, route handlers   (thin: auth + validate + call domain)
 ├─ server/domain/                                 (business logic, framework-agnostic)
 │    workouts · exercises · stats · dashboards · goals · sharing(later)
 ├─ server/auth/  (Better Auth)
 └─ server/db/    (Drizzle schema, queries, migrations, seed)
        │
PostgreSQL (relational data + JSONB configs)
```

**Rule:** routes and components never query the DB directly; they call `server/domain`, which enforces ownership on every operation.

## 4. Proposed project structure

```
MARMOR/
├─ src/
│  ├─ app/                      # Next.js routes
│  │  ├─ (marketing)/           # landing page (later)
│  │  ├─ (app)/                 # authenticated app shell
│  │  │  ├─ dashboard/
│  │  │  ├─ workout/            # active session (workout mode)
│  │  │  ├─ history/
│  │  │  ├─ exercises/
│  │  │  ├─ templates/
│  │  │  ├─ progress/
│  │  │  └─ settings/
│  │  └─ api/                   # route handlers (auth, sync)
│  ├─ components/ui/            # design-system primitives (Button, WidgetFrame, …)
│  ├─ features/                 # feature-specific UI: dashboard, workouts, exercises, progress
│  ├─ widgets/                  # widget registry + one folder per widget
│  │  ├─ registry.ts
│  │  ├─ contract.ts            # WidgetDefinition type, defineWidget()
│  │  └─ weekly-activity/       # definition.ts, Widget.tsx, data.ts, settings schema
│  ├─ server/
│  │  ├─ db/                    # schema/, migrations/, seed/
│  │  ├─ domain/                # services; no React/Next imports
│  │  └─ auth/
│  ├─ lib/                      # units, dates, stats formulas (pure, unit-tested)
│  └─ styles/                   # tokens.css, globals.css
├─ tests/e2e/
├─ public/
└─ *.md                         # PROJECT, DESIGN, ROADMAP, ARCHITECTURE, CLAUDE
```

## 5. Data model (initial)

Conventions: UUID primary keys; `created_at`/`updated_at` everywhere; **weights stored in kg, distances in m, durations in s** (convert at the UI edge); soft ownership via `owner_id` (null = system-provided).

### Exercise library
```
muscles(id, slug, name, region)
equipment(id, slug, name)
exercises(id, slug, name, owner_id?, visibility, category, tracking_type,
          mechanic?, difficulty?, instructions (markdown), media (jsonb),
          variation_of_id?, aliases text[])
exercise_muscles(exercise_id, muscle_id, role: primary|secondary)
exercise_equipment(exercise_id, equipment_id)
```
- `tracking_type` drives the logging UI: `weight_reps | reps | duration | weight_duration | distance_duration`. This keeps cardio/mobility/bodyweight possible without schema changes.
- System exercises (`owner_id = null`) are seeded; user exercises are private by default.

### Training
```
templates(id, owner_id, name, description, source_template_id?, visibility)
template_exercises(id, template_id, exercise_id, position, target_sets,
                   target_reps_min?, target_reps_max?, target_rest_s?, notes)
routines(id, owner_id, name, schedule jsonb)          -- ordered/weekly set of templates (Phase 2+)
workout_sessions(id, owner_id, template_id?, name, started_at, ended_at?,
                 notes, client_id unique)              -- client_id = idempotent sync key
session_exercises(id, session_id, exercise_id, position, superset_group?, notes)
sets(id, session_exercise_id, position, kind: warmup|working|drop|failure,
     weight_kg?, reps?, duration_s?, distance_m?, rpe?, rest_s?, completed_at?)
```

### Progress
```
personal_records(owner_id, exercise_id, metric, value, set_id, achieved_at)
   -- metric: max_weight | est_1rm | max_reps | max_volume_session
   -- materialized on session finish; recomputable from sets
body_measurements(id, owner_id, kind, value, measured_at)   -- kind: bodyweight, waist, …
goals(id, owner_id, kind, exercise_id?, target_value, target_date?, status)
profiles(user_id, display_name, unit_system, experience_level,
         training_focus text[], weekly_availability, equipment_access text[])
```

### Dashboards
```
dashboards(id, owner_id, name, is_default, config jsonb, config_version,
           source_dashboard_id?, visibility)
```

### Community (post-MVP, schema reserved conceptually — not built in MVP)
```
shared_systems(id, owner_id, title, description, tags, snapshot jsonb,
               source_system_id?, published_at)
```
A **snapshot** is a self-contained bundle (dashboard config + templates + any referenced custom exercises), so copying never depends on the original author's live data. `source_*_id` columns preserve remix lineage.

## 6. Dashboard & widget system

### 6.1 Layout model *(decision)*

**Recommendation: ordered flow with discrete sizes**, not free x/y positioning.

```jsonc
// dashboards.config (JSONB), validated by Zod on every write
{
  "version": 1,
  "widgets": [
    { "id": "w_1", "type": "weekly-activity", "typeVersion": 1, "size": "M",
      "config": { "weeks": 4 } },
    { "id": "w_2", "type": "personal-records", "typeVersion": 1, "size": "L",
      "config": { "exerciseIds": ["…"], "metric": "est_1rm" } }
  ],
  "mobileOrder": ["w_2", "w_1"]   // optional override; defaults to widget order
}
```

- Sizes map to grid spans: `S`=1×1, `M`=2×1, `L`=2×2, `W`=4×1, `XL`=4×2 (desktop grid of 4 or 8 columns).
- Rendering uses CSS Grid with `grid-auto-flow: dense`; order + size is all we store.
- **Why:** responsive for free (columns collapse, order is preserved), trivially keyboard-accessible ("move up/down", "change size"), robust when shared to a different screen, simple to validate and migrate. Matches the design language of discrete, cut slabs.
- **Trade-off:** less pixel-precise placement than a free-form grid (e.g., react-grid-layout). If users need exact placement later, the config can be extended to optional `x/y` per breakpoint without breaking existing dashboards (`version: 2` migration).

### 6.2 Widget contract

```ts
defineWidget({
  type: "weekly-activity",          // stable id, never renamed
  version: 1,                       // bump when config shape changes
  meta: { title, description, category, icon },
  sizes: ["S", "M", "W"],
  defaultSize: "M",
  configSchema: z.object({ weeks: z.number().int().min(1).max(12) }),
  defaultConfig: { weeks: 4 },
  migrate: (config, fromVersion) => config,  // upgrade old/shared configs
  load: async (ctx, config) => data,         // server-side data loader (scoped to ctx.userId)
  Component: ({ data, config, size }) => …,  // renders each allowed size
  Settings?: CustomSettingsComponent,        // optional; default form generated from schema
});
```

- **Registry:** `widgets/registry.ts` maps `type → definition`. Adding a widget = adding a folder + one registry line. No dashboard code changes.
- **Isolation:** each widget renders inside its own `Suspense` + error boundary. A failing or unknown widget shows a calm "unavailable" module; the dashboard never breaks.
- **Data loading:** in view mode, widget `load()` functions run server-side in parallel and stream independently. Loaders share cached domain queries to avoid N duplicate queries.
- **Versioning:** on read, each widget's config is migrated to the current version and validated; invalid configs fall back to defaults (with the original preserved for debugging).
- **Presets:** stored as code-defined dashboard configs (`dashboards/presets/*.ts`), e.g. *Starter*, *Strength Builder*, *Minimal*. Choosing a preset copies it into the user's dashboard.

### 6.3 Candidate MVP widgets

| Widget | Answers the question | Sizes |
|---|---|---|
| Start workout / Quick start | "What am I doing today?" | S, M, W |
| Weekly activity | "Am I training consistently?" | M, W |
| Recent workouts | "What did I do last time?" | M, L |
| Personal records | "Am I getting stronger?" | M, L |
| Exercise progression (chart) | "How is this lift developing?" | L, W, XL |
| Training volume | "How much work am I doing?" | M, L, W |
| Bodyweight / measurement trend | "How is my body changing?" | M, L |
| Note | "What do I want to remember?" | S, M, L |

Exact MVP set to be confirmed — see ROADMAP.md.

## 7. Workout logging architecture

- The **active session lives client-side** (Zustand persisted to IndexedDB) so logging is instant and survives refreshes, tab kills and dead zones.
- Changes sync to the server opportunistically (debounced) and definitively on *Finish*. `workout_sessions.client_id` makes sync **idempotent**; re-sending never duplicates.
- On finish, the server recomputes personal records for affected exercises.
- Previous performance for each exercise is prefetched at session start to prefill sets.
- Full offline (service worker caching of the app shell and exercise library) is Phase 3 — the local-first session store is the MVP foundation for it.

## 8. Security & privacy

- **Authentication:** Better Auth, httpOnly secure cookies, CSRF protection for mutations.
- **Authorization:** every domain function takes the authenticated user and scopes queries by `owner_id`. No route touches the DB directly. Covered by tests.
- **Input validation:** Zod on every server action/route; widget configs validated against their schema before persisting.
- **Content:** user-authored text (notes, instructions) rendered as sanitized markdown; no raw HTML.
- **Privacy by default:** everything private. Sharing (later) publishes an explicit snapshot; body measurements and personal notes are excluded from shares unless the user opts in.
- **Data rights:** export (JSON/CSV) and account deletion are planned features — fitness/body data is health-adjacent and may fall under GDPR special-category rules.
- **Secrets:** environment variables only; `.env*` git-ignored; no secrets in the repo.
- **Later:** rate limiting on auth and write endpoints; CSP headers; moderation tooling before community launch.

## 9. Technical challenges

1. **Dashboard editing UX and accessibility** — drag, resize and configure with mouse, touch *and* keyboard, while keeping mobile editing usable. Mitigation: discrete sizes + ordered flow; dnd-kit keyboard sensors; explicit edit mode.
2. **Widget config versioning** — shared/copied dashboards outlive widget versions. Mitigation: `typeVersion` + `migrate()` + validation + safe fallback.
3. **Stepped corners with weight** — `clip-path` clips `box-shadow`. Mitigation: plinth as a separate stepped layer (pseudo-element or wrapper); verify performance with many widgets and during drag; ensure focus rings follow the stepped shape.
4. **Reliable logging under bad connectivity** — local-first session store, idempotent sync, conflict-free because a session has one writer.
5. **Exercise data sourcing** — need a properly licensed dataset (names, muscles, equipment, instructions, media). Media licensing is the hard part. User-created exercises must coexist with system ones (aliases, dedupe, "variation of").
6. **Statistics correctness** — consistent definitions (volume, est. 1RM formula, what counts as a PR, warm-ups excluded), unit conversion, performant aggregation as history grows (indexed queries; materialized PRs; later rollups).
7. **Shareable systems** — copying must bundle referenced custom exercises and strip private data; lineage without popularity mechanics.

## 10. Open-source foundation (research pending)

Not yet researched in depth — **no project has been selected or cloned.** Preliminary view: MARMOR's core differentiator (modular dashboard + shareable systems + distinctive design) is the part existing apps are least likely to provide, so a full fork risks constraining the product. Reusing **datasets** (exercise data) and **libraries** is more likely to accelerate us than forking an app. To be validated in the research phase against: license (AGPL vs MIT/permissive matters a lot for a hosted product), stack, data model, UI quality, maintenance, community.

## 11. Decision log

| # | Date | Decision | Status |
|---|---|---|---|
| 1 | 2026-11-26 | Stack: Next.js + TypeScript + PostgreSQL + Drizzle + Better Auth + Tailwind/tokens + React Aria + dnd-kit | Proposed |
| 2 | 2026-11-26 | Dashboard layout = ordered flow with discrete sizes (JSONB config, versioned widgets) | Proposed |
| 3 | 2026-11-26 | Canonical units: kg / m / s; convert at UI edge | Proposed |
| 4 | 2026-11-26 | Community deferred to post-MVP; data model prepared via snapshots + lineage | Proposed |
| 5 | 2026-11-26 | Active workout session is local-first with idempotent sync | Proposed |
| 6 | — | Hosting: Vercel + Neon vs Supabase (Postgres only) | Open |
