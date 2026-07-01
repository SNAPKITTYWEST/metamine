# METAMINE

> **A 2D esolang where every program is a minefield, every path is a proof, and every detonation mutates the canvas.**

**Sweep the field. Collapse the cube. Render the proof.**

---

## 🎨 Interactive Art Museum

**[→ Open the Museum](https://snapkittywest.github.io/metamine/)**

The museum is an interactive single-page application featuring:

- **WebGL Rupture Shader** — Real-time minefield visualization with mouse interaction
- **p5.js Exhibit Canvases** — Six generative art pieces powered by METAMINE execution
- **Interactive Minefield** — Click to place mines, execute to generate glitch art
- **Glitch Effects** — Mouse trail, scan lines, and animated rupture bars

---

## ⛏ The Language

METAMINE is an esoteric programming language where code is written as ASCII minefields.

### Instruction Set

| Symbol | Name | Operation |
|--------|------|-----------|
| `0` | VOID | Advance / no operation |
| `1` | SEED | Push cell resonance to stack |
| `2` | DROP | Pop stack |
| `3` | FUSE | Add top two values |
| `4` | CUT | Subtract top two values |
| `5` | FORGE | Multiply top two values |
| `6` | ECHO | Output as character |
| `7` | LISTEN | Input character |
| `8` | GATE | Jump to nearest mine |
| `M` | RUPTURE | Branch if stack ≠ 0, explode neighbors |
| `Ω` | SEAL | Halt and seal execution |
| `☉` | ORIGIN | Starting point |
| `◇` `△` `⬡` `⌹` `○` | Sacred | Decorative / resonance markers |

### Example

```minesweep
☉ 1 3 5 6 0
0 M 0 ◇ 0 8
1 5 △ 0 M 6
0 0 2 4 0 Ω
⬡ 0 M 0 ⌹ ○
```

---

## 🖥 Usage

### Browser

Open `index.html` in any modern browser. No build step required.

### Node.js

```bash
# Clone the repo
git clone https://github.com/SNAPKITTYWEST/metamine.git
cd metamine

# Run the interpreter
node interpreter.mjs examples/hello.meta

# Generate sacred geometry art
node interpreter.mjs examples/sacred-hexagon.meta --art sacred --svg sacred.svg

# Generate glitch art
node interpreter.mjs examples/glitch-matrix.meta --art glitch --svg glitch.svg
```

---

## 🏛 Architecture

```
METAMINE Board
     ↓
Sweep Execution
     ↓
Cell Reveals
     ↓
Mine Rupture
     ↓
Symbols Detach from Grid
     ↓
Canvas/SVG Animation
     ↓
Final WORM Seal
```

### Core Modules

- `index.html` — Interactive museum with shaders + p5.js
- `interpreter.mjs` — Core stack machine (Node.js)
- `metatron-grid.mjs` — Grid parsing & mine adjacency
- `glitch-renderer.mjs` — ANSI + SVG output
- `code-art.mjs` — Visual art generator
- `seal.mjs` — SHA-256 WORM trace seal

---

## 🎭 Art Modes

### Sacred Geometry

Metatron's Cube rendered through mine resonance. Each node is a proof step.

### Glitch Art

Grid pixels with scan lines, noise filters, and rupture explosion bars.

### Pixel Art

Color-coded cells with execution path overlay and rupture glow effects.

---

## 🔐 WORM Seal

Every execution is sealed with a SHA-256 hash of the execution trace.

```
╔══════════════════════════════════════════════════════════╗
║  METAMINE WORM SEAL                                      ║
╠══════════════════════════════════════════════════════════╣
║  Hash:    8bdf4b04bd7ff84b...                            ║
║  Steps:   72 / 10000                                     ║
║  Output:  (none)                                         ║
╚══════════════════════════════════════════════════════════╝
```

---

## 🌐 Constellation

Part of the [SNAPKITTYWEST](https://github.com/SNAPKITTYWEST) constellation.

```
☉ SNAPKITTYWEST
├── metamine — Interactive art museum
├── bob-reasoning-engine — Sovereign reasoning
├── orbital-trust-deed — Satellite visualization
└── sovereign-ai-standard — AI standards
```

---

## 📜 License

MIT — The code becomes the artifact.

---

> **The code does not run on the page. The code breaks out of it.**
