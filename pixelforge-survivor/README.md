# PixelSurvivor

**Student Name:** [Your Full Name]
**Student ID:** [Your Student ID]

---

## Links

| | URL |
|---|---|
| **Live URL** | *(paste your Netlify / Vercel URL here after deploying)* |
| **GitHub Repo** | *(paste your public GitHub URL here)* |

---

## What Is This?

PixelSurvivor is a browser-based survival game built with **Vue 3 + Vite + SCSS**.

The player pilots a pixel spaceship and must dodge falling hazards for as long as possible. Every second survived earns one point. Hazards spawn faster and move quicker as the score climbs, making the game progressively harder. When health reaches zero, a Game Over overlay shows the final score and a Restart button.

---

## Chosen Interaction Model

**All-4-directions keyboard dodge — Arrow Keys or WASD.**

I researched two existing browser survival games:

1. **Dodge the Creeps** (Godot tutorial game) — the player moves freely in all directions to avoid enemies that close in from every edge. Effective but the two-axis simultaneous movement can feel overwhelming for complete beginners.
2. **Flappy Bird** — a single-button mechanic with an extremely low skill floor; fun for 30 seconds but limited strategic depth.

I chose a **keyboard dodge with full 2D movement** because it sits between the two: the controls are instant to understand ("arrow keys to dodge"), yet the varying hazard speeds, random positions, and occasional side-drifting hazards create real tension that keeps a 60-second session genuinely exciting. This suits a youth coding camp audience — participants can pick it up in seconds but still feel challenged, which makes it a good starting point for discussing game mechanics.

---

## Vue Concepts Demonstrated

| Concept | Where |
|---|---|
| `ref()` | `score`, `health`, `isPlaying`, `isGameOver`, `playerX`, `playerY`, `hazards`, `hitFlash`, `selectedMode` in `App.vue` |
| `reactive()` | `bestTimes` object (per-mode high-score tracker) in `App.vue` |
| `computed()` | `activeModeConfig`, `spawnInterval`, `barClass` (health colour) |
| `watch()` | Observes `Math.floor(score / 10)` — reschedules spawn interval on difficulty tier change |
| `setInterval` + `onUnmounted` | Score timer, spawn timer, physics tick — all cleared on game over **and** on component unmount |
| `Math.random()` | Hazard X position, size, falling speed, drift, shape, and colour — visible variety every spawn |
| `v-if` / `v-for` | Screen switching (`isPlaying`, `isGameOver`), star field, health bar segments, stats rows |
| Props + `emit` | Every child receives data as props; `GameBoard` emits `move`, `GameOver` emits `restart` / `menu` |

---

## SCSS Features Used

All styles live in `<style lang="scss">` blocks inside each Vue SFC, with shared tokens in `src/styles/global.scss`:

| Feature | Detail |
|---|---|
| `$variables` | Full colour palette, spacing scale, font stacks |
| `@mixin glow($color, $size)` | Reusable neon box-shadow — used on panels and the canvas border |
| `@mixin text-glow($color)` | Neon text-shadow applied to all HUD values |
| `@mixin pixel-border($color)` | Combines border + glow for card frames |
| `@mixin neon-button($bg, $color)` | Standardised button with hover/active states |
| Nesting | Throughout all components — e.g. `.hud > .block > .value.time` |
| `@keyframes` | `twinkle`, `pulse-lo`, `glitch`, `fade-in`, `pulse-badge` |

---

## Component Structure

```
App.vue                      Root — owns ALL reactive state
├── GameHUD.vue              Pure display: timer, health bar, score, mode badge
│                            Props in. No side effects.
├── GameBoard.vue            Canvas rendering + keyboard input (RAF loop)
│                            Emits { dx, dy } on each frame — never writes parent state.
└── GameOver.vue             Game-over overlay (v-if)
                             Emits 'restart' or 'menu'. Shows score, time, best.
```

---

## Bonus Features (all 3 implemented)

1. **High-score tracker** — `reactive({ easy, normal, hard })` tracks the best survival time per mode in Vue state. Resets on page refresh (no backend needed).
2. **Difficulty settings toggle** — Easy / Normal / Hard selector on the start screen. Each mode independently adjusts base spawn rate, minimum spawn interval, step size, and hazard speed multiplier.
3. **SVG-style player character** — The spaceship is drawn entirely using Canvas 2D API calls (fuselage rectangle, wing triangles, cockpit ellipse, engine radial gradient) — no image files.

---

## Challenge Encountered & Solution

**Challenge:** The hazard spawn timer (`setInterval`) needs to get faster every 10 points, but a running interval cannot change its own delay mid-execution.

**Solution:** I used Vue's `watch()` to observe `Math.floor(score.value / 10)`. Whenever this integer increments (a new difficulty tier), the watcher fires `rescheduleSpawn()`, which clears the old interval and starts a fresh one using the updated `spawnInterval` computed value. This is purely declarative — the watcher reacts to data change rather than imperatively tracking time — which aligns with Vue's reactivity model and keeps the code clean.

---

## Tech Stack

| Tool | Version |
|---|---|
| Vue 3 | ^3.5 |
| Vite | ^6.3 |
| SCSS (sass) | ^1.89 |
| @vitejs/plugin-vue | ^5.2 |
| Node.js | ≥ 18 |

---

## Run Locally

```bash
# 1. Install dependencies
npm install

# 2. Start development server
npm run dev

# 3. Open http://localhost:5173 in your browser
```

## Build for Production

```bash
npm run build
# Output → dist/
```

## Deploy to Netlify

1. Push your code to a **public** GitHub repository.
2. Log in to [Netlify](https://netlify.com) → **Add new site → Import an existing project**.
3. Connect GitHub and select your repository.
4. Set build settings:
   - **Build command:** `npm run build`
   - **Publish directory:** `dist`
5. Click **Deploy site**.
6. Copy the live URL into the **Links** table above.
