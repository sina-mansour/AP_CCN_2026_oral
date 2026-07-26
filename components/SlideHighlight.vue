<script setup lang="ts">
import { computed } from 'vue'
import { useNav } from '@slidev/client'

// A rounded rectangle that glides between positions, one per click, to point at
// parts of a figure. Coordinates are [x0, y0, x1, y1] as fractions of the slide
// (0 = left/top edge, 1 = right/bottom edge), NOT fractions of the figure.
type Rect = [number, number, number, number]

const props = withDefaults(defineProps<{
  rects: Rect[]           // one entry per click, walked in order from appearAt
  appearAt: number        // click number the box appears on, showing rects[0]
  disappearAt?: number    // click number it vanishes on (omit = stays to the end)
  color?: string          // outline colour
  thickness?: number      // outline width, px
  radius?: number         // corner radius, px
  duration?: number       // glide duration between positions, ms
}>(), {
  color: '#f97316',       // orange-500, reads over the deck's teals and pinks
  thickness: 3,
  radius: 8,
  duration: 500,
})

const { clicks } = useNav()

// Self-contained v-click binding, same convention as SlideText's appear/disappear.
const clickValue = computed(() =>
  props.disappearAt !== undefined ? [props.appearAt, props.disappearAt] : props.appearAt
)

// rects[0] on appearAt, rects[1] on appearAt + 1, and so on; clamped at both
// ends so a short rects array simply parks on its last entry.
const active = computed<Rect>(() => {
  const i = clicks.value - props.appearAt
  return props.rects[Math.min(Math.max(i, 0), props.rects.length - 1)] ?? [0, 0, 0, 0]
})

const boxStyle = computed(() => {
  const [x0, y0, x1, y1] = active.value
  return {
    left:         `${Math.min(x0, x1) * 100}%`,
    top:          `${Math.min(y0, y1) * 100}%`,
    width:        `${Math.abs(x1 - x0) * 100}%`,
    height:       `${Math.abs(y1 - y0) * 100}%`,
    border:       `${props.thickness}px solid ${props.color}`,
    borderRadius: `${props.radius}px`,
    // White halo keeps the outline legible over dark or busy figure regions.
    boxShadow:    '0 0 0 2px rgba(255, 255, 255, 0.55), 0 4px 14px rgba(0, 0, 0, 0.22)',
    transitionDuration: `${props.duration}ms`,
  }
})
</script>

<template>
  <div v-click="clickValue" class="absolute inset-0 pointer-events-none">
    <div class="absolute slide-highlight" :style="boxStyle" />
  </div>
</template>

<style scoped>
/* Slidev's v-click handles the fade in and out; this handles the glide. */
.slide-highlight {
  transition-property: left, top, width, height;
  transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
}
</style>
