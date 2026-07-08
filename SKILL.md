---
name: interactive-teaching-tool
version: 1.0.1
author: Rachel_eco
license: MIT
description: Build HTML interactive teaching tools for college courses. Creates self-contained HTML files with parameter-adjustable virtual simulations, animations, and dynamic visualizations suitable for both classroom projection and student self-study. Includes built-in knowledge verification against textbooks and research, with source annotations displayed in the tool. Use this skill whenever a teacher or instructor asks to create an interactive demo, simulation, visualization, teaching aid, teaching widget, classroom tool, classroom demo, virtual experiment, virtual lab, online experiment, student experiment, interactive diagram, applet, or educational widget — even if they don't explicitly say "interactive" or "teaching tool." Also trigger when the request involves making a concept "visual," "clickable," "adjustable," "hands-on," "playable," "explorable," or "what-if" for students, or when the request mentions 备课, 课件, 仿真, 模拟, 互动, 演示, 虚拟实验, 交互演示, 交互式, 教学动画, 教学工具, 教学辅助, 辅助教学, 教学软件, 课堂演示, 可视化, 可调参数, 参数化, or 在线实验.
metadata:
  openclaw:
    primaryEnv: ""
    requires:
      env: []
      bins: []
    optional:
      env: []
---

# Interactive Teaching Tool Builder

Create self-contained HTML interactive teaching tools that bring academic concepts to life through simulation, animation, and dynamic visualization.

## Why This Skill Exists

Static slides and textbook diagrams leave students watching passively. An interactive tool lets them *play* with parameters, see cause-and-effect in real time, and build intuition that lectures alone cannot provide. This skill bridges the gap between "I want to explain X" and "here's a tool that makes X tangible."

## Core Principles

1. **Self-contained**: Every tool is a single `.html` file — no server, no build step, no external dependencies beyond CDN libraries. Open it in a browser and it works.
2. **Dual-mode**: Every tool supports both **Teaching Mode** (guided walkthrough with step-by-step explanations) and **Exploration Mode** (free parameter adjustment). The user toggles between them.
3. **Knowledge-grounded**: Before writing any simulation logic, verify the underlying science/math against reliable sources. Annotate those sources in the tool's "References" panel.
4. **Accessible**: Works on projectors (large text, high contrast), laptops, and mobile. Keyboard-navigable. Respects `prefers-reduced-motion`.

## Workflow

Follow these steps in order. Do not skip steps.

### Step 1: Understand the Teaching Goal

Ask the user (or infer from context):

- **Subject & topic**: What course? What specific concept?
- **Learning objectives**: What should students understand after using the tool? (List 2-4 specific outcomes.)
- **Target audience**: Undergrads? Grad students? Non-majors? This affects default complexity.
- **Tool type preference** (if any): simulation / animation / data visualization / interactive diagram / virtual experiment
- **Specific parameters** the user wants students to adjust
- **Any textbook or paper** the user wants as the primary knowledge source

If the user provides a textbook reference, note it — it will be the primary knowledge anchor. If not, you will search for authoritative sources in Step 2.

### Step 2: Knowledge Verification

This step is critical. The simulation must be grounded in correct knowledge.

**2a. Identify knowledge claims**

List every factual claim the tool will encode. For example, a population dynamics simulation encodes: "Logistic growth follows dN/dt = rN(1 - N/K)", "Carrying capacity K is the equilibrium population", etc.

**2b. Verify against sources**

For each claim:
1. If the user provided a textbook reference, verify the claim against that textbook (search online for the relevant section/equation if needed).
2. Search for the claim in peer-reviewed or authoritative educational sources (university course pages, Khan Academy, OpenStax, scholarly articles).
3. If sources conflict, prefer the user's cited textbook, then the most authoritative source (peer-reviewed > textbook > educational site > Wikipedia).

**2c. Record sources**

For each verified claim, record:
- The claim (short statement)
- Source title
- Source type (textbook / paper / educational-resource / standards-body)
- URL or citation
- Verification status: confirmed / approximate / simplified-for-pedagogy

If a claim is *simplified for pedagogy* (e.g., ignoring air resistance in a projectile demo), explicitly note what was simplified and why, so the tool can display this caveat.

**2d. Handle uncertainty**

If you cannot verify a claim with confidence:
- Flag it in the tool with a visible note: "This parameter is based on [approximation]. See References for details."
- Never silently encode unverified knowledge as fact.

Read `references/knowledge-verification.md` for the detailed verification protocol and example source records.

### Step 3: Design the Interaction

Before writing code, plan the interaction:

**3a. Parameters and controls**

Define every adjustable parameter:
| Parameter | Symbol | Default | Range | Step | Unit | Pedagogical role |
|-----------|--------|---------|-------|------|------|------------------|
| e.g., Growth rate | r | 0.5 | 0.01–2.0 | 0.01 | 1/s | Controls how fast population grows |

The "Pedagogical role" column explains *why* this parameter matters for learning — this becomes the tooltip text in Teaching Mode.

**3b. Visual representation**

Choose the rendering approach:
- **Canvas 2D**: Best for particle systems, field visualizations, most simulations
- **SVG**: Best for geometric constructions, diagrams with clickable elements
- **CSS animations**: Best for simple transitions, highlighting, UI state changes
- **Three.js** (via CDN): Best for 3D molecular structures, 3D fields, stereographic projections

Default to Canvas 2D unless the topic clearly needs 3D or precise geometry.

**3c. Layout**

Use this standard layout (read `references/layout-guide.md` for CSS details and `references/layout-auto-fix.md` for runtime self-healing):

```
+--------------------------------------------------+
|  [Topic Title]          [Teaching] [Exploration]  |
+--------------------------------------------------+
|  +---Main Visualization Area---+  +--Controls--+ |
|  |                              |  | Param 1   | |
|  |   (canvas / svg / 3d)       |  | Param 2   | |
|  |                              |  | ...       | |
|  +------------------------------+  | [Reset]   | |
|                                    | [Play]    | |
|  +---Explanation Panel----------+  +-----------+ |
|  | Current state explanation    |                 |
|  | (updates dynamically)        |  +--References-+ |
|  +-------------------------------+  | [1] ...    | |
|                                      | [2] ...    | |
|                                      +-----------+ |
+--------------------------------------------------+
```

**Layout alignment rules (prevent the "controls squeezed right" problem):**

1. **Grid columns must use `minmax()`** — never bare fixed widths like `280px`. Use `minmax(200px, 280px)` so the controls column can shrink gracefully.
2. **Visualization area must have `min-width: 0`** — this allows the grid item to shrink below its content size, preventing overflow.
3. **All panels share identical border-radius, padding, and shadow** — visual consistency across the layout.
4. **Canvas must have `max-width: 100%`** — prevents the canvas from pushing the container wider than the viewport.
5. **Medium breakpoint at 900px** — between 768-900px, switch to a stacked (single-column) layout. The old 768px breakpoint was too late; controls were already squeezed at ~850px.
6. **Controls panel: `max-height: 70vh` + `overflow-y: auto`** — ensures bottom controls remain accessible even on short viewports.

**3d. Teaching Mode walkthrough**

Define 3-6 guided steps that walk students through the concept:
1. Each step sets specific parameter values and highlights a visual feature
2. Each step has an explanation paragraph
3. Steps build on each other (later steps reference earlier observations)

### Step 4: Build the HTML

Now write the self-contained HTML file. Follow these conventions:

**4a. File structure**

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>[Topic] - Interactive Teaching Tool</title>
  <style>
    /* All CSS here — no external stylesheets */
  </style>
</head>
<body>
  <!-- Layout per Step 3c -->
  <script>
    /* All JS here — no external scripts except CDN libraries */
  </script>
</body>
</html>
```

**4b. CSS conventions**

- Use CSS custom properties for theming: `--primary`, `--bg`, `--text`, `--accent`, `--panel-bg`
- Default to a light, high-contrast theme suitable for projectors
- Use `rem` units for scalability
- Include a `@media (prefers-reduced-motion: reduce)` block that disables animations
- **Grid columns use `minmax()`** — e.g., `grid-template-columns: minmax(320px, 1fr) minmax(200px, 280px)` — never bare fixed widths
- **Three responsive breakpoints:**
  - `≤ 900px`: Stack vertically (single column) — controls below visualization
  - `≤ 500px`: Compact mobile — smaller fonts, tighter padding
  - `> 900px`: Side-by-side layout (two columns)
- **All grid items must have `min-width: 0`** — prevents content from overflowing the grid cell
- **Canvas: `max-width: 100%; height: auto;`** — prevents canvas from pushing container wider
- **Controls panel: `max-height: 70vh; overflow-y: auto;`** — ensures scroll when controls exceed viewport

**4c. JavaScript conventions**

- Use `const`/`let`, never `var`
- Wrap everything in an IIFE or DOMContentLoaded listener
- Use `requestAnimationFrame` for animation loops — never `setInterval` for rendering
- Separate concerns: `state` object holds all parameters, `render()` draws the visualization, `update()` advances the simulation, `explain()` updates the explanation panel
- Every slider/input immediately updates `state` and calls `render()` — no "Apply" button needed (instant feedback is the whole point)
- Include a `reset()` function that restores defaults

**4d. Required features**

Every tool MUST include:

1. **Mode toggle**: "Teaching Mode" / "Exploration Mode" button in the header
2. **Parameter controls**: Sliders (with value display), number inputs, or dropdowns for every parameter from Step 3a
3. **Dynamic explanation panel**: Text that updates based on current parameter values and simulation state
4. **Play/Pause/Reset**: For time-based simulations
5. **References panel**: Collapsible panel listing all knowledge sources from Step 2c, formatted as:
   ```
   [1] Author, Title, Edition/Page, Year — [URL or citation]
       Verified claim: "..."
   ```
6. **Knowledge caveats**: If any claim was simplified-for-pedagogy, display a clearly marked note (e.g., "Note: Air resistance is neglected in this model. See [2] for the full treatment.")
7. **Accessibility**: All controls have `aria-label`, visualization has a text description for screen readers, keyboard navigation works
8. **Layout auto-fix script**: Embed the `LayoutFix` runtime checker (from `references/layout-auto-fix.md`) that detects and auto-corrects layout problems on load and resize — controls squeezed too narrow, visualization compressed, horizontal overflow, misaligned panels

**4e. Teaching Mode implementation**

When Teaching Mode is active:
- Show a step indicator: "Step 2 of 5"
- Disable free parameter adjustment (parameters are set by the current step)
- Show the step's explanation in the explanation panel
- "Next" / "Previous" buttons advance through steps
- Each step can optionally trigger an animation sequence

When Exploration Mode is active:
- All parameters are freely adjustable
- Explanation panel shows a general description that updates with parameter changes
- Step indicator is hidden

**4f. Internationalization**

If the user's context is Chinese (default for this skill), all UI text should be in Chinese. If English, use English. The `lang` attribute on `<html>` must match.

### Step 5: Quality Check

Before delivering, verify:

- [ ] Open the HTML in a browser (or review the code carefully) — does it render without errors?
- [ ] Every parameter control actually affects the visualization
- [ ] Teaching Mode steps progress correctly and each shows the right explanation
- [ ] Exploration Mode allows free adjustment
- [ ] References panel lists all sources with verification status
- [ ] Knowledge caveats are visible where applicable
- [ ] Responsive layout works (imagine resizing to 768px width)
- [ ] No external dependencies that require a server (CDN is OK)
- [ ] The file is truly self-contained (single .html)
- [ ] **Numerical stability**: Test with extreme parameter values (e.g., r=2.0 in population dynamics, very small/large rate constants). Ensure no NaN, Infinity, or visual glitches.
- [ ] **Boundary parameters**: Verify behavior at slider min/max values — no clipping artifacts, overflow, or division-by-zero errors.
- [ ] **Animation cleanup**: Ensure `cancelAnimationFrame` is called on pause/reset to prevent orphaned animation loops.
- [ ] **Layout: Grid uses `minmax()`** — no bare fixed-width columns like `280px` in `grid-template-columns`
- [ ] **Layout: Medium breakpoint (900px)** — stacked layout kicks in before controls get squeezed
- [ ] **Layout: No horizontal scrollbar** — test at widths 320px, 500px, 768px, 900px, 1024px, 1200px, 1440px
- [ ] **Layout: Panel alignment consistent** — all panels share same border-radius, padding, shadow; no mixed center/left alignment
- [ ] **Layout: Controls scrollable** — `max-height: 70vh` + `overflow-y: auto` on controls panel
- [ ] **Layout: LayoutFix script runs** — check browser console for `[LayoutFix]` messages; no critical issues should remain
- [ ] **Layout: Canvas not overflowing** — `max-width: 100%` on canvas, `min-width: 0` on grid items

### Step 6: Deliver

Save the HTML file to the output directory and present it to the user. Include:

1. The HTML file path
2. A brief description of what the tool does
3. The list of adjustable parameters
4. The knowledge sources used
5. Any caveats or simplifications noted

Offer to refine: adjust parameters, add features, fix styling, or create additional tools for related concepts.

---

## Common Simulation Patterns

Read `references/simulation-patterns.md` for implementation patterns for common teaching scenarios:

- **Differential equation solvers**: Euler, RK4 for ODEs
- **Particle systems**: N-body, molecular dynamics
- **Field visualizations**: Vector fields, contour plots, heat maps
- **Statistical demonstrations**: Sampling, CLT, hypothesis testing
- **Geometric constructions**: Interactive proofs, transformations
- **Wave phenomena**: Superposition, interference, diffraction
- **Chemical kinetics**: Reaction dynamics, equilibrium
- **Ecological models**: Population dynamics, food webs, succession

Each pattern includes a code skeleton and notes on numerical stability.

---

## CDN Libraries

These are the only approved external dependencies (loaded via CDN):

| Library | Use case | CDN URL |
|---------|----------|---------|
| Three.js | 3D rendering | `https://cdn.jsdelivr.net/npm/three@0.160/build/three.min.js` |
| Chart.js | Data plots & charts | `https://cdn.jsdelivr.net/npm/chart.js@4/dist/chart.umd.min.js` |
| MathJax | Equation rendering | `https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js` |
| D3.js | Advanced data visualization | `https://cdn.jsdelivr.net/npm/d3@7/dist/d3.min.js` |

Only include a library if the tool genuinely needs it. Most simulations can be built with plain Canvas 2D.

---

## Tips for Great Teaching Tools

- **Start simple, add complexity**: A tool with 3 well-tuned parameters is better than one with 15 confusing ones. You can always add "Advanced" controls behind a toggle.
- **Make the default state interesting**: When the tool first loads, the default parameters should produce a visually engaging result — not a blank canvas.
- **Connect math to visuals**: When a parameter changes, briefly flash the relevant equation in the explanation panel so students see the link.
- **Use color meaningfully**: Don't use 7 random colors. Pick a semantic palette (e.g., blue = input, red = output, green = equilibrium).
- **Animate transitions**: When Teaching Mode sets new parameter values, animate the transition rather than jumping — it helps students see *how* the system responds.
- **Include a "What if?" prompt**: In Exploration Mode, suggest experiments: "Try setting r > 1. What happens to the population? Why?"

---

## Common Pitfalls & Debugging

When building teaching tools, watch for these frequent issues:

### Animation & Rendering

| Pitfall | Symptom | Fix |
|---------|---------|-----|
| Orphaned animation loops | CPU stays high after Pause/Reset | Always call `cancelAnimationFrame(animationId)` in togglePlay() and reset(); set `animationId = null` |
| Always-running animation loop | CPU waste when simulation is paused | Only call `requestAnimationFrame` when `state.playing === true`; don't run a perpetual loop |
| Canvas not clearing | Previous frames bleed through | Call `ctx.clearRect(0, 0, w, h)` at the start of every `render()` |
| DPR blur on Retina | Canvas looks blurry | Set `canvas.width = container.clientWidth * dpr` and `ctx.setTransform(dpr, 0, 0, dpr, 0, 0)` |
| Resize not handled | Canvas stretches/distorts on window resize | Listen for `resize` event with debounced `render()` call |

### Numerical Stability

| Pitfall | Symptom | Fix |
|---------|---------|-----|
| Euler divergence | Population explodes to Infinity | Clamp values: `N = Math.max(0, Math.min(1e15, N))`; consider RK4 for stiff systems |
| Division by zero | NaN appears in display | Guard divisions: `result = denominator !== 0 ? numerator / denominator : 0` |
| Time step too large | Oscillations or instability | For RK4, keep `dt ≤ 0.1`; for Euler, keep `dt ≤ 0.01` for oscillatory systems |
| Floating point drift | Values slowly creep away from expected | Periodically re-snap to exact values (e.g., `if (Math.abs(N - K) < 1e-10) N = K`) |
| Exponential overflow | `Math.exp(x)` returns Infinity | Clamp exponent: `Math.exp(Math.min(x, 700))` (exp(709) ≈ Infinity) |

### UI & Accessibility

| Pitfall | Symptom | Fix |
|---------|---------|-----|
| Missing aria-labels | Screen readers announce "button" with no context | Add `aria-label` to every interactive element |
| No keyboard focus styles | Tab-navigable elements invisible | Add `:focus-visible` outlines (see base-template.html) |
| Sliders disabled without explanation | Students confused why they can't adjust | Show a tooltip or note: "Parameters are set by the current teaching step" |
| No reduced-motion support | Animations run for users who disabled them | Include `@media (prefers-reduced-motion: reduce)` CSS block |
| Color-only encoding | Colorblind users miss information | Never use color as the sole differentiator; add patterns, labels, or shapes |

### Knowledge Verification

| Pitfall | Symptom | Fix |
|---------|---------|-----|
| Unverified equations | Wrong simulation behavior | Always verify against 2+ sources before encoding |
| Wrong textbook edition | Page numbers don't match | Always record edition number in source record |
| Simplification not documented | Students think the model is exact | Add a `.caveat` note explaining what was simplified |
| Missing Chinese sources | Chinese students can't verify claims | Cross-reference with Chinese textbooks (see knowledge-verification.md) |

### Layout & Alignment

| Pitfall | Symptom | Fix |
|---------|---------|-----|
| Fixed-width controls column | Controls squeezed to narrow strip on medium screens | Use `minmax(200px, 280px)` instead of bare `280px` in grid-template-columns |
| No medium breakpoint | Layout breaks between 768-1024px (controls overlap or compress visualization) | Add `@media (max-width: 900px)` breakpoint that switches to stacked layout |
| Mixed alignment | Visualization centered but controls left-aligned, looks disjointed | All panels use `stretch` grid alignment (default); center only canvas within visualization via flex |
| Canvas overflow | Horizontal scrollbar appears | Add `max-width: 100%` on canvas, `min-width: 0` on grid items, `overflow-wrap: break-word` |
| Controls extend below viewport | Bottom buttons (Play/Reset) hidden, no scroll | Add `max-height: 70vh; overflow-y: auto` on controls panel |
| No runtime layout check | Layout issues only visible at specific viewport widths | Embed LayoutFix script (see layout-auto-fix.md) — auto-detects and corrects on load + resize |
| Grid item content overflow | Long text or equations push panel wider than grid cell | Add `min-width: 0` on all grid items; use `overflow-wrap: break-word` |
