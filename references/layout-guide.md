# Layout Guide

Standard layout patterns for interactive teaching tools.

## Default Layout (Desktop, > 900px)

```
+----------------------------------------------------------+
|  [Topic Title]                    [Teaching] [Exploration] |
+----------------------------------------------------------+
|  +---Main Visualization Area---------+  +--Controls-----+ |
|  |                                    |  |               | |
|  |   (canvas / svg / 3d viewport)    |  | Parameter 1   | |
|  |                                    |  | [====o====]   | |
|  |   Min width: 320px (via minmax)   |  |               | |
|  |   Aspect ratio: 4:3 or 16:9       |  | Parameter 2   | |
|  |                                    |  | [====o====]   | |
|  |                                    |  |               | |
|  +------------------------------------+  | [Play] [Reset]|
|                                            |  max-h: 70vh |
|  +---Explanation Panel---------------+    +---------------+ |
|  |                                    |                     |
|  | Dynamic text that updates based    |    +--References---+ |
|  | on current state and parameters    |    | [1] Source... | |
|  |                                    |    | [2] Source... | |
|  +------------------------------------+    | [3] Source... | |
|                                              +--------------+ |
+----------------------------------------------------------+
  Grid: minmax(320px, 1fr)  minmax(200px, 280px)
```

## Stacked Layout (Tablet, <= 900px)

At 900px and below, controls stack below the visualization — no more squeezing:

```
+------------------------------------------+
|  [Topic Title]    [Teaching] [Exploration] |
+------------------------------------------+
|  +--Visualization (full width)----------+ |
|  |                                        | |
|  |  Min height: 300px                     | |
|  +----------------------------------------+ |
|  +--Controls (full width)----------------+ |
|  | Parameter 1  [====o====]              | |
|  | Parameter 2  [====o====]              | |
|  | [Play] [Reset]                         | |
|  +----------------------------------------+ |
|  +--Explanation--------------------------+ |
|  | Dynamic text...                        | |
|  +----------------------------------------+ |
|  +--References---------------------------+ |
|  | [1] Source...                          | |
|  +----------------------------------------+ |
+------------------------------------------+
```

## Compact Mobile (<= 500px)

Tighter spacing and smaller fonts for phone screens:

```
+-------------------------+
|  [Title]                |
|  [Teach] [Explore]      |
+-------------------------+
|  +--Viz (full width)--+ |
|  |  min-h: 240px       | |
|  +---------------------+ |
|  +--Controls-----------+ |
|  | Param 1 [==o==]     | |
|  | [Play] [Reset]      | |
|  +---------------------+ |
|  +--Explanation--------+ |
|  +--References---------+ |
+-------------------------+
```

## CSS Grid Implementation

### Key Principle: Never Use Bare Fixed-Width Columns

The most common layout failure is `grid-template-columns: 1fr 280px` — on medium-width screens (768-1024px), the fixed 280px controls column squeezes the visualization to an unusable narrow strip. Always use `minmax()` instead.

```css
.app-container {
  display: grid;
  /* CORRECT: minmax protects both columns */
  grid-template-columns: minmax(320px, 1fr) minmax(200px, 280px);
  grid-template-rows: auto 1fr auto;
  gap: 16px;
  padding: 16px;
  max-width: 1200px;
  margin: 0 auto;
}

.header { grid-column: 1 / -1; }
.visualization { grid-column: 1; grid-row: 2; }
.controls { grid-column: 2; grid-row: 2; }
.explanation { grid-column: 1; grid-row: 3; }
.references { grid-column: 2; grid-row: 3; }
```

### Three Responsive Breakpoints

The old single 768px breakpoint was too late — controls were already squeezed at ~850px. Use three breakpoints:

```css
/* Medium screens: stack before controls get squeezed */
@media (max-width: 900px) {
  .app-container {
    grid-template-columns: 1fr;
    grid-template-rows: auto auto auto auto auto;
  }
  .header { grid-column: 1; grid-row: 1; }
  .visualization { grid-column: 1; grid-row: 2; min-height: 300px; }
  .controls { grid-column: 1; grid-row: 3; max-height: none; }
  .explanation { grid-column: 1; grid-row: 4; }
  .references { grid-column: 1; grid-row: 5; }
}

/* Small mobile: compact spacing */
@media (max-width: 500px) {
  .app-container { gap: 10px; padding: 10px; }
  body { font-size: 14px; }
  .visualization { min-height: 240px; }
}
```

### Alignment Consistency Rules

The "controls left-aligned but visualization centered" problem occurs when panels use different alignment strategies. Follow these rules:

1. **Grid cell alignment**: All panels use `stretch` (the CSS Grid default) — this ensures panels fill their grid cell uniformly
2. **Visualization**: Uses `display: flex; align-items: center; justify-content: center;` to center the canvas *within* its cell — this is correct and expected
3. **Controls**: Uses `display: flex; flex-direction: column;` — content is left-aligned (natural for form elements). Do NOT center-align controls content.
4. **Explanation/References**: Default block flow — left-aligned text (natural for reading)
5. **All panels share identical**: `border-radius`, `padding`, `box-shadow`, `border` — this creates visual consistency even though internal alignment differs

```css
/* Shared panel base styles */
.visualization, .controls, .explanation, .references {
  background: var(--panel-bg);
  border-radius: var(--radius);
  border: 1px solid var(--border);
  box-shadow: var(--shadow);
  padding: 16px;
  min-width: 0;           /* Allow grid items to shrink below content size */
  overflow-wrap: break-word;
}

/* Visualization: center canvas within cell */
.visualization {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 400px;
  position: relative;
}

/* Controls: left-aligned form layout */
.controls {
  display: flex;
  flex-direction: column;
  gap: 14px;
  max-height: 70vh;       /* Scroll safety */
  overflow-y: auto;
  scrollbar-width: thin;
  scrollbar-color: var(--border) transparent;
}

.controls::-webkit-scrollbar { width: 6px; }
.controls::-webkit-scrollbar-thumb { background: var(--border); border-radius: 3px; }
```

### Overflow Prevention

```css
/* Canvas must not push container wider */
.visualization canvas {
  max-width: 100%;
  height: auto;
  display: block;
}

/* Prevent any panel from overflowing the grid */
.visualization, .controls, .explanation, .references {
  min-width: 0;           /* Critical: allows grid items to shrink */
  overflow-wrap: break-word;
}

/* Body-level overflow guard */
body {
  overflow-x: hidden;     /* Prevent horizontal scrollbar from layout issues */
}
```

### Runtime Self-Healing

Even with the best CSS, layout issues can occur at untested viewport widths. Embed the `LayoutFix` script (see `references/layout-auto-fix.md`) which:
- Runs on page load and on window resize (debounced)
- Detects: visualization too narrow, controls too wide, horizontal overflow, controls extending below viewport
- Auto-corrects: switches to stacked layout, narrows controls column, adds scroll, contains overflow
- Logs fixes to browser console via `[LayoutFix]` prefix

## Color Palette

Default theme optimized for projectors (high contrast, light background):

```css
:root {
  --bg: #ffffff;
  --panel-bg: #f5f7fa;
  --text: #1a1a2e;
  --text-secondary: #4a4a6a;
  --primary: #2563eb;       /* Blue - main accent */
  --primary-light: #93c5fd;
  --accent: #dc2626;        /* Red - highlights, warnings */
  --success: #16a34a;       /* Green - equilibrium, positive */
  --warning: #f59e0b;       /* Yellow/Orange - caveats */
  --border: #e2e8f0;
  --shadow: 0 2px 8px rgba(0,0,0,0.1);
}

/* Dark mode (optional, for student self-study on laptops) */
@media (prefers-color-scheme: dark) {
  :root {
    --bg: #1a1a2e;
    --panel-bg: #16213e;
    --text: #e2e8f0;
    --text-secondary: #a0aec0;
    --border: #2d3748;
  }
}
```

## Typography

```css
body {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "Noto Sans SC", sans-serif;
  font-size: 16px;
  line-height: 1.6;
}

h1 { font-size: 1.5rem; font-weight: 700; }
h2 { font-size: 1.25rem; font-weight: 600; }

/* For projector readability, minimum control label size */
.control-label { font-size: 0.9rem; font-weight: 500; }
.value-display { font-family: "JetBrains Mono", "Fira Code", monospace; font-size: 0.85rem; }
```

## Slider Styling

Custom range sliders that are large enough for projector use:

```css
input[type="range"] {
  -webkit-appearance: none;
  width: 100%;
  height: 8px;
  background: var(--border);
  border-radius: 4px;
  outline: none;
}

input[type="range"]::-webkit-slider-thumb {
  -webkit-appearance: none;
  width: 20px;
  height: 20px;
  background: var(--primary);
  border-radius: 50%;
  cursor: pointer;
  border: 2px solid white;
  box-shadow: 0 1px 4px rgba(0,0,0,0.2);
}
```

## Animation Considerations

```css
/* Respect user preference for reduced motion */
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

In JavaScript, check before using animations:

```javascript
const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
const animationDuration = prefersReducedMotion ? 0 : 300;
```
