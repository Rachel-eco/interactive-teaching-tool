# Layout Auto-Fix Protocol

Runtime layout checking and self-healing for interactive teaching tools. This document defines the checks, thresholds, and auto-correction logic that should be embedded in every generated HTML file.

## Why Auto-Fix Is Needed

CSS Grid and Flexbox are powerful but can produce subtle layout failures:
- Controls panel squeezed to a narrow strip on medium-width screens
- Visualization area compressed below usable size
- Misaligned panels (one centered, another left-aligned)
- Content overflow causing horizontal scrolling
- Controls taller than viewport, hiding bottom controls without scroll

These issues often only appear at specific viewport widths that developers don't test. The auto-fix script runs on load and on resize, catching problems the original CSS missed.

## Embedded Script

Include this script at the end of the `<script>` block (inside the IIFE, before initialization):

```javascript
// ============================================
// Layout Auto-Fix (runs on load + resize)
// ============================================
const LayoutFix = {
  // Thresholds
  MIN_VIS_WIDTH: 320,      // Minimum visualization area width in px
  MIN_CTRL_WIDTH: 200,     // Minimum controls panel width in px
  MAX_CTRL_RATIO: 0.35,    // Controls should not exceed 35% of container width
  MIN_VIS_RATIO: 0.55,     // Visualization should be at least 55% of container width
  OVERFLOW_TOLERANCE: 2,   // px tolerance for overflow detection

  issues: [],

  check() {
    this.issues = [];
    const container = document.querySelector('.app-container');
    if (!container) return this.issues;

    const containerWidth = container.clientWidth;
    const viz = document.querySelector('.visualization');
    const ctrl = document.querySelector('.controls');
    const expl = document.querySelector('.explanation');
    const refs = document.querySelector('.references');

    // Check 1: Visualization minimum width
    if (viz) {
      const vizWidth = viz.clientWidth;
      if (vizWidth < this.MIN_VIS_WIDTH) {
        this.issues.push({
          id: 'viz-too-narrow',
          severity: 'critical',
          message: `Visualization area (${vizWidth}px) is below minimum (${this.MIN_VIS_WIDTH}px)`,
          fix: 'switch-to-stacked'
        });
      }
      if (containerWidth > 0 && vizWidth / containerWidth < this.MIN_VIS_RATIO) {
        this.issues.push({
          id: 'viz-ratio-low',
          severity: 'warning',
          message: `Visualization ratio (${(vizWidth/containerWidth*100).toFixed(0)}%) is below minimum (${this.MIN_VIS_RATIO*100}%)`,
          fix: 'narrow-controls'
        });
      }
    }

    // Check 2: Controls panel width ratio
    if (ctrl && containerWidth > 0) {
      const ctrlWidth = ctrl.clientWidth;
      if (ctrlWidth / containerWidth > this.MAX_CTRL_RATIO) {
        this.issues.push({
          id: 'ctrl-too-wide',
          severity: 'warning',
          message: `Controls panel (${ctrlWidth}px, ${(ctrlWidth/containerWidth*100).toFixed(0)}%) exceeds max ratio (${this.MAX_CTRL_RATIO*100}%)`,
          fix: 'narrow-controls'
        });
      }
      if (ctrlWidth < this.MIN_CTRL_WIDTH) {
        this.issues.push({
          id: 'ctrl-too-narrow',
          severity: 'critical',
          message: `Controls panel (${ctrlWidth}px) is below minimum (${this.MIN_CTRL_WIDTH}px)`,
          fix: 'switch-to-stacked'
        });
      }
    }

    // Check 3: Horizontal overflow
    const bodyScrollWidth = document.documentElement.scrollWidth;
    const bodyClientWidth = document.documentElement.clientWidth;
    if (bodyScrollWidth > bodyClientWidth + this.OVERFLOW_TOLERANCE) {
      this.issues.push({
        id: 'horizontal-overflow',
        severity: 'critical',
        message: `Horizontal overflow detected: ${bodyScrollWidth}px vs ${bodyClientWidth}px`,
        fix: 'contain-overflow'
      });
    }

    // Check 4: Panel alignment consistency
    if (viz && ctrl) {
      const vizAlign = window.getComputedStyle(viz).textAlign;
      const ctrlAlign = window.getComputedStyle(ctrl).textAlign;
      // Check if panels have inconsistent justify/align behavior
      const vizJustify = window.getComputedStyle(viz).justifyContent;
      const vizItems = window.getComputedStyle(viz).alignItems;
      // If visualization centers content but controls doesn't, flag it
      if ((vizItems === 'center' || vizJustify === 'center') && 
          ctrl.style.justifyContent !== 'center') {
        // This is OK for controls - controls are typically left-aligned
        // But flag if the controls panel itself is oddly positioned
      }
    }

    // Check 5: Controls overflow (bottom controls hidden)
    if (ctrl) {
      const ctrlRect = ctrl.getBoundingClientRect();
      const viewportHeight = window.innerHeight;
      if (ctrlRect.bottom > viewportHeight && ctrl.style.overflowY !== 'auto') {
        this.issues.push({
          id: 'ctrl-overflow-hidden',
          severity: 'warning',
          message: 'Controls panel extends below viewport without scroll',
          fix: 'add-ctrl-scroll'
        });
      }
    }

    return this.issues;
  },

  applyFixes() {
    const container = document.querySelector('.app-container');
    if (!container) return;

    const hasCritical = this.issues.some(i => i.severity === 'critical');
    const needsStacked = this.issues.some(i => i.fix === 'switch-to-stacked');
    const needsNarrow = this.issues.some(i => i.fix === 'narrow-controls');
    const needsOverflow = this.issues.some(i => i.fix === 'contain-overflow');
    const needsCtrlScroll = this.issues.some(i => i.fix === 'add-ctrl-scroll');

    // Fix: Switch to stacked (single-column) layout
    if (needsStacked) {
      container.style.gridTemplateColumns = '1fr';
      const viz = document.querySelector('.visualization');
      const ctrl = document.querySelector('.controls');
      const expl = document.querySelector('.explanation');
      const refs = document.querySelector('.references');
      if (viz) { viz.style.gridColumn = '1'; viz.style.gridRow = '2'; }
      if (ctrl) { ctrl.style.gridColumn = '1'; ctrl.style.gridRow = '3'; ctrl.style.maxHeight = 'none'; }
      if (expl) { expl.style.gridColumn = '1'; expl.style.gridRow = '4'; }
      if (refs) { refs.style.gridColumn = '1'; refs.style.gridRow = '5'; }
    }

    // Fix: Narrow controls column
    if (needsNarrow && !needsStacked) {
      const containerWidth = container.clientWidth;
      const maxCtrlWidth = Math.floor(containerWidth * this.MAX_CTRL_RATIO);
      container.style.gridTemplateColumns = `1fr ${maxCtrlWidth}px`;
    }

    // Fix: Contain horizontal overflow
    if (needsOverflow) {
      document.body.style.overflowX = 'hidden';
      container.style.maxWidth = '100%';
      container.style.width = '100%';
    }

    // Fix: Add scroll to controls
    if (needsCtrlScroll) {
      const ctrl = document.querySelector('.controls');
      if (ctrl) {
        ctrl.style.overflowY = 'auto';
        ctrl.style.maxHeight = '70vh';
      }
    }

    // Log fixes applied
    if (this.issues.length > 0) {
      console.log('[LayoutFix] Applied fixes:', this.issues.map(i => `${i.id}(${i.severity})`));
    }
  },

  run() {
    this.check();
    this.applyFixes();
    return this.issues;
  }
};

// Run on load
LayoutFix.run();

// Run on resize (debounced)
let layoutFixTimer;
window.addEventListener('resize', () => {
  clearTimeout(layoutFixTimer);
  layoutFixTimer = setTimeout(() => {
    // Reset inline styles first so we re-check from CSS baseline
    const container = document.querySelector('.app-container');
    if (container) {
      container.style.gridTemplateColumns = '';
      container.style.maxWidth = '';
      container.style.width = '';
    }
    document.body.style.overflowX = '';
    LayoutFix.run();
  }, 200);
});
```

## Check Reference

| Check ID | What It Detects | Severity | Auto-Fix |
|----------|----------------|----------|----------|
| `viz-too-narrow` | Visualization width < 320px | critical | Switch to stacked layout |
| `viz-ratio-low` | Visualization < 55% of container | warning | Narrow controls column |
| `ctrl-too-wide` | Controls > 35% of container | warning | Narrow controls column |
| `ctrl-too-narrow` | Controls < 200px | critical | Switch to stacked layout |
| `horizontal-overflow` | Body scroll > client width | critical | Contain overflow |
| `ctrl-overflow-hidden` | Controls extend below viewport | warning | Add scroll to controls |

## CSS Best Practices (Preventive)

These CSS rules prevent most layout issues before the auto-fix script needs to intervene:

### 1. Use `minmax()` for Grid Columns

```css
/* BAD: Fixed controls width */
.app-container {
  grid-template-columns: 1fr 280px;
}

/* GOOD: Flexible with minimums */
.app-container {
  grid-template-columns: minmax(320px, 1fr) minmax(200px, 280px);
}
```

### 2. Add a Medium Breakpoint (768-1024px)

Many layout issues occur in the "tablet" range where the side-by-side layout starts to break:

```css
/* Medium screens: stack visualization and controls */
@media (max-width: 900px) {
  .app-container {
    grid-template-columns: 1fr;
    grid-template-rows: auto auto auto auto auto;
  }
  .visualization { grid-column: 1; grid-row: 2; }
  .controls { grid-column: 1; grid-row: 3; max-height: none; }
  .explanation { grid-column: 1; grid-row: 4; }
  .references { grid-column: 1; grid-row: 5; }
}
```

### 3. Consistent Panel Alignment

All panels should use the same alignment strategy — `stretch` for the grid cell (default), with internal content aligned via padding:

```css
/* All panels share these base styles */
.visualization, .controls, .explanation, .references {
  background: var(--panel-bg);
  border-radius: var(--radius);
  border: 1px solid var(--border);
  box-shadow: var(--shadow);
  padding: 16px;
}

/* Visualization: center the canvas within its cell */
.visualization {
  display: flex;
  align-items: center;
  justify-content: center;
}

/* Controls: left-align content (natural for form elements) */
.controls {
  display: flex;
  flex-direction: column;
  gap: 14px;
}

/* Explanation: left-align text (natural for reading) */
.explanation {
  /* default block flow is fine */
}
```

### 4. Prevent Content Overflow

```css
/* Prevent any panel from overflowing the grid */
.visualization, .controls, .explanation, .references {
  min-width: 0;  /* Allow grid items to shrink below content size */
  overflow-wrap: break-word;
}

/* Canvas must not push container wider */
.visualization canvas {
  max-width: 100%;
  height: auto;
}
```

### 5. Controls Scroll Safety

```css
.controls {
  max-height: 70vh;
  overflow-y: auto;
  /* Smooth scroll for better UX */
  scrollbar-width: thin;
  scrollbar-color: var(--border) transparent;
}

.controls::-webkit-scrollbar {
  width: 6px;
}

.controls::-webkit-scrollbar-thumb {
  background: var(--border);
  border-radius: 3px;
}
```

## Integration Checklist

When building a teaching tool, verify these layout quality criteria:

- [ ] Grid uses `minmax()` for column definitions (no bare fixed widths)
- [ ] Medium breakpoint (900px) switches to stacked layout
- [ ] All panels share consistent border-radius, padding, and shadow
- [ ] Visualization has `min-width: 0` to allow grid shrinking
- [ ] Canvas has `max-width: 100%` to prevent overflow
- [ ] Controls panel has `max-height` + `overflow-y: auto`
- [ ] No horizontal scrollbar at any viewport width (320px-1920px)
- [ ] LayoutFix script is included and runs on load
- [ ] LayoutFix runs on resize (debounced)
- [ ] Test at widths: 320px, 500px, 768px, 900px, 1024px, 1200px, 1440px
