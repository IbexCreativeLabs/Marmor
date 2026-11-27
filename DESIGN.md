# MARMOR — Design Direction

> **Modern minimalism × Retro digital aesthetics × Tactile modularity**

Status: **working direction.** Values here are starting points to be validated in visual exploration and prototypes. Changes to tokens should be reflected here.

---

## 1. Visual philosophy

MARMOR should feel like a **set of solid, precisely-cut modules assembled into a personal system** — calm, structured and confident. It must be recognizable without being loud.

Three forces, held in balance:

| Force | Contributes | Risk if overdone |
|---|---|---|
| **Modern minimalism** | Clarity, whitespace, restraint, legibility | Generic SaaS blandness |
| **Retro digital** | Pixel-stepped geometry, mono numerals, small decorative glyphs | Looking like a videogame |
| **Tactile modularity** | Weight, depth, layering, "pieces of a system" | Skeuomorphism, heaviness |

**Rule of thumb:** structure and geometry carry the identity; decoration is rare and deliberate.

## 2. Materiality — abstracting marble

We do **not** use marble textures as a visual language. We abstract the *properties* of marble:

| Marble property | UI translation |
|---|---|
| **Weight / mass** | Modules sit on a solid, hard-edged offset shadow (a "plinth") rather than a soft floating blur. Things feel placed, not hovering. |
| **Cut precision** | Pixel-stepped corners: chiseled, exact, geometric — not soft rounded blobs. |
| **Block / slab** | Widgets are slabs of fixed proportions on a grid; sizes are discrete, like cut stone. |
| **Veining** | Rare, thin linear accents (a 1px rule, a stepped divider) — never literal veins. |
| **Warm stone tone** | Warm White base instead of pure white; warm neutral greys. |
| **Shaped over time** | Subtle motion when modules settle into place; progress visuals that "build up". |

A literal marble texture may appear at most in a brand moment (e.g., marketing hero, empty-state illustration), never as a UI surface.

## 3. UI principles

1. **Hierarchy through weight, not color.** Size, mass and position establish importance before any accent appears.
2. **One accent per job.** Each accent has a role (§4). A typical screen uses charcoal + warm white + at most one or two accents.
3. **Numbers are first-class.** Training data is numeric; numerals get tabular, mono-influenced treatment and generous size.
4. **Discrete over fluid.** Widget sizes, spacing and corner steps follow fixed units. This is what makes the system feel engineered.
5. **Calm motion.** Motion confirms structure (a module locking into the grid), never entertains for its own sake. Respect `prefers-reduced-motion`.
6. **Progressive disclosure.** Configuration lives behind an explicit "edit" mode; the default view is quiet.

## 4. Color

### 4.1 Palette (working)

| Token | Hex | Role |
|---|---|---|
| `warm-white` | `#FEF9F5` | Primary light background and light surfaces. Never pure white as the dominant background. |
| `charcoal` | `#222222` | Text, structure, borders, plinth shadows, dark surfaces. |
| `lime` | `#B8F34A` | **Activity & progress:** completion, active sets, progress fills, positive change. |
| `violet` | `#A18AE8` | **Discovery & community:** shared systems, explore, secondary data series. |
| `orange` | `#FC734D` | **Signature emphasis:** primary CTA (e.g., *Start workout*), selected state, rare special moments. Use sparingly. |

### 4.2 Measured contrast (WCAG 2.x)

| Foreground | on Warm White | on Charcoal |
|---|---|---|
| Charcoal `#222222` | **15.22** ✅ | — |
| Lime `#B8F34A` | 1.26 ❌ | **12.09** ✅ |
| Violet `#A18AE8` | 2.75 ❌ | **5.54** ✅ |
| Orange `#FC734D` | 2.61 ❌ | **5.83** ✅ |

**Consequences:**

- **On light surfaces, accents are fills, not text.** Use an accent as a background (button, chip, progress bar) with **charcoal text on top** (charcoal on lime ≈ 12:1, on violet ≈ 5.5:1, on orange ≈ 5.8:1 — all pass AA).
- **Never** use raw lime/violet/orange for text, thin icons, or 1px chart lines on Warm White.
- **On dark surfaces**, all three accents work as text and lines (lime especially).
- For accent-colored text/icons on light backgrounds, use **ink variants** (candidates, AA-compliant on `#FEF9F5`):

| Token | Hex | Contrast on Warm White |
|---|---|---|
| `lime-ink` | `#3F6B0A` | 6.05 |
| `violet-ink` | `#5B45B0` | 6.87 |
| `orange-ink` | `#B23A1A` | 5.72 |
| `stone-600` (muted text) | `#5E5852` | 6.71 |

- **Charts:** lime bars/areas on light need a charcoal outline or must sit on a dark widget surface; prefer dark-surface charts for lime-heavy data. Never encode meaning by color alone — pair with labels, patterns or position.

### 4.3 Neutrals (to be finalized)

A warm "stone" neutral ramp between Warm White and Charcoal for surfaces, borders and muted text (e.g., `stone-50 … stone-900`), tinted slightly warm to match `#FEF9F5`. To be defined during visual exploration.

### 4.4 Theming

All color is expressed as **semantic tokens** (`--surface`, `--surface-raised`, `--text`, `--text-muted`, `--accent-progress`, `--accent-discover`, `--accent-action`, `--plinth`) mapped to palette values. A dark theme (charcoal surfaces — where the accents are strongest) should be cheap to add; whether it ships in MVP is an open decision.

## 5. Typography

Considerations (font choices to be explored and decided):

- **Display / headings:** a strong grotesk with architectural character, possibly with a wide or expanded cut for the wordmark and large numbers. Should feel carved and deliberate.
- **UI / body:** a highly legible neutral sans with good small-size rendering.
- **Numerals / data:** a mono or tabular-figure face for weights, reps, times and stats. This is where the "retro digital" voice speaks most naturally.
- **Pixel face (optional, rare):** a pixel/bitmap font only for tiny accents (section labels, empty states, the occasional badge). Never for body copy or data.

Candidates to evaluate (open-source, self-hostable): *Archivo / Archivo Expanded, Inter / Inter Tight, Geist & Geist Mono, IBM Plex Sans & Mono, JetBrains Mono, Departure Mono* (pixel). Limit to **two families** plus optional pixel accent.

Rules: `font-variant-numeric: tabular-nums` for all data; a clear type scale with few steps; uppercase + tracking for small labels.

## 6. Geometry

### 6.1 The grain

- **Pixel unit ("grain"): 4px.** Corner steps, decorative glyphs and fine borders align to it.
- **Spacing base: 8px** (2 grains). Spacing scale: 4, 8, 12, 16, 24, 32, 48, 64.

### 6.2 Stepped corners

Signature: corners cut in **pixel steps** instead of arcs.

```
Rounded (generic)      Stepped (MARMOR)
 ╭──────────            ┌─┐
 │                    ┌─┘ └──────
 │                    │
```

- Default module: 2 steps of 4px (an 8px chiseled corner).
- Small controls (inputs, chips): 1 step or square.
- Buttons: stepped or square; avoid pill shapes.
- Implementation: `clip-path: polygon(...)` generated by a utility, or an SVG/border-image approach. Note: `clip-path` clips `box-shadow`, so the plinth must be a **separate layer** (pseudo-element or wrapper) — see ARCHITECTURE.md §Technical challenges.

### 6.3 The plinth (visual weight)

Modules rest on a **hard offset shadow**: same stepped silhouette, charcoal (or darker tone), offset down-right by 4px (or straight down), **no blur**. On hover/drag, the module lifts (offset grows); on drop it settles (offset shrinks with a short ease). This is MARMOR's primary depth cue. Soft blurred shadows are reserved for overlays (menus, dialogs) if used at all.

### 6.4 Lines

1px or 2px charcoal rules; stepped dividers as an occasional decorative variant.

## 7. Pixel-inspired elements

**Use:**
- Stepped corners and edges on modules.
- Small pixel glyphs (e.g., a 5×5 or 7×7 mark) as section markers, loading indicators, empty-state art.
- A pixel-fill "building" animation for progress (cells fill as a goal approaches).
- Abstract pixel patterns sparingly as background texture in brand moments.

**Don't:**
- Pixelate icons, charts, body text, photos or every button.
- Use 8-bit sounds, sprite characters or game metaphors (lives, XP, levels).

**Iconography:** clean geometric line icons (consistent stroke, square caps) as the default; a small set of custom pixel glyphs for brand moments only.

## 8. Components & modularity

### 8.1 Widget module anatomy

```
┌─┐─────────────────────────┌─┐
│ LABEL · small caps   [⋯]    │  ← header: label, optional period, menu (edit mode)
│                              │
│   1 240 kg                   │  ← primary value / visualization
│   ▁▂▃▅▆▇                     │
│                              │
│ +8% vs last week             │  ← context line (muted)
└─┘─────────────────────────└─┘
   ▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀  ← plinth
```

- Each widget is a **distinct slab**: own surface, stepped corners, plinth.
- Surface variants: `light` (default), `dark` (charcoal — for emphasis or lime-heavy charts), `accent` (a full accent fill, used for at most one module per view).
- Discrete sizes (see ARCHITECTURE.md): `S` 1×1, `M` 2×1, `L` 2×2, `W` 4×1, `XL` 4×2 (grid cells).
- **Edit mode** reveals handles, size toggles, settings and remove; modules lift slightly. **View mode** hides all chrome.

### 8.2 Core components (initial)

Button (primary=orange fill, secondary=charcoal outline, ghost), IconButton, Input, NumberStepper (large touch targets for weight/reps), Chip/Tag, Tabs/SegmentedControl, Sheet (mobile bottom sheet), Dialog, Menu, Toast, Skeleton, EmptyState, WidgetFrame, Stat, Sparkline, ProgressBar (pixel-fill variant).

### 8.3 States

Every data component defines: **loading** (skeleton in the module's shape — not a spinner), **empty** (explains what will appear and how to get there, with one action), **error** (plain language + retry), and **partial data**.

## 9. Brand mark exploration

Directions to explore for the logo and icon, building on `MAR–MOR`:

1. **Twin halves.** `MAR` and `MOR` stacked as two equal slabs (3 letters each) — the wordmark itself becomes a modular block, echoing the widget grid.
2. **The M pillars.** Both halves start with M: two stepped-pixel Ms as a monogram (`MM`), like two columns or two stacked blocks.
3. **The vowel shift.** Only `A`→`O` differs. The changing center can express transformation (shaping): an angular `A` becoming a complete `O`.
4. **Chiseled wordmark.** Custom letterforms with stepped cuts at selected corners only — refined, not fully pixelated.
5. **Block icon.** A square app icon split into a 2×2 or 3×3 grid of slabs, one in accent — "a system being assembled".

Deliverable for the brand exploration phase: 3–4 wordmark sketches, 2–3 icon options, tested at 16px/32px and on both light and dark.

## 10. Responsive principles

Different devices serve different jobs; layouts are not merely scaled.

| Context | Priority | Layout |
|---|---|---|
| **Mobile (< 640px)** | Logging, quick glance, starting a workout | Single-column widget stack (user-ordered); bottom tab bar; full-screen workout mode; bottom sheets for pickers. |
| **Tablet (640–1024px)** | Mixed | 2–4 column widget grid; tab bar or collapsible rail. |
| **Desktop (> 1024px)** | Dashboard building, analysis, planning | 8–12 column widget grid; side rail navigation; edit mode with drag & drop. |

- **Workout mode is mobile-first**: one-handed use, thumb-zone actions, ≥ 48px targets, large numerals, minimal typing (steppers, previous-value prefill), screen wake lock, rest timer always visible.
- Widgets declare how they degrade at small sizes (e.g., a chart widget shows its headline stat on mobile).

## 11. Accessibility

- Target **WCAG 2.2 AA**. Contrast rules in §4.2 are mandatory.
- Full **keyboard navigation**, including dashboard editing (move/resize widgets with keyboard, not only drag).
- Visible focus style consistent with the geometry (stepped focus ring, 2px, high contrast).
- Touch targets ≥ 44px (≥ 48px in workout mode).
- Never color-only meaning; charts have text equivalents (summary line or data table).
- `prefers-reduced-motion` disables lift/settle and pixel-fill animations.
- Units (kg/lb, cm/in) and locale-aware number/date formatting.
