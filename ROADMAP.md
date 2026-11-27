# MARMOR — Roadmap

Phases are sequential in priority, but some exploration runs in parallel. Each phase ends with a usable checkpoint. Status markers: ⬜ not started · 🟨 in progress · ✅ done.

---

## Phase 0 — Foundation ✅/🟨

- ✅ Inspect repository (empty, remote configured, no commits).
- ✅ Product vision documented (PROJECT.md).
- ✅ Design direction documented, palette contrast measured (DESIGN.md).
- ✅ Architecture proposed (ARCHITECTURE.md).
- ✅ Roadmap, MVP and deferrals defined (this file).
- ✅ Claude Code guide (CLAUDE.md).
- ⬜ **Approve stack and layout model** (ARCHITECTURE.md §2, §6.1).

## Phase 1 — Conceptual & visual exploration ⬜

Goal: decide what MARMOR looks and feels like before building screens.

- ⬜ Brand mark exploration: wordmark and icon directions from `MAR–MOR` (DESIGN.md §9).
- ⬜ Typography selection (2 families + optional pixel accent).
- ⬜ Neutral "stone" ramp and semantic tokens; light/dark decision.
- ⬜ Prototype the **widget module** (stepped corners, plinth, surfaces, edit-mode chrome) — static HTML is fine.
- ⬜ Key screen sketches: dashboard (desktop + mobile), workout mode (mobile), exercise library.
- ⬜ Information architecture & navigation (see proposal below).
- ⬜ Open-source research: exercise datasets (license!), possible app foundations; written evaluation.

**Exit criteria:** approved visual direction for modules, type and color; approved navigation; exercise data source chosen.

## Phase 2 — MVP build ⬜

Build order follows dependencies: data → logging → library → dashboard.

| # | Milestone | Includes | Depends on |
|---|---|---|---|
| 2.1 | **Scaffold** | Next.js + TS, tokens.css, lint/format/test setup, DB + migrations, CI basics | Phase 0 approval |
| 2.2 | **Design-system core** | WidgetFrame (stepped + plinth), Button, Input, NumberStepper, Sheet, Dialog, Tabs, EmptyState, Skeleton | 2.1, Phase 1 visuals |
| 2.3 | **Accounts & profile** | Sign up/in (email + one OAuth), profile: units, experience, focus, equipment | 2.1 |
| 2.4 | **Exercise library** | Seeded dataset; search; filter by muscle/equipment/category; detail page with instructions; create/edit custom exercises | 2.1, dataset |
| 2.5 | **Workout logging** | Start empty or from template; add exercises; sets with weight/reps/duration per tracking type; prefill from last time; rest timer; notes; finish; local-first session store | 2.4 |
| 2.6 | **History & templates** | Session history list + detail; edit past sessions; create template from scratch or from a session | 2.5 |
| 2.7 | **Stats engine** | Volume, frequency, est. 1RM, PR detection (materialized on finish), bodyweight log | 2.5 |
| 2.8 | **Dashboard & widgets** | Widget contract + registry; view/edit mode; add/remove/reorder/resize/configure; 2–3 presets; 6–8 widgets | 2.2, 2.7 |
| 2.9 | **Onboarding** | Short setup: goals/focus/schedule → choose preset dashboard + starter template | 2.8 |
| 2.10 | **MVP hardening** | Empty/loading/error states everywhere, a11y pass (keyboard, contrast, screen reader), mobile QA, data export (JSON/CSV), account deletion | all |

### MVP feature set (summary)

**In:**
- Accounts, profile with units (kg/lb) and basic training context.
- Exercise library: seeded catalog, search & filters, instructions, custom exercises.
- Workout logging optimized for mobile; rest timer; prefill from previous session.
- Workout history; workout templates.
- Personal records, volume, frequency, exercise progression, bodyweight trend.
- **Customizable dashboard**: one dashboard per user, widget add/remove/reorder/resize/configure, presets.
- Onboarding that produces a starter *system* (preset dashboard + template).
- Data export, account deletion.
- Responsive desktop + mobile (installable PWA manifest).

**Proposed initial widgets (6–8):** Quick start · Weekly activity · Recent workouts · Personal records · Exercise progression · Training volume · Bodyweight trend · Note.

## Phase 3 — Post-MVP: depth ⬜

- Multiple dashboards per user (e.g., "Training", "Analysis") and dashboard switching.
- Routines (weekly schedule of templates) and a "today" view.
- Goals with progress widgets.
- More body measurements; progress photos (private).
- Full offline mode (service worker; cached library).
- Dark theme (if not in MVP).
- More widgets (calendar heatmap, muscle-group balance, goal tracker, streak-free consistency view).
- Supersets, drop sets UX, plate calculator.

## Phase 4 — Community & discovery ⬜

- Share a system / template / dashboard as a **snapshot** via link (unlisted) — the cheapest way to validate sharing.
- Copy-and-adapt flow with attribution ("adapted from…").
- Public profiles (opt-in) describing training approach.
- Discovery: browse systems by goal, schedule, experience, equipment.
- Similarity-based suggestions ("people with a similar week").
- Moderation, reporting, privacy controls.

## Explicitly deferred (and why)

| Deferred | Reason |
|---|---|
| Community feed, follows, likes, comments | Core value must work for a single user first; risk of vanity metrics. Data model prepared (snapshots, lineage). |
| Similarity matching | Needs a meaningful user base and profile data. |
| Exercise videos / user-uploaded media | Licensing, storage and moderation cost. Start with text + licensed images. |
| Wearable & health integrations (Apple Health, Google Health Connect, Strava, Garmin) | Mostly native-only APIs; not needed to validate the core. |
| Native mobile apps | PWA first; revisit based on logging feedback. |
| AI coaching / auto-generated programs | Conflicts with "adapt, don't prescribe" unless carefully designed; not core. |
| Nutrition tracking | Separate domain; possibly a future widget via integration. |
| Gamification (XP, badges, leaderboards, streak pressure) | Contradicts product principles. |
| Free-form x/y dashboard positioning | Ordered flow + sizes first; extend only if users need it. |
| Coach/client features, payments | Out of scope until product–market fit. |

## Proposed navigation (to validate in Phase 1)

| Desktop (side rail) | Mobile (bottom bar) |
|---|---|
| Dashboard | Dashboard |
| Workout (start/resume) | **Workout** (center, orange) |
| History | History |
| Exercises | Exercises |
| Progress | *(within Dashboard/History)* |
| Templates | *(within Workout)* |
| Discover *(Phase 4)* | *(Phase 4)* |
| Settings | Profile/Settings (top-right) |

An active workout is always one tap away (persistent "resume" bar on mobile).

## Open questions

1. Approve the stack (ARCHITECTURE.md §2)?
2. Approve ordered-flow-with-sizes dashboard model (ARCHITECTURE.md §6.1)?
3. Hosting: Neon vs Supabase (as Postgres host)? Local DB via Docker, or a cloud dev branch?
4. Dark theme in MVP or Phase 3?
5. Primary market/language: English-only at launch? EU (GDPR) users expected?
6. Business model direction (free, freemium, paid)? Affects what's gated, not the MVP build.
7. Should a lightweight "share via link" (Phase 4 step 1) move into late MVP to validate the core differentiator early?
