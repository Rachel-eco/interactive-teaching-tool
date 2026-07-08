# Changelog

All notable changes to the **interactive-teaching-tool** skill will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.0.1] — 2026-07-08

### ✨ Added

- **LayoutFix runtime auto-check script** (`references/layout-auto-fix.md`) — embeddable JavaScript that detects and auto-corrects 6 common layout problems on page load and window resize:
  - Visualization area too narrow (< 40% of viewport)
  - Visualization aspect ratio too low (< 0.4)
  - Controls panel too wide (> 45% of viewport)
  - Controls panel too narrow (< 150px)
  - Horizontal overflow detected
  - Controls overflow hidden (bottom buttons inaccessible)
- **Three responsive breakpoints** in `base-template.html`:
  - `≤ 900px` → stacked single-column layout (controls below visualization)
  - `≤ 500px` → compact mobile layout (smaller fonts, tighter padding)
  - `> 900px` → side-by-side two-column layout
- **Shared panel CSS class** (`.panel`) in base template — unified `border-radius`, `padding`, `box-shadow`, `min-width: 0`, and `overflow-wrap: break-word` across all panels for visual consistency
- **Controls panel scrolling** — `max-height: 70vh` + `overflow-y: auto` + `scrollbar-width: thin` ensures bottom buttons (Play/Reset) remain accessible on short viewports
- **Canvas overflow protection** — `max-width: 100%; height: auto;` prevents canvas from pushing container wider than viewport
- **Body overflow guard** — `overflow-x: hidden` on `<body>` eliminates horizontal scrollbar
- **Layout alignment rules** in SKILL.md Step 3c — 6 explicit rules preventing the "controls squeezed right" problem
- **Layout & Alignment pitfalls table** in SKILL.md Common Pitfalls section — 7 rows covering fixed-width columns, missing breakpoints, mixed alignment, canvas overflow, controls extending below viewport, no runtime check, and grid item content overflow
- **8 layout-specific quality checklist items** in SKILL.md Step 5 — covering minmax Grid, 900px breakpoint, no horizontal scrollbar, panel alignment, controls scrollable, LayoutFix script, canvas overflow
- **3 new eval test cases** (id 4–6) in `evals/evals.json`:
  - Simple harmonic motion (single oscillator, 3 parameters)
  - Competitive exclusion with 6 parameters (stress test for controls layout)
  - Entropy increase demonstration (alignment consistency test)
- **Layout reminder blockquote** in `references/simulation-patterns.md` header — warns against bare fixed-width columns

### 🔄 Changed

- **CSS Grid columns** from bare fixed-width (`1fr 280px`) to `minmax(320px, 1fr) minmax(200px, 280px)` — controls column now shrinks gracefully on medium viewports instead of being squeezed
- **Medium breakpoint** raised from 768px to 900px — stacked layout kicks in earlier, preventing the 768–900px "squeeze zone" where controls were compressed
- **`base-template.html`** fully rewritten with all layout improvements: minmax Grid, three breakpoints, shared `.panel` class, controls scroll, canvas constraints, LayoutFix script, and resize handler that resets inline styles before re-checking
- **`references/layout-guide.md`** significantly enhanced with:
  - Updated layout diagrams for three breakpoints (Desktop > 900px / Stacked ≤ 900px / Compact ≤ 500px)
  - minmax Grid principle and CSS implementation
  - Alignment consistency rules (all panels use `stretch` grid alignment; only canvas centered via flex within visualization)
  - Overflow prevention strategies
  - Runtime self-healing reference to layout-auto-fix.md
- **SKILL.md Step 4b** (CSS conventions) updated with minmax Grid, three breakpoints, `min-width: 0`, canvas constraints, and controls scroll rules
- **SKILL.md Step 4d** (Required features) updated — item 8 now requires embedding the LayoutFix runtime checker
- **SKILL.md Step 5** (Quality Check) expanded with 8 layout-specific checklist items

### 🐛 Fixed

- **Controls squeezed to narrow strip** on 768–900px viewports — root cause was bare `1fr 280px` Grid columns; fixed with `minmax()`
- **Visualization area compressed** when controls panel content was wide — fixed with `min-width: 0` on grid items
- **Inconsistent panel alignment** — visualization centered but controls left-aligned; fixed with shared `.panel` class and `stretch` grid alignment
- **Bottom controls hidden** on short viewports — fixed with `max-height: 70vh` + `overflow-y: auto`
- **Horizontal scrollbar** on certain viewport widths — fixed with `max-width: 100%` on canvas, `overflow-x: hidden` on body, `overflow-wrap: break-word` on panels

---

## [1.0.0] — 2026-07-07

### ✨ Added

- Initial release of the **interactive-teaching-tool** skill
- 6-step workflow: Understand Goal → Knowledge Verification → Design Interaction → Build HTML → Quality Check → Deliver
- 4-level knowledge verification protocol (Confirmed / Approximate / Pedagogical simplification / Unverified) with 7-tier source priority
- Chinese textbook verification system covering 4 disciplines (Ecology, Chemistry, Physics, Mathematics) with 12 authoritative textbooks
- 8 common simulation patterns with code skeletons: ODE solvers (Euler/RK4), particle systems, field visualizations, statistical demonstrations, geometric constructions, wave phenomena, chemical kinetics, ecological models
- Base HTML template with: IIFE encapsulation, `cancelAnimationFrame` leak prevention, DPR Retina rendering, `aria-label` accessibility, `sr-only` screen reader announcements, CSS Grid layout, dual-mode toggle, state management, teaching steps, animation loop, Play/Pause/Reset
- 3 evaluation test cases: population dynamics, chemical equilibrium, wave superposition (57/57 checks passing)
- 40 trigger keywords (19 Chinese + 21 English) with 96% coverage
- Common Pitfalls & Debugging tables: Animation & Rendering (5), Numerical Stability (5), UI & Accessibility (5), Knowledge Verification (4)
- MIT License
