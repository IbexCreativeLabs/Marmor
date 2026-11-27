# MARMOR — Product Vision

> **Shape yourself.** *(working tagline — not final)*

## 1. Overview

MARMOR is a modular fitness web application that helps people **build their own fitness system**.

Most fitness apps ask users to adapt to the app: its plan, its metrics, its idea of progress. MARMOR inverts that.

> **People should not have to adapt themselves to a rigid fitness application. The application should adapt to them.**

MARMOR combines workout tracking, training management, exercise education, progress statistics and a customizable dashboard — and, later, a community where people discover, copy and adapt each other's systems.

### What MARMOR is not

- Not a generic fitness tracker that logs numbers and nothing more.
- Not a gamified app (no streak-shaming, XP, badges-as-core-loop, leaderboards).
- Not a rigid workout planner that prescribes one path.
- Not a bodybuilding-aesthetic product built on aggression or motivational clichés.

## 2. Brand

**Name:** MARMOR — from *marble* (in several European languages). Marble becomes something beautiful through time, effort, precision and deliberate shaping. People shape themselves the same way: routines, habits, strength and discipline are built gradually.

**Structure:** `MAR–MOR` — two three-letter halves, each starting with M and ending with R, differing only in the vowel. This near-symmetry is a foundation for the logo, icon and typographic identity (see [DESIGN.md](DESIGN.md#9-brand-mark-exploration)).

**Personality:** strong, refined, modern, distinctive, calm but confident, approachable, structured, premium without pretension.

**Messaging territory:** shaping, building, personal systems, progress over time, individuality.

## 3. Target audience

MARMOR serves a spectrum rather than a single persona. The product must be useful at both ends without the beginner experience being cluttered or the advanced experience being limited.

| Persona | Situation | What they need from MARMOR |
|---|---|---|
| **The Starter** | New or returning to training; unsure what to do. | A ready-made system to adopt (preset dashboard + routine), clear exercise guidance, low-friction logging, no judgment. |
| **The Builder** | Trains consistently, has preferences, wants structure. | Own routines and templates, progression tracking, a dashboard tuned to their priorities. |
| **The Optimizer** | Experienced; tracks detail; often uses spreadsheets today. | Fast logging, rich history, meaningful stats (volume, e1RM, PRs), configurable visualizations, data ownership/export. |
| **The Life-Fitter** | Constrained by schedule, family, travel, equipment. | Flexible routines, systems from people with similar lives, nothing that punishes irregularity. |

**Primary MVP focus:** The Builder, with Starter-friendly presets. Strength / gym-based training first; the data model must not prevent cardio, mobility or bodyweight-only users.

## 4. Core concept: the personal system

The unifying idea of MARMOR is the **System** — the set of things that defines how *one person* trains:

```
System
├── Dashboard layout(s)   → how they see their training
├── Routines & templates  → what they do
├── Goals                 → what they're working toward
├── Custom exercises      → their own vocabulary
└── Profile context       → schedule, experience, equipment, focus
```

Every user has a system, starting from a preset or from scratch. Later, systems (or parts of them) become **shareable, copyable and adaptable** — the foundation of the community. Designing data around this concept from day one keeps sharing cheap to add later.

## 5. Product principles

1. **Personalization over prescription.** Offer defaults and presets, never mandates.
2. **Modularity.** The dashboard and systems are assembled from parts the user controls.
3. **Progress, not points.** Visualize real development; do not gamify it.
4. **Adapt, don't follow.** Copying a system is the start of customizing it, not the end.
5. **Inspiration over comparison.** Community is about useful ideas, not vanity metrics or rankings.
6. **Beginner-legible, expert-capable.** Progressive disclosure: simple surface, depth on demand.
7. **Clarity over quantity.** Every chart and stat must answer a question a user actually has.
8. **Friction-free in the gym.** The logging experience is designed for a sweaty phone between sets.
9. **The user owns their data.** Export is a feature, not an afterthought.

## 6. Core feature areas

| Area | Summary | MVP? |
|---|---|---|
| **A. Customizable dashboard** | Modular widgets users add, remove, arrange, size and configure; presets; multiple layouts later. | ✅ Core |
| **B. Workout tracking** | Live sessions, sets/reps/weight/duration, rest timer, notes, history, templates, routines. | ✅ Core |
| **C. Exercise library** | Searchable, filterable catalog (muscles, equipment, category, difficulty), instructions, user-created exercises. | ✅ Core |
| **D. Progress & statistics** | Frequency, volume, exercise progression, PRs, body measurements, goals. | ✅ Focused subset |
| **E. Community & discovery** | Share, discover, copy and adapt systems; find people with similar goals/lifestyles. | ⏳ Post-MVP (data model prepared) |

Detailed MVP scope and deferrals: [ROADMAP.md](ROADMAP.md).

## 7. Long-term direction

- **Systems as the social object.** Instead of a feed of workouts, the community surfaces *systems*: "a 3-day strength routine for parents with 45 minutes", with its dashboard and templates, ready to adopt and modify.
- **Similarity-based discovery.** Match people on goals, schedule, experience and equipment — not on looks or numbers.
- **Remix lineage.** Copied systems keep attribution ("adapted from…"), so ideas spread with credit, without becoming popularity contests.
- **Widget ecosystem.** A stable widget contract allows new modules (recovery, nutrition summaries, integrations) without architectural change.
- **Integrations** (health platforms, wearables) where they serve the user's system rather than replace it.
- **Installable / offline-capable** experience for reliable logging in gyms with poor connectivity.

## 8. Related documents

- [DESIGN.md](DESIGN.md) — visual direction and design system
- [ROADMAP.md](ROADMAP.md) — phases, MVP, deferrals
- [ARCHITECTURE.md](ARCHITECTURE.md) — stack, data model, widget system
- [CLAUDE.md](CLAUDE.md) — working guide for Claude Code sessions
