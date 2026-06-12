<!--
  GameBoard.vue
  Handles:
    • HTML Canvas 2D rendering (background, SVG-style player ship, hazards)
    • Keyboard input (Arrow Keys / WASD, all 4 directions)
    • requestAnimationFrame game loop for smooth 60fps drawing
    • Emits { dx, dy } to parent — never mutates state directly
-->
<template>
  <div class="board-wrap" :class="{ flash: flash }">
    <canvas
      ref="canvasEl"
      :width="CANVAS_W"
      :height="CANVAS_H"
      class="canvas"
    />
  </div>
</template>

<script setup>
import { ref, watch, onMounted, onUnmounted } from 'vue'

// ── Constants ──────────────────────────────────────────────
const CANVAS_W   = 720
const CANVAS_H   = 460
const PLAYER_W   = 44
const PLAYER_H   = 44
const SPEED      = 6

const props = defineProps({
  hazards:  { type: Array,   required: true },
  playerX:  { type: Number,  required: true },
  playerY:  { type: Number,  required: true },
  isPlaying:{ type: Boolean, required: true },
  health:   { type: Number,  required: true },
  flash:    { type: Boolean, default: false },
})

const emit = defineEmits(['move'])

const canvasEl = ref(null)
const keys     = new Set()
let   rafId    = null

// ── Keyboard listeners ─────────────────────────────────────
function onKeyDown(e) {
  keys.add(e.code)
  // Prevent page scroll from arrow keys during play
  if (['ArrowUp','ArrowDown','ArrowLeft','ArrowRight','Space'].includes(e.code)) {
    e.preventDefault()
  }
}
function onKeyUp(e)   { keys.delete(e.code) }

// ── RAF loop ───────────────────────────────────────────────
function loop() {
  if (props.isPlaying) {
    processInput()
    render()
  }
  rafId = requestAnimationFrame(loop)
}

function processInput() {
  const left  = keys.has('ArrowLeft')  || keys.has('KeyA')
  const right = keys.has('ArrowRight') || keys.has('KeyD')
  const up    = keys.has('ArrowUp')    || keys.has('KeyW')
  const down  = keys.has('ArrowDown')  || keys.has('KeyS')

  const dx = (right ? SPEED : 0) - (left ? SPEED : 0)
  const dy = (down  ? SPEED : 0) - (up   ? SPEED : 0)

  if (dx !== 0 || dy !== 0) emit('move', { dx, dy })
}

// ── Rendering ──────────────────────────────────────────────
function render() {
  const canvas = canvasEl.value
  if (!canvas) return
  const ctx = canvas.getContext('2d')

  // Background gradient
  ctx.clearRect(0, 0, CANVAS_W, CANVAS_H)
  const bg = ctx.createLinearGradient(0, 0, 0, CANVAS_H)
  bg.addColorStop(0, '#06061a')
  bg.addColorStop(1, '#0c0c2a')
  ctx.fillStyle = bg
  ctx.fillRect(0, 0, CANVAS_W, CANVAS_H)

  // Subtle grid lines for depth
  ctx.strokeStyle = 'rgba(0,229,255,0.04)'
  ctx.lineWidth   = 1
  for (let x = 0; x < CANVAS_W; x += 60) {
    ctx.beginPath(); ctx.moveTo(x, 0); ctx.lineTo(x, CANVAS_H); ctx.stroke()
  }
  for (let y = 0; y < CANVAS_H; y += 60) {
    ctx.beginPath(); ctx.moveTo(0, y); ctx.lineTo(CANVAS_W, y); ctx.stroke()
  }

  // Hazards
  for (const h of props.hazards) drawHazard(ctx, h)

  // Player ship (drawn with Canvas 2D — SVG-style shapes)
  drawPlayer(ctx, props.playerX, props.playerY, props.health)
}

// ── Draw hazard ────────────────────────────────────────────
function drawHazard(ctx, h) {
  ctx.save()
  ctx.shadowColor = h.color
  ctx.shadowBlur  = 14
  ctx.fillStyle   = h.color

  const cx = h.x + h.w / 2
  const cy = h.y + h.h / 2

  if (h.shape === 'diamond') {
    ctx.beginPath()
    ctx.moveTo(cx, h.y)
    ctx.lineTo(h.x + h.w, cy)
    ctx.lineTo(cx, h.y + h.h)
    ctx.lineTo(h.x, cy)
    ctx.closePath()
    ctx.fill()
  } else if (h.shape === 'triangle') {
    ctx.beginPath()
    ctx.moveTo(cx, h.y)
    ctx.lineTo(h.x + h.w, h.y + h.h)
    ctx.lineTo(h.x, h.y + h.h)
    ctx.closePath()
    ctx.fill()
  } else {
    rrect(ctx, h.x, h.y, h.w, h.h, 4)
    ctx.fill()
    // Inner highlight
    ctx.shadowBlur  = 0
    ctx.strokeStyle = 'rgba(255,255,255,0.3)'
    ctx.lineWidth   = 1
    rrect(ctx, h.x + 2, h.y + 2, h.w - 4, h.h - 4, 2)
    ctx.stroke()
  }

  ctx.restore()
}

// ── Draw player (spaceship made entirely from Canvas primitives) ─
function drawPlayer(ctx, px, py, hp) {
  ctx.save()

  // Colour shifts with health — green → amber → red
  const shipColor = hp > 60 ? '#00e5ff' : hp > 30 ? '#f9c74f' : '#ff3c3c'

  ctx.shadowColor = shipColor
  ctx.shadowBlur  = 20
  ctx.fillStyle   = shipColor

  // Fuselage (centre body)
  rrect(ctx, px + 14, py + 8, 16, 30, 5)
  ctx.fill()

  // Left wing
  ctx.beginPath()
  ctx.moveTo(px,      py + 30)
  ctx.lineTo(px + 14, py + 20)
  ctx.lineTo(px + 14, py + 40)
  ctx.closePath()
  ctx.fill()

  // Right wing
  ctx.beginPath()
  ctx.moveTo(px + PLAYER_W,      py + 30)
  ctx.lineTo(px + PLAYER_W - 14, py + 20)
  ctx.lineTo(px + PLAYER_W - 14, py + 40)
  ctx.closePath()
  ctx.fill()

  // Cockpit dome (dark fill + glare)
  ctx.shadowBlur  = 0
  ctx.fillStyle   = '#080820'
  ctx.beginPath()
  ctx.ellipse(px + 22, py + 17, 6, 8, 0, 0, Math.PI * 2)
  ctx.fill()

  ctx.fillStyle = 'rgba(255,255,255,0.55)'
  ctx.beginPath()
  ctx.ellipse(px + 22, py + 17, 3, 4.5, -0.3, 0, Math.PI * 2)
  ctx.fill()

  // Engine thruster glow (radial gradient below ship)
  const eG = ctx.createRadialGradient(px + 22, py + PLAYER_H + 4, 1, px + 22, py + PLAYER_H + 4, 14)
  eG.addColorStop(0,   'rgba(255, 130, 0, 0.95)')
  eG.addColorStop(0.45,'rgba(255,  50, 200, 0.5)')
  eG.addColorStop(1,   'transparent')
  ctx.fillStyle = eG
  ctx.beginPath()
  ctx.ellipse(px + 22, py + PLAYER_H + 2, 7, 11, 0, 0, Math.PI * 2)
  ctx.fill()

  ctx.restore()
}

// ── Utility: rounded rectangle path ───────────────────────
function rrect(ctx, x, y, w, h, r) {
  ctx.beginPath()
  ctx.moveTo(x + r, y)
  ctx.lineTo(x + w - r, y)
  ctx.quadraticCurveTo(x + w, y, x + w, y + r)
  ctx.lineTo(x + w, y + h - r)
  ctx.quadraticCurveTo(x + w, y + h, x + w - r, y + h)
  ctx.lineTo(x + r, y + h)
  ctx.quadraticCurveTo(x, y + h, x, y + h - r)
  ctx.lineTo(x, y + r)
  ctx.quadraticCurveTo(x, y, x + r, y)
  ctx.closePath()
}

// Clear canvas when game is not active
watch(() => props.isPlaying, (playing) => {
  if (!playing) {
    const canvas = canvasEl.value
    if (canvas) canvas.getContext('2d').clearRect(0, 0, CANVAS_W, CANVAS_H)
  }
})

onMounted(() => {
  window.addEventListener('keydown', onKeyDown, { passive: false })
  window.addEventListener('keyup',   onKeyUp)
  rafId = requestAnimationFrame(loop)
})

onUnmounted(() => {
  window.removeEventListener('keydown', onKeyDown)
  window.removeEventListener('keyup',   onKeyUp)
  if (rafId) cancelAnimationFrame(rafId)
})
</script>

<style lang="scss">
@use '../styles/global' as *;

.board-wrap {
  position: relative;
  line-height: 0;
  transition: filter 0.12s ease;

  // Damage flash — CSS filter, no JS DOM manipulation
  &.flash {
    filter: brightness(2.4) saturate(0.2) sepia(1) hue-rotate(-15deg);
  }
}

.canvas {
  display: block;
  border: 2px solid $color-border;
  border-top: none;
  border-radius: 0 0 6px 6px;
  background: #06061a;
  cursor: none;
  @include glow($color-primary, 4px);
}
</style>
