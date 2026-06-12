<template>
  <div class="game-wrapper">

    <!-- ── Decorative star field ──────────────────────────── -->
    <div class="stars" aria-hidden="true">
      <span
        v-for="star in stars"
        :key="star.id"
        class="star"
        :style="star.style"
      />
    </div>

    <!-- ── START SCREEN ──────────────────────────────────── -->
    <div v-if="!isPlaying && !isGameOver" class="start-screen">
      <div class="start-card">
        <div class="logo">PIXEL<span>SURVIVOR</span></div>
        <p class="tagline">Dodge the hazards. Survive as long as you can.</p>

        <!-- BONUS: Difficulty settings toggle -->
        <div class="diff-picker">
          <p class="diff-heading">SELECT DIFFICULTY</p>
          <div class="diff-row">
            <button
              v-for="mode in DIFFICULTY_MODES"
              :key="mode.key"
              class="btn-diff"
              :class="[`mode-${mode.key}`, { active: selectedMode === mode.key }]"
              @click="selectedMode = mode.key"
            >
              {{ mode.label }}
            </button>
          </div>
          <p class="diff-desc">{{ activeModeConfig.desc }}</p>
        </div>

        <div class="controls-hint">
          <span>Arrow Keys</span><span class="sep">or</span><span>WASD — all 4 directions</span>
        </div>

        <!-- BONUS: High-score display per mode -->
        <p v-if="bestTimes[selectedMode] > 0" class="best-label">
          BEST ({{ activeModeConfig.label }}): {{ bestTimes[selectedMode] }}s
        </p>

        <button class="btn-start" @click="startGame">▶ START GAME</button>
        <p class="studio">PixelForge Studio</p>
      </div>
    </div>

    <!-- ── ACTIVE GAME ────────────────────────────────────── -->
    <div v-if="isPlaying" class="game-area">
      <!--
        GameHUD receives ALL display state as props.
        No manual DOM manipulation — Vue reactivity drives every value.
      -->
      <GameHUD
        :score="score"
        :health="health"
        :survival-time="survivalTime"
        :level="level"
        :best-time="bestTimes[selectedMode]"
        :mode-label="activeModeConfig.label"
        :mode-key="selectedMode"
      />

      <!--
        GameBoard handles Canvas rendering + keyboard input.
        It emits { dx, dy } back up — no direct state mutation.
      -->
      <GameBoard
        :hazards="hazards"
        :player-x="playerX"
        :player-y="playerY"
        :is-playing="isPlaying"
        :health="health"
        :flash="hitFlash"
        @move="onMove"
      />
    </div>

    <!-- ── GAME OVER OVERLAY (v-if drives visibility) ────── -->
    <GameOver
      v-if="isGameOver"
      :score="score"
      :survival-time="survivalTime"
      :is-new-best="isNewBest"
      :best-time="bestTimes[selectedMode]"
      :mode-label="activeModeConfig.label"
      :mode-key="selectedMode"
      @restart="restartGame"
      @menu="goMenu"
    />

  </div>
</template>

<script setup>
/**
 * App.vue — Root component
 *
 * Owns ALL reactive game state so child components stay pure
 * (props in, events out). Demonstrates:
 *   ref(), reactive(), computed(), watch(), setInterval, onUnmounted
 */
import { ref, reactive, computed, watch, onUnmounted } from 'vue'
import GameBoard from './components/GameBoard.vue'
import GameHUD   from './components/GameHUD.vue'
import GameOver  from './components/GameOver.vue'

// ── Canvas / player dimensions ──────────────────────────────
const CANVAS_W  = 720
const CANVAS_H  = 460
const PLAYER_W  = 44
const PLAYER_H  = 44

// ── Difficulty presets ──────────────────────────────────────
const DIFFICULTY_MODES = [
  { key: 'easy',   label: 'EASY',   desc: 'Slower hazards — great for first-timers.' },
  { key: 'normal', label: 'NORMAL', desc: 'The intended challenge. Good luck.'       },
  { key: 'hard',   label: 'HARD',   desc: 'Fast spawns from the start. Survive.'    },
]

const MODE_CONFIGS = {
  easy:   { label: 'EASY',   desc: 'Slower hazards — great for first-timers.', baseSpawn: 2000, minSpawn: 550, spawnStep: 55,  speedMult: 0.72 },
  normal: { label: 'NORMAL', desc: 'The intended challenge. Good luck.',        baseSpawn: 1400, minSpawn: 280, spawnStep: 90,  speedMult: 1.0  },
  hard:   { label: 'HARD',   desc: 'Fast spawns from the start. Survive.',      baseSpawn: 850,  minSpawn: 160, spawnStep: 125, speedMult: 1.5  },
}

// ── Reactive state (ref / reactive) ────────────────────────
const selectedMode = ref('normal')     // chosen before game starts
const isPlaying    = ref(false)
const isGameOver   = ref(false)
const isNewBest    = ref(false)

const score        = ref(0)            // increments each second → drives HUD
const health       = ref(100)          // 0–100, decrements on hit → drives health bar
const survivalTime = ref(0)            // seconds alive
const level        = ref(1)            // 1 + floor(score / 10)
const playerX      = ref(0)
const playerY      = ref(0)
const hazards      = ref([])           // array of active hazard objects
const hitFlash     = ref(false)        // triggers red screen flash

// BONUS: per-mode high-score tracker (resets on page refresh — no backend needed)
const bestTimes = reactive({ easy: 0, normal: 0, hard: 0 })

// ── Computed: active mode config ────────────────────────────
const activeModeConfig = computed(() => MODE_CONFIGS[selectedMode.value])

// ── Computed: current spawn interval (ms) ──────────────────
//   Gets smaller every 10 points → difficulty scales over time
const spawnInterval = computed(() => {
  const cfg  = activeModeConfig.value
  const tier = Math.floor(score.value / 10)
  return Math.max(cfg.minSpawn, cfg.baseSpawn - tier * cfg.spawnStep)
})

// ── Watch: reschedule spawn when difficulty tier changes ────
watch(
  () => Math.floor(score.value / 10),
  () => { if (isPlaying.value) rescheduleSpawn() }
)

// ── Interval handles ────────────────────────────────────────
let _scoreTimer = null
let _spawnTimer = null
let _tickTimer  = null
let _hazardId   = 0

// ── Decorative stars (generated once, static after mount) ──
const stars = Array.from({ length: 85 }, (_, i) => ({
  id: i,
  style: {
    left:              `${Math.random() * 100}%`,
    top:               `${Math.random() * 100}%`,
    width:             `${Math.random() * 2.4 + 0.4}px`,
    height:            `${Math.random() * 2.4 + 0.4}px`,
    opacity:           (Math.random() * 0.65 + 0.2).toFixed(2),
    animationDuration: `${(Math.random() * 3 + 2).toFixed(1)}s`,
    animationDelay:    `${(Math.random() * 4).toFixed(1)}s`,
  },
}))

// ── Game lifecycle ──────────────────────────────────────────
function startGame() {
  // Reset all state
  isPlaying.value    = true
  isGameOver.value   = false
  isNewBest.value    = false
  score.value        = 0
  health.value       = 100
  survivalTime.value = 0
  level.value        = 1
  hazards.value      = []
  playerX.value      = CANVAS_W / 2 - PLAYER_W / 2
  playerY.value      = CANVAS_H - PLAYER_H - 16

  // Score increments each tick (setInterval — cleared on game over / unmount)
  _scoreTimer = setInterval(() => {
    score.value++
    survivalTime.value++
    level.value = 1 + Math.floor(score.value / 10)
  }, 1000)

  // Physics tick at ~60 fps
  _tickTimer = setInterval(physicsTick, 16)

  scheduleSpawn()
}

function restartGame() {
  stopAllTimers()
  isGameOver.value = false
  startGame()
}

function goMenu() {
  stopAllTimers()
  isGameOver.value = false
  isPlaying.value  = false
}

function endGame() {
  stopAllTimers()
  isPlaying.value  = false
  isGameOver.value = true

  const mode = selectedMode.value
  if (survivalTime.value > bestTimes[mode]) {
    bestTimes[mode] = survivalTime.value
    isNewBest.value = true
  }
}

// Clear all intervals — called on game over AND via onUnmounted
function stopAllTimers() {
  clearInterval(_scoreTimer)
  clearInterval(_spawnTimer)
  clearInterval(_tickTimer)
  _scoreTimer = null
  _spawnTimer = null
  _tickTimer  = null
}

// Must clean up on component unmount to prevent memory leaks
onUnmounted(stopAllTimers)

// ── Hazard spawning ─────────────────────────────────────────
const HAZARD_COLORS  = ['#ff3c3c', '#ff7b00', '#ff3cac', '#a855f7', '#facc15', '#22d3ee']
const HAZARD_SHAPES  = ['rect', 'diamond', 'triangle']

function scheduleSpawn() {
  _spawnTimer = setInterval(spawnHazard, spawnInterval.value)
}

function rescheduleSpawn() {
  clearInterval(_spawnTimer)
  _spawnTimer = null
  scheduleSpawn()
}

function spawnHazard() {
  // Math.random() produces visible variety in position, size, speed, shape, color
  const w     = Math.random() * 24 + 18
  const h     = Math.random() * 24 + 18
  const cfg   = activeModeConfig.value
  const base  = (1.8 + level.value * 0.42) * cfg.speedMult
  const speed = base + Math.random() * 1.3
  // Occasional drifting hazards that move sideways (adds strategic depth)
  const drift = Math.random() < 0.25 ? (Math.random() - 0.5) * 2.2 : 0

  hazards.value.push({
    id:    ++_hazardId,
    x:     Math.random() * (CANVAS_W - w),
    y:     -h - 6,
    w,
    h,
    speed,
    drift,
    color: HAZARD_COLORS[Math.floor(Math.random() * HAZARD_COLORS.length)],
    shape: HAZARD_SHAPES[Math.floor(Math.random() * HAZARD_SHAPES.length)],
  })
}

// ── Physics tick: move hazards + AABB collision ─────────────
let _invincible = false   // brief invincibility after a hit
let _invTimer   = null

function physicsTick() {
  if (!isPlaying.value) return

  const pL = playerX.value
  const pR = playerX.value + PLAYER_W
  const pT = playerY.value
  const pB = playerY.value + PLAYER_H
  const inset = 7

  const alive = []

  for (const h of hazards.value) {
    h.y += h.speed
    h.x  = Math.max(0, Math.min(CANVAS_W - h.w, h.x + h.drift))

    // AABB collision (with small inset for forgiving feel)
    if (
      !_invincible &&
      (h.x + h.w) > (pL + inset) &&
      h.x          < (pR - inset) &&
      (h.y + h.h) > (pT + inset) &&
      h.y          < (pB - inset)
    ) {
      health.value = Math.max(0, health.value - 20)
      flashHit()
      startInvincibility()
      if (health.value <= 0) { endGame(); return }
      continue   // remove hazard that landed a hit
    }

    if (h.y <= CANVAS_H + 12) alive.push(h)
  }

  hazards.value = alive
}

// Brief invincibility window so one hazard can't deal multiple hits
function startInvincibility() {
  _invincible = true
  clearTimeout(_invTimer)
  _invTimer = setTimeout(() => { _invincible = false }, 600)
}

// Red flash on damage
let _flashTimer = null
function flashHit() {
  hitFlash.value = true
  clearTimeout(_flashTimer)
  _flashTimer = setTimeout(() => { hitFlash.value = false }, 190)
}

// ── Player movement (emitted from GameBoard) ────────────────
function onMove({ dx, dy }) {
  playerX.value = Math.max(0, Math.min(CANVAS_W - PLAYER_W, playerX.value + dx))
  playerY.value = Math.max(0, Math.min(CANVAS_H - PLAYER_H, playerY.value + dy))
}
</script>

<style lang="scss">
@use './styles/global' as *;

// ── Wrapper ─────────────────────────────────────────────────
.game-wrapper {
  position: relative;
  width: 100vw;
  height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: $color-bg-deep;
  overflow: hidden;
}

// ── Stars ────────────────────────────────────────────────────
.stars {
  position: absolute;
  inset: 0;
  pointer-events: none;

  .star {
    position: absolute;
    border-radius: 50%;
    background: #fff;
    animation: twinkle linear infinite;
  }
}

@keyframes twinkle {
  0%, 100% { opacity: 0.15; transform: scale(1);   }
  50%       { opacity: 1;   transform: scale(1.5); }
}

// ── Start screen ─────────────────────────────────────────────
.start-screen {
  z-index: 10;
  display: flex;
  align-items: center;
  justify-content: center;
}

.start-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: $sp-md;
  padding: $sp-xl;
  width: 470px;
  @include panel;
  @include pixel-border($color-primary);
  text-align: center;

  .logo {
    font-family: $font-pixel;
    font-size: 1.9rem;
    letter-spacing: 0.06em;
    @include text-glow($color-primary);

    span {
      color: $color-secondary;
      @include text-glow($color-secondary);
    }
  }

  .tagline {
    font-size: 0.76rem;
    color: $color-text-dim;
    line-height: 1.5;
  }

  // Difficulty picker
  .diff-picker {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: $sp-sm;
    width: 100%;
    padding: $sp-md;
    background: rgba(255, 255, 255, 0.025);
    border: 1px solid $color-border;
    border-radius: 6px;

    .diff-heading {
      font-family: $font-pixel;
      font-size: 0.45rem;
      color: $color-text-dim;
      letter-spacing: 0.18em;
    }

    .diff-row {
      display: flex;
      gap: $sp-sm;
      width: 100%;

      .btn-diff {
        flex: 1;
        padding: $sp-sm;
        font-family: $font-pixel;
        font-size: 0.52rem;
        border-radius: 4px;
        border: 2px solid transparent;
        background: rgba(255, 255, 255, 0.04);
        color: $color-text-dim;
        cursor: pointer;
        letter-spacing: 0.06em;
        transition: all 0.14s ease;

        &:hover { background: rgba(255,255,255,0.08); color: $color-text; }

        &.active {
          &.mode-easy   { border-color: $color-health-hi;  color: $color-health-hi;  background: rgba(57,255,20,0.1);    @include glow($color-health-hi, 5px);  }
          &.mode-normal { border-color: $color-primary;    color: $color-primary;    background: rgba(0,229,255,0.1);    @include glow($color-primary, 5px);    }
          &.mode-hard   { border-color: $color-secondary;  color: $color-secondary;  background: rgba(255,60,172,0.1);   @include glow($color-secondary, 5px);  }
        }
      }
    }

    .diff-desc {
      font-size: 0.68rem;
      color: $color-text-dim;
      min-height: 1.2em;
    }
  }

  // Controls hint
  .controls-hint {
    display: flex;
    align-items: center;
    gap: $sp-sm;
    font-family: $font-pixel;
    font-size: 0.55rem;
    color: $color-accent;
    padding: $sp-xs $sp-md;
    background: rgba(249, 199, 79, 0.07);
    border: 1px solid rgba(249, 199, 79, 0.28);
    border-radius: 4px;

    .sep { font-family: $font-ui; font-size: 0.72rem; color: $color-text-dim; }
  }

  .best-label {
    font-family: $font-pixel;
    font-size: 0.6rem;
    color: $color-accent;
    @include text-glow($color-accent);
  }

  .btn-start {
    @include neon-button($color-secondary, $color-secondary);
    width: 100%;
    padding: $sp-md;
    font-size: 0.82rem;
    letter-spacing: 0.1em;
    border-radius: 4px;
  }

  .studio {
    font-size: 0.58rem;
    color: $color-text-dim;
    letter-spacing: 0.16em;
    text-transform: uppercase;
  }
}

// ── Active game container ─────────────────────────────────
.game-area {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0;
  z-index: 5;
}
</style>
