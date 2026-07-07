# Layout Guide

Standard layout patterns for interactive teaching tools.

## Default Layout (Desktop)

```
+----------------------------------------------------------+
|  [Topic Title]                    [Teaching] [Exploration] |
+----------------------------------------------------------+
|  +---Main Visualization Area---------+  +--Controls-----+ |
|  |                                    |  |               | |
|  |   (canvas / svg / 3d viewport)    |  | Parameter 1   | |
|  |                                    |  | [====o====]   | |
|  |   Min width: 500px                |  |               | |
|  |   Aspect ratio: 4:3 or 16:9       |  | Parameter 2   | |
|  |                                    |  | [====o====]   | |
|  |                                    |  |               | |
|  +------------------------------------+  | [Play] [Reset]|
|                                            |               |
|  +---Explanation Panel---------------+    +---------------+ |
|  |                                    |                     |
|  | Dynamic text that updates based    |    +--References---+ |
|  | on current state and parameters    |    | [1] Source... | |
|  |                                    |    | [2] Source... | |
|  +------------------------------------+    | [3] Source... | |
|                                              +--------------+ |
+----------------------------------------------------------+
```

## Responsive Layout (Mobile, < 768px)

Stack vertically: visualization on top, controls below, explanation below that.

```
+---------------------------+
|  [Title]                  |
|  [Teaching] [Exploration] |
+---------------------------+
|  +--Visualization--------+|
|  |                        ||
|  |  (full width)          ||
|  +------------------------+|
|  +--Controls-------------+|
|  | Parameter 1            ||
|  | [====o====]            ||
|  | Parameter 2            ||
|  | [====o====]            ||
|  | [Play] [Reset]         ||
|  +------------------------+|
|  +--Explanation----------+|
|  | Dynamic text...        ||
|  +------------------------+|
|  +--References-----------+|
|  | [1] Source...          ||
|  +------------------------+|
+---------------------------+
```

## CSS Grid Implementation

```css
.app-container {
  display: grid;
  grid-template-columns: 1fr 280px;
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

@media (max-width: 768px) {
  .app-container {
    grid-template-columns: 1fr;
    grid-template-rows: auto auto auto auto auto;
  }
  .header { grid-column: 1; grid-row: 1; }
  .visualization { grid-column: 1; grid-row: 2; }
  .controls { grid-column: 1; grid-row: 3; }
  .explanation { grid-column: 1; grid-row: 4; }
  .references { grid-column: 1; grid-row: 5; }
}
```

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
