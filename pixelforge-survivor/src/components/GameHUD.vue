<!--
  GameHUD.vue
  Pure display component — receives all values as props.
  No direct DOM manipulation; Vue's reactivity system updates
  every element automatically when props change.
-->
<template>
  <div class="hud">

    <!-- Left block: Timer + Level -->
    <div class="block block-left">
      <span class="label">TIME</span>
      <span class="value time">{{ formatTime(survivalTime) }}</span>
      <span class="sub">LVL {{ level }}</span>
    </div>

    <!-- Centre block: Health bar -->
    <div class="block block-centre">
      <span class="label">HEALTH</span>
      <div class="bar-wrap">
        <div
          class="bar-fill"
          :class="barClass"
          :style="{ width: health + '%' }"
        />
        <!-- Segment dividers for visual flair -->
        <div class="segments">
          <span v-for="i in 5" :key="i" class="seg" />
        </div>
      </div>
      <span class="sub hp-num">{{ health }}%</span>
    </div>

    <!-- Right block: Score + Best + Mode badge -->
    <div class="block block-right">
      <span class="label">SCORE</span>
      <span class="value score">{{ score }}</span>
      <div class="right-meta">
        <span v-if="bestTime > 0" class="best">BEST {{ bestTime }}s</span>
        <span class="mode-badge" :class="`mode-${modeKey}`">{{ modeLabel }}</span>
      </div>
    </div>

  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  score:        { type: Number, required: true },
  health:       { type: Number, required: true },
  survivalTime: { type: Number, required: true },
  level:        { type: Number, required: true },
  bestTime:     { type: Number, default: 0     },
  modeLabel:    { type: String, default: 'NORMAL' },
  modeKey:      { type: String, default: 'normal' },
})

// computed() — derives bar colour class from health value
const barClass = computed(() => {
  if (props.health > 60) return 'hi'
  if (props.health > 30) return 'mid'
  return 'lo'
})

function formatTime(s) {
  const m   = Math.floor(s / 60)
  const sec = s % 60
  return `${String(m).padStart(2, '0')}:${String(sec).padStart(2, '0')}`
}
</script>

<style lang="scss">
@use '../styles/global' as *;

.hud {
  width: 720px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: $sp-sm $sp-md;
  background: $color-bg-panel;
  border: 2px solid $color-border;
  border-bottom: none;
  border-radius: 6px 6px 0 0;

  // Nested selectors demonstrate SASS nesting requirement
  .block {
    display: flex;
    flex-direction: column;
    gap: 2px;

    &.block-left   { align-items: flex-start;  min-width: 115px; }
    &.block-centre { align-items: center;       flex: 1;          }
    &.block-right  { align-items: flex-end;     min-width: 115px; }

    .label {
      font-family: $font-pixel;
      font-size: 0.42rem;
      color: $color-text-dim;
      letter-spacing: 0.16em;
    }

    .value {
      font-family: $font-pixel;
      font-size: 1rem;
      line-height: 1;

      &.time  { color: $color-primary;   @include text-glow($color-primary);   }
      &.score { color: $color-secondary; @include text-glow($color-secondary); }
    }

    .sub {
      font-family: $font-pixel;
      font-size: 0.42rem;
      color: $color-text-dim;
    }

    .hp-num { margin-top: 1px; }
  }

  // Health bar — uses glow mixin
  .bar-wrap {
    position: relative;
    width: 210px;
    height: 14px;
    background: rgba(255, 255, 255, 0.05);
    border: 1px solid rgba(255, 255, 255, 0.1);
    border-radius: 3px;
    overflow: hidden;

    .bar-fill {
      position: absolute;
      inset: 0 auto 0 0;
      border-radius: 2px;
      transition: width 0.22s ease, background-color 0.45s ease;

      &.hi  { background: $color-health-hi;  box-shadow: 0 0 8px $color-health-hi;  }
      &.mid { background: $color-health-mid; box-shadow: 0 0 8px $color-health-mid; }
      &.lo  {
        background: $color-health-lo;
        box-shadow: 0 0 8px $color-health-lo;
        animation: pulse-lo 0.55s ease-in-out infinite alternate;
      }
    }

    .segments {
      position: absolute;
      inset: 0;
      display: flex;

      .seg {
        flex: 1;
        border-right: 1px solid rgba(0, 0, 0, 0.38);
        &:last-child { border-right: none; }
      }
    }
  }

  // Right meta row
  .right-meta {
    display: flex;
    flex-direction: column;
    align-items: flex-end;
    gap: 2px;

    .best {
      font-family: $font-pixel;
      font-size: 0.42rem;
      color: $color-accent;
      @include text-glow($color-accent);
    }

    .mode-badge {
      font-family: $font-pixel;
      font-size: 0.4rem;
      padding: 2px 5px;
      border-radius: 2px;
      letter-spacing: 0.08em;

      &.mode-easy   { color: $color-health-hi;  background: rgba(57,255,20,0.1);  border: 1px solid rgba(57,255,20,0.3);  }
      &.mode-normal { color: $color-primary;    background: rgba(0,229,255,0.1);  border: 1px solid rgba(0,229,255,0.3);  }
      &.mode-hard   { color: $color-secondary;  background: rgba(255,60,172,0.1); border: 1px solid rgba(255,60,172,0.3); }
    }
  }
}

@keyframes pulse-lo {
  from { opacity: 0.75; }
  to   { opacity: 1;    }
}
</style>
