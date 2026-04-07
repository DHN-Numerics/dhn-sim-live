# DHN Sim Live

**Real-time interactive 2D heat equation solver running entirely in the browser.**

<p align="center">
  <img src="preview_cpu.png" width="550" alt="DHN Sim Live — CPU Package thermal simulation with brush-drawn heat sources">
</p>

<p align="center">
  <em>CPU Package geometry with brush-drawn heat sources — real-time FTCS solver, inferno colormap</em>
</p>

<p align="center">
  <a href="https://www.dhn-numerics.com/sim-live"><strong>▶ Try the Live Demo</strong></a> &nbsp;·&nbsp;
  <a href="https://www.dhn-numerics.com">DHN Website</a> &nbsp;·&nbsp;
  <a href="https://github.com/DHN-Numerics">All Repositories</a>
</p>

> Developed by [Differential Hub Numerics (DHN)](https://www.dhn-numerics.com) — simulation-driven engineering.

---

## What Is This

DHN Sim Live is a **fully client-side** thermal simulation tool that solves the 2D heat equation in real time. No backend, no installation, no dependencies — open `index.html` in any modern browser and you have a working FDM solver with interactive controls.

It is designed as a **proof-of-concept** for what DHN aims to deliver: accessible, real-time simulation tools for engineers who need quick thermal insights without the overhead of commercial FEA software.

### Key Features

- **Real-time solver** — explicit FTCS (Forward-Time Central-Space) finite difference scheme with automatic stability guard ($r = \alpha \Delta t / \Delta x^2 \leq 0.24$)
- **Interactive controls** — adjust grid resolution, thermal diffusivity, time step, and boundary temperatures with instant feedback
- **Heat source tool** — draw and erase thermal sources directly on the domain with adjustable brush size and temperature
- **5 preset geometries** — Empty domain, Heatsink (fin array), Plate with hole, L-shaped pipe, CPU package with die and IHS
- **Temperature profile chart** — real-time 1D temperature profile (horizontal or vertical) with adjustable position
- **Steady-state detection** — automatic convergence detection with residual monitoring
- **Timeline scrubbing** — rewind and replay the simulation history after convergence
- **3 colormaps** — Inferno, Jet, Viridis
- **Export** — download results as CSV (full temperature matrix) or PNG (annotated heatmap)
- **Hover readout** — point-wise temperature at cursor position
- **Solver statistics** — iteration count, simulation time, T_max, T_min, FPS, degrees of freedom, residual

---

## The Physics

We solve the 2D unsteady heat (diffusion) equation:

$$\frac{\partial T}{\partial t} = \alpha \nabla^2 T$$

where $T(x, y, t)$ is the temperature field and $\alpha$ is the thermal diffusivity.

### Numerical Method

The solver uses the **explicit FTCS** (Forward-Time Central-Space) finite difference scheme:

$$T_{i,j}^{n+1} = T_{i,j}^n + r \left( T_{i+1,j}^n + T_{i-1,j}^n + T_{i,j+1}^n + T_{i,j-1}^n - 4T_{i,j}^n \right)$$

where $r = \alpha \Delta t / \Delta x^2$ is the mesh Fourier number. The scheme is **conditionally stable**: it requires $r \leq 0.25$ for 2D problems. The solver enforces $r \leq 0.24$ as a safety margin.

### Solid obstacles

Geometry presets introduce solid (non-conducting) cells into the domain. The solver uses an **immersed boundary** approach: solid cells maintain their prescribed temperature, and fluid cells adjacent to solid boundaries use the solid temperature as a Neumann-like mirror condition.

### Boundary Conditions

All four domain edges support **Dirichlet** (prescribed temperature) boundary conditions, adjustable in real time via sliders. Some geometries lock certain edges where the solid fills the boundary.

---

## Preset Geometries

| Preset | Description | Use Case |
|--------|-------------|----------|
| **Empty** | Standard rectangular domain | Basic heat conduction studies |
| **Heatsink** | Fin array with hot base plate | Electronics cooling, thermal management |
| **Plate + Hole** | Square plate with central circular void | Stress/thermal concentration analysis |
| **L-Pipe** | Elbow section with blocked corner | Pipe flow thermal analysis |
| **CPU Package** | Die on IHS frame with thermal pads | Chip-level thermal simulation |

<p align="center">
  <img src="preview.png" width="450" alt="DHN Sim Live — basic heat conduction">
</p>
<p align="center"><em>Empty domain — hot bottom wall, boundary-driven conduction to steady state</em></p>

---

## Repository Structure

```
dhn-sim-live/
├── index.html      # Complete application (single file, ~1000 lines)
├── preview.png     # Preview image for README
├── LICENSE          # MIT
└── README.md
```

The entire application is contained in a single HTML file with embedded CSS and JavaScript. No build step, no bundler, no framework — pure vanilla JS with Canvas API for rendering.

---

## Usage

### Run locally

```bash
git clone https://github.com/DHN-Numerics/dhn-sim-live.git
cd dhn-sim-live
open index.html          # macOS
# or
xdg-open index.html      # Linux
# or just double-click index.html on any OS
```

### Deploy

Since it's a single HTML file, deployment is trivial:
- Copy `index.html` to any static hosting (GitHub Pages, Netlify, S3, etc.)
- No server required — everything runs client-side

---

## Technical Architecture

```
┌─────────────────────────────────────────────────┐
│                  Browser (Client)                │
│                                                  │
│  ┌──────────┐  ┌──────────┐  ┌───────────────┐  │
│  │ Controls │→ │  Solver  │→ │   Renderer    │  │
│  │ (sliders,│  │  (FTCS   │  │  (Canvas API, │  │
│  │  presets, │  │  Float64 │  │   colormap,   │  │
│  │  draw)   │  │  Array)  │  │   overlay)    │  │
│  └──────────┘  └──────────┘  └───────────────┘  │
│       ↕              ↕              ↕            │
│  ┌──────────┐  ┌──────────┐  ┌───────────────┐  │
│  │ Geometry │  │ Timeline │  │   Profile     │  │
│  │ (solids, │  │ (snap-   │  │   Chart       │  │
│  │  BCs)    │  │  shots)  │  │   (1D plot)   │  │
│  └──────────┘  └──────────┘  └───────────────┘  │
│                                                  │
│  requestAnimationFrame loop (~60 FPS)            │
└─────────────────────────────────────────────────┘
```

### Performance

| Grid Size | DoF | Steps/Frame | Effective FPS |
|:---------:|:---:|:-----------:|:-------------:|
| 30×30 | 900 | 8 | 60 |
| 80×80 | 6,400 | 8 | 55–60 |
| 120×120 | 14,400 | 8 | 40–50 |
| 200×200 | 40,000 | 8 | 15–25 |

Performance depends on the browser and hardware. Chrome/Edge with V8 JIT typically achieves the best throughput.

---

## Roadmap: From 2D to 3D

This 2D browser solver is a **prototype** that validates our solver architecture and UX design. The natural next step is extending to **3D thermal simulation** — but this introduces fundamental computational challenges:

| Challenge | 2D (current) | 3D (target) |
|-----------|:------------:|:-----------:|
| Grid points (N³) | 6,400 (80²) | 512,000 (80³) |
| Memory | ~100 KB | ~8 MB |
| FLOPS per step | ~25K | ~2M |
| Real-time feasible? | ✅ Browser JS | ❌ Requires GPU/HPC |

A 3D grid with the same resolution has **80× more unknowns**, making real-time browser execution impractical. Achieving interactive 3D simulation requires:

- **WebGPU / CUDA compute shaders** for massively parallel stencil operations
- **Multigrid solvers** instead of explicit FTCS (which converges too slowly in 3D)
- **Cloud-based compute** with result streaming for industrial-scale grids (10⁶+ cells)
- **Adaptive mesh refinement** to concentrate resolution where it matters

These are exactly the challenges that motivate our work on [HPC solver benchmarking](https://github.com/DHN-Numerics/hpc-solver-benchmark) and our research into scalable simulation infrastructure.

---

## Related DHN Projects

| Repository | Description |
|------------|-------------|
| [heat-equation-2d](https://github.com/DHN-Numerics/heat-equation-2d) | Crank–Nicolson FDM solver for 2D heat equation (Python) |
| [hpc-solver-benchmark](https://github.com/DHN-Numerics/hpc-solver-benchmark) | Parallel solver benchmarking — strong/weak scaling analysis |
| [navier-stokes-cavity](https://github.com/DHN-Numerics/navier-stokes-cavity) | 2D incompressible Navier–Stokes solver (Chorin projection) |
| [fem-structural-2d](https://github.com/DHN-Numerics/fem-structural-2d) | FEM solver for 2D linear elasticity (CST elements) |

---

## License

MIT — see [LICENSE](LICENSE).

---

<p align="center">
  <strong>DHN — Differential Hub Numerics</strong><br>
  <a href="https://www.dhn-numerics.com">dhn-numerics.com</a> · <a href="mailto:info@dhn-numerics.com">info@dhn-numerics.com</a>
</p>
