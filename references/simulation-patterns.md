# Common Simulation Patterns

Implementation patterns for frequently-encountered teaching scenarios. Each pattern includes a code skeleton and notes on numerical stability.

> **Layout reminder**: Every pattern below must be wrapped in the standard CSS Grid layout from `layout-guide.md` — use `minmax()` columns, 900px breakpoint, `LayoutFix` script, and shared panel styles. Never use bare fixed-width columns like `1fr 280px`.

## Table of Contents

1. [Differential Equation Solvers](#differential-equation-solvers)
2. [Particle Systems](#particle-systems)
3. [Field Visualizations](#field-visualizations)
4. [Statistical Demonstrations](#statistical-demonstrations)
5. [Geometric Constructions](#geometric-constructions)
6. [Wave Phenomena](#wave-phenomena)
7. [Chemical Kinetics](#chemical-kinetics)
8. [Ecological Models](#ecological-models)

---

## Differential Equation Solvers

### Euler Method (First-Order)

Simple, intuitive, good for teaching. Use when the ODE is not stiff and accuracy requirements are low.

```javascript
// Euler method for dy/dt = f(t, y)
function eulerStep(f, t, y, dt) {
  return y + f(t, y) * dt;
}

// Integrate from t0 to t1
function eulerIntegrate(f, t0, y0, t1, dt) {
  const steps = Math.ceil((t1 - t0) / dt);
  const h = (t1 - t0) / steps;
  let t = t0, y = y0;
  const trajectory = [{t, y}];
  for (let i = 0; i < steps; i++) {
    y = eulerStep(f, t, y, h);
    t += h;
    trajectory.push({t, y});
  }
  return trajectory;
}
```

**Stability note**: Euler is unstable for stiff equations. If dt > 2/|lambda_max|, the solution diverges. For teaching, this is actually useful — let students discover instability by increasing dt.

### Runge-Kutta 4 (Fourth-Order)

More accurate, still reasonably simple. Use when Euler's error is visible.

```javascript
// RK4 for dy/dt = f(t, y)
function rk4Step(f, t, y, dt) {
  const k1 = f(t, y);
  const k2 = f(t + dt/2, y + k1 * dt/2);
  const k3 = f(t + dt/2, y + k2 * dt/2);
  const k4 = f(t + dt, y + k3 * dt);
  return y + (k1 + 2*k2 + 2*k3 + k4) * dt / 6;
}
```

### System of ODEs

For multiple coupled variables (e.g., predator-prey):

```javascript
// RK4 for system: dY/dt = F(t, Y) where Y is an array
function rk4SystemStep(F, t, Y, dt) {
  const n = Y.length;
  const k1 = F(t, Y);
  const k2 = F(t + dt/2, Y.map((y, i) => y + k1[i] * dt/2));
  const k3 = F(t + dt/2, Y.map((y, i) => y + k2[i] * dt/2));
  const k4 = F(t + dt, Y.map((y, i) => y + k3[i] * dt));
  return Y.map((y, i) => y + (k1[i] + 2*k2[i] + 2*k3[i] + k4[i]) * dt / 6);
}
```

---

## Particle Systems

### Basic Particle

```javascript
class Particle {
  constructor(x, y, vx, vy, mass = 1) {
    this.x = x; this.y = y;
    this.vx = vx; this.vy = vy;
    this.mass = mass;
    this.trail = [];
  }
  
  update(dt, ax, ay) {
    this.vx += ax * dt;
    this.vy += ay * dt;
    this.x += this.vx * dt;
    this.y += this.vy * dt;
    this.trail.push({x: this.x, y: this.y});
    if (this.trail.length > 200) this.trail.shift();
  }
}
```

### N-Body Gravitational Simulation

```javascript
function computeForces(particles, G) {
  const forces = particles.map(() => ({fx: 0, fy: 0}));
  for (let i = 0; i < particles.length; i++) {
    for (let j = i + 1; j < particles.length; j++) {
      const dx = particles[j].x - particles[i].x;
      const dy = particles[j].y - particles[i].y;
      const r = Math.max(Math.sqrt(dx*dx + dy*dy), 0.01); // softening
      const F = G * particles[i].mass * particles[j].mass / (r * r);
      const fx = F * dx / r, fy = F * dy / r;
      forces[i].fx += fx; forces[i].fy += fy;
      forces[j].fx -= fx; forces[j].fy -= fy;
    }
  }
  return forces;
}
```

**Stability note**: The softening parameter (0.01 above) prevents singularity at r=0. For teaching, use a fixed softening; for research, use adaptive timestepping.

---

## Field Visualizations

### Vector Field (Arrow Plot)

```javascript
function drawVectorField(ctx, fieldFn, xMin, xMax, yMin, yMax, spacing) {
  for (let x = xMin; x <= xMax; x += spacing) {
    for (let y = yMin; y <= yMax; y += spacing) {
      const {fx, fy} = fieldFn(x, y);
      const mag = Math.sqrt(fx*fx + fy*fy);
      if (mag < 0.001) continue;
      const scale = Math.min(spacing * 0.8, spacing * 0.4 * Math.log(1 + mag));
      const nx = fx / mag * scale, ny = fy / mag * scale;
      drawArrow(ctx, x, y, x + nx, y + ny);
    }
  }
}
```

### Contour Plot (Marching Squares)

For scalar fields f(x,y) = C. Use marching squares algorithm:

1. Evaluate f on a grid
2. For each cell, determine which corners are above/below the contour level
3. Interpolate edge crossings
4. Connect crossings to form contour segments

This is complex to implement from scratch. For teaching tools, a simpler approach:

```javascript
// Approximate contour: draw filled regions where f(x,y) is near C
function drawContour(ctx, f, level, xMin, xMax, yMin, yMax, resolution, tolerance) {
  const dx = (xMax - xMin) / resolution;
  const dy = (yMax - yMin) / resolution;
  for (let i = 0; i < resolution; i++) {
    for (let j = 0; j < resolution; j++) {
      const x = xMin + i * dx, y = yMin + j * dy;
      if (Math.abs(f(x, y) - level) < tolerance) {
        ctx.fillRect(x, y, dx, dy);
      }
    }
  }
}
```

---

## Statistical Demonstrations

### Central Limit Theorem Demo

```javascript
function cltDemo(sampleSize, numSamples, sourceDist) {
  const means = [];
  for (let s = 0; s < numSamples; s++) {
    let sum = 0;
    for (let i = 0; i < sampleSize; i++) {
      sum += sourceDist();
    }
    means.push(sum / sampleSize);
  }
  return means;
}

// Example source distributions
const uniformDist = () => Math.random();
const exponentialDist = (lambda = 1) => -Math.log(1 - Math.random()) / lambda;
```

### Bootstrap Confidence Interval

```javascript
function bootstrap(data, statistic, numResamples, alpha) {
  const stats = [];
  for (let i = 0; i < numResamples; i++) {
    const resample = data.map(() => data[Math.floor(Math.random() * data.length)]);
    stats.push(statistic(resample));
  }
  stats.sort((a, b) => a - b);
  const lo = Math.floor(numResamples * alpha / 2);
  const hi = Math.ceil(numResamples * (1 - alpha / 2));
  return {ci_low: stats[lo], ci_high: stats[hi], stats};
}
```

---

## Geometric Constructions

### Interactive Triangle

```javascript
// Drag vertices, show angles, sides, and area in real time
function triangleInfo(A, B, C) {
  const ab = Math.hypot(B.x-A.x, B.y-A.y);
  const bc = Math.hypot(C.x-B.x, C.y-B.y);
  const ca = Math.hypot(A.x-C.x, A.y-C.y);
  const angleA = Math.acos((ab*ab + ca*ca - bc*bc) / (2*ab*ca));
  const angleB = Math.acos((ab*ab + bc*bc - ca*ca) / (2*ab*bc));
  const angleC = Math.PI - angleA - angleB;
  const area = Math.abs((B.x-A.x)*(C.y-A.y) - (C.x-A.x)*(B.y-A.y)) / 2;
  return {sides: {ab, bc, ca}, angles: {A: angleA, B: angleB, C: angleC}, area};
}
```

---

## Wave Phenomena

### Wave Superposition

```javascript
function superposeWaves(x, t, waves) {
  // waves = [{amplitude, frequency, phase, direction}]
  return waves.reduce((sum, w) => {
    return sum + w.amplitude * Math.sin(w.direction * x - w.frequency * t + w.phase);
  }, 0);
}
```

### Standing Wave

```javascript
function standingWave(x, t, n, L, amplitude) {
  // n = mode number, L = string length
  const k = n * Math.PI / L;
  const omega = k; // assuming c = 1
  return amplitude * Math.sin(k * x) * Math.cos(omega * t);
}
```

---

## Chemical Kinetics

### First-Order Reaction: A -> B

```javascript
// d[A]/dt = -k[A], d[B]/dt = k[A]
function firstOrderKinetics(A0, k, t) {
  const A = A0 * Math.exp(-k * t);
  const B = A0 - A;
  return {A, B};
}
```

### Reversible Reaction: A <=> B

```javascript
// d[A]/dt = -kf[A] + kr[B]
function reversibleKinetics(A0, kf, kr, t) {
  const Keq = kf / kr;
  const A_eq = A0 / (1 + Keq);
  const A = A_eq + (A0 - A_eq) * Math.exp(-(kf + kr) * t);
  const B = A0 - A;
  return {A, B};
}
```

---

## Ecological Models

### Lotka-Volterra (Predator-Prey)

```javascript
// dR/dt = aR - bRF  (prey)
// dF/dt = cbRF - dF  (predator)
function lotkaVolterra(t, Y, params) {
  const [R, F] = Y;
  const {a, b, c, d} = params;
  return [
    a * R - b * R * F,      // dR/dt
    c * b * R * F - d * F   // dF/dt
  ];
}
```

### Competitive Exclusion

```javascript
// Two species competing for the same resource
// dN1/dt = r1*N1*(1 - N1/K1 - alpha12*N2/K1)
// dN2/dt = r2*N2*(1 - N2/K2 - alpha21*N1/K2)
function competitionModel(t, Y, params) {
  const [N1, N2] = Y;
  const {r1, r2, K1, K2, a12, a21} = params;
  return [
    r1 * N1 * (1 - N1/K1 - a12*N2/K1),
    r2 * N2 * (1 - N2/K2 - a21*N1/K2)
  ];
}
```

### Succession Model (Stochastic)

```javascript
// Simple stochastic succession: each cell can be empty, early, mid, or late species
const EMPTY = 0, EARLY = 1, MID = 2, LATE = 3;

function successionStep(grid, rows, cols, transitionProbs) {
  const newGrid = grid.map(row => [...row]);
  for (let r = 0; r < rows; r++) {
    for (let c = 0; c < cols; c++) {
      if (Math.random() < transitionProbs[grid[r][c]]) {
        newGrid[r][c] = Math.min(grid[r][c] + 1, LATE);
      }
    }
  }
  return newGrid;
}
```

---

## Numerical Stability Notes

| Pattern | Common instability | Fix |
|---------|-------------------|-----|
| Euler ODE | Divergence when dt too large | Adaptive dt or switch to RK4 |
| N-body | Singularity at r=0 | Softening parameter |
| Logistic growth | Overshoot K with large dt | Clamp N to [0, K] after each step |
| Wave superposition | Aliasing if frequency > Nyquist | Ensure dt < 1/(2*f_max) |
| Stochastic models | Variance explosion | Use exact distributions where possible (e.g., Poisson for rare events) |

For teaching tools, it's often acceptable to use simple methods with small timesteps. The instability itself can be a teaching moment — let students discover what happens when they push parameters too far.
