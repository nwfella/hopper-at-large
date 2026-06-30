# 🐸 Hopper at Large

**A faithful single-file HTML5 canvas homage to Frogger (1981)**

[![Live Demo](https://img.shields.io/badge/LIVE-DEMO-brightgreen?style=for-the-badge)](https://nwfella.github.io/hopper-at-large/)
[![MIT License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## 🎮 Play Now

**→ https://nwfella.github.io/hopper-at-large/**

No installs, no plugins — open in any modern browser and press **Space** (desktop) or **Tap** (mobile) to start.

---

## 🕹️ Gameplay

Guide your frog across a multi-lane highway and a treacherous river to reach 5 home nests:

- **5 lanes of traffic** — cars, trucks, racecars, bulldozers, and semi trucks at different speeds
- **5 lanes of river** — ride logs, dodge alligators, and pray the turtles don't submerge beneath you
- **5 home nests** — fill them all to advance to the next level
- **60-second time limit** — reduced each level
- **3 lives** — one squish and you're back at the start

### Controls

| Desktop | Action |
|---------|--------|
| `↑` / `W` | Hop Up |
| `↓` / `S` | Hop Down |
| `←` / `A` | Hop Left |
| `→` / `D` | Hop Right |
| `Space` | Start / Restart |

**Mobile:** On-screen D-pad with directional arrows.

---

## ✨ Features

| Feature | Detail |
|---------|--------|
| **Single-file HTML** | Zero dependencies, zero build step |
| **Canvas 2D** | Pixel-art style sprites drawn entirely with canvas primitives |
| **Web Audio API** | Synthesized sound effects — hop, splat, splash, score, game over |
| **6 levels** | Progressive difficulty (faster traffic, tighter logs, shorter time) |
| **Medal system** | Bronze (500) → Silver (1500) → Gold (3000) → Platinum (5000) |
| **High score** | Persisted via localStorage |
| **CRT scanlines** | Retro arcade cosmetic overlay |
| **Mobile responsive** | Adaptive scaling, D-pad touch controls, orientation lock prompt |
| **Animated river** | Gentle wave lines, submerged turtle cycles, alligator eyes |
| **Particle system** | Splat/splash effects, nest celebrations, object-pooled for performance |

---

## 🏗️ Tech Stack

- **Canvas 2D API** — all rendering
- **Web Audio API** — sound synthesis (no audio files)
- **requestAnimationFrame** — fixed-timestep game loop (60fps)
- **localStorage** — high score persistence
- **Pointer Events API** — unified touch/mouse input
- **CSS Grid** — D-pad touch overlay layout
- **Zero external dependencies** — not even a font file

---

## 🐸 The Frog

Hand-drawn with canvas primitives — green body, white eyes with directional pupils, expressive legs. No spritesheets, no emoji, no external assets. Faces the direction of your last hop.

---

## 📄 License

MIT — see [LICENSE](LICENSE).

Built as a portfolio project. Not affiliated with Konami or Sega.
