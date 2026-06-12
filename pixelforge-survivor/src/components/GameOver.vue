<!--
  GameOver.vue
  Displayed with v-if="isGameOver" from App.vue.
  Emits 'restart' or 'menu' — never mutates parent state directly.
-->
<template>
  <div class="go-overlay">
    <div class="go-card">

      <h1 class="go-title">GAME OVER</h1>

      <div v-if="isNewBest" class="new-best">✦ NEW BEST — {{ modeLabel }} ✦</div>

      <div class="stats">
        <div class="stat-row">
          <span class="stat-key">MODE</span>
          <span class="stat-val mode" :class="`mode-${modeKey}`">{{ modeLabel }}</span>
        </div>
        <div class="stat-row">
          <span class="stat-key">SURVIVED</span>
          <span class="stat-val time">{{ formatTime(survivalTime) }}</span>
        </div>
        <div class="stat-row">
          <span class="stat-key">FINAL SCORE</span>
          <span class="stat-val score">{{ score }}</span>
        </div>
        <div class="stat-row">
          <span class="stat-key">BEST ({{ modeLabel }})</span>
          <span class="stat-val best">{{ bestTime }}s</span>
        </div>
      </div>

      <!-- Restart resets ALL state in parent via emit -->
      <div class="actions">
        <button class="btn-restart" @click="$emit('restart')">▶ PLAY AGAIN</button>
        <button class="btn-menu"    @click="$emit('menu')">MENU</button>
      </div>

      <p class="hint">Arrow Keys / WASD to move in all directions</p>
    </div>
  </div>
</template>

<script setup>
defineProps({
  score:        { type: Number,  required: true },
  survivalTime: { type: Number,  required: true },
  isNewBest:    { type: Boolean, default: false  },
  bestTime:     { type: Number,  required: true  },
  modeLabel:    { type: String,  default: 'NORMAL' },
  modeKey:      { type: String,  default: 'normal' },
})

defineEmits(['restart', 'menu'])

function formatTime(s) {
  const m   = Math.floor(s / 60)
  const sec = s % 60
  return `${String(m).padStart(2, '0')}:${String(sec).padStart(2, '0')}`
}
</script>

<style lang="scss">
@use '../styles/global' as *;

// Full-screen semi-transparent overlay
.go-overlay {
  position: fixed;
  inset: 0;
  background: $color-bg-overlay;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 200;
  animation: fade-in 0.3s ease;
}

@keyframes fade-in {
  from { opacity: 0; transform: scale(0.94); }
  to   { opacity: 1; transform: scale(1);    }
}

.go-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: $sp-lg;
  padding: $sp-xl;
  min-width: 360px;
  @include panel;
  @include pixel-border($color-secondary);
  text-align: center;

  .go-title {
    font-family: $font-pixel;
    font-size: 1.75rem;
    color: $color-secondary;
    @include text-glow($color-secondary);
    animation: glitch 2.8s infinite;
  }

  .new-best {
    font-family: $font-pixel;
    font-size: 0.58rem;
    color: $color-accent;
    padding: $sp-xs $sp-md;
    background: rgba(249,199,79,0.1);
    border: 1px solid rgba(249,199,79,0.45);
    border-radius: 3px;
    @include text-glow($color-accent);
    animation: pulse-badge 0.9s ease-in-out infinite alternate;
  }

  // Stats table
  .stats {
    display: flex;
    flex-direction: column;
    gap: $sp-xs;
    width: 100%;

    .stat-row {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      padding: $sp-xs $sp-md;
      background: rgba(255,255,255,0.025);
      border-radius: 3px;

      .stat-key {
        font-family: $font-pixel;
        font-size: 0.46rem;
        color: $color-text-dim;
        letter-spacing: 0.1em;
      }

      .stat-val {
        font-family: $font-pixel;
        font-size: 1.0rem;

        &.time  { color: $color-primary;   @include text-glow($color-primary);   }
        &.score { color: $color-secondary; @include text-glow($color-secondary); }
        &.best  { color: $color-accent;    @include text-glow($color-accent); font-size: 0.82rem; }

        &.mode {
          font-size: 0.62rem;
          padding: 2px 8px;
          border-radius: 3px;

          &.mode-easy   { color: $color-health-hi;  background: rgba(57,255,20,0.1);  border: 1px solid rgba(57,255,20,0.35);  }
          &.mode-normal { color: $color-primary;    background: rgba(0,229,255,0.1);  border: 1px solid rgba(0,229,255,0.35);  }
          &.mode-hard   { color: $color-secondary;  background: rgba(255,60,172,0.1); border: 1px solid rgba(255,60,172,0.35); }
        }
      }
    }
  }

  // Action buttons
  .actions {
    display: flex;
    gap: $sp-sm;
    width: 100%;

    .btn-restart {
      @include neon-button(transparent, $color-primary);
      flex: 1;
      padding: $sp-md $sp-sm;
      font-size: 0.68rem;
      letter-spacing: 0.08em;
      border-radius: 4px;
    }

    .btn-menu {
      @include neon-button(transparent, $color-text-dim);
      padding: $sp-md $sp-md;
      font-size: 0.6rem;
      letter-spacing: 0.06em;
      border-radius: 4px;
      color: $color-text-dim;

      &:hover { color: $color-text; }
    }
  }

  .hint {
    font-size: 0.58rem;
    color: $color-text-dim;
    font-family: $font-ui;
    letter-spacing: 0.08em;
  }
}

@keyframes glitch {
  0%, 100% { text-shadow: 0 0 8px $color-secondary, 0 0 20px rgba($color-secondary, 0.45); }
  91%  { text-shadow: -2px 0 $color-primary,   2px 2px $color-secondary; }
  93%  { text-shadow:  2px -2px $color-accent, -2px 0  $color-secondary; }
  95%  { text-shadow: 0 0 8px $color-secondary, 0 0 20px rgba($color-secondary, 0.45); }
}

@keyframes pulse-badge {
  from { opacity: 0.72; }
  to   { opacity: 1;    }
}
</style>
