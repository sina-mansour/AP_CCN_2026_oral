<script setup lang="ts">
import { computed, useAttrs } from 'vue'
import { useNav } from '@slidev/client'

// A glowing frame that glides between positions to highlight parts of a figure.
//
// Syntax mirrors Slidev's own: `v-click` controls when the frame is on screen,
// and each position is a `:click-N` variant that takes effect once $clicks >= N,
// exactly like v-motion's click-bound variants. Coordinates are fractions of
// the slide (0 = left/top edge, 1 = right or bottom edge), NOT of the figure.
//
//   <SlideHighlight v-click="[6, 9]"
//     :click-6="{ x0: 0.21, y0: 0.37, x1: 0.34, y1: 0.54 }"
//     :click-7="{ left: 0.59, top: 0.37, right: 0.80, bottom: 0.54 }" />
//
// `x0/y0/x1/y1` and `left/top/right/bottom` are interchangeable; a bare
// [x0, y0, x1, y1] array also still works.
//
// Unlike a bare v-motion, this animates left/top/width/height rather than
// transforms, so resizing between differently shaped regions never stretches
// the hairline or the glow.
//
// Glass is done the box-shadow way (dev.to/rolandixor "Creating Glass with CSS",
// method 1): an inset shadow for internal depth and an outset shadow for
// external depth, both tinted so the frame reads as an attention glow. No
// backdrop-filter and no masks, so it survives PDF export.
type Rect = [number, number, number, number]

type RectInput = Rect | {
  x0?: number; y0?: number; x1?: number; y1?: number
  left?: number; top?: number; right?: number; bottom?: number
}

// Named corners are the readable form; the positional array is still accepted.
function toRect(v: RectInput): Rect {
  if (Array.isArray(v)) return v
  return [
    v.x0 ?? v.left ?? 0,
    v.y0 ?? v.top ?? 0,
    v.x1 ?? v.right ?? 0,
    v.y1 ?? v.bottom ?? 0,
  ]
}

const props = withDefaults(defineProps<{
  border?: string         // hairline around the frame
  glow?: string           // tight outer glow
  halo?: string           // wider, softer outer glow
  inner?: string          // inset glow, bleeding inwards from the edge
  fill?: string           // panel tint; transparent by default
  thickness?: number      // hairline width, px
  glowBlur?: number       // tight glow blur radius, px
  haloBlur?: number       // soft halo blur radius, px
  radius?: number         // corner radius, px
  duration?: number       // glide duration between positions, ms
  fade?: number           // fade in/out duration, ms
  settle?: number         // how much it eases down as it fades in (1 = no settle)
}>(), {
  // Orange-500, the deck's punchline colour. Complementary to the teals and
  // pinks in the SNM figure, so it separates rather than blending in.
  border: 'rgba(249, 115, 22, 0.95)',
  glow: 'rgba(249, 115, 22, 0.70)',
  halo: 'rgba(249, 115, 22, 0.34)',
  inner: 'rgba(249, 115, 22, 0.28)',
  fill: 'transparent',
  thickness: 1,
  glowBlur: 30,
  haloBlur: 80,
  radius: 12,
  duration: 500,
  fade: 700,
  settle: 1.06,
})

const { clicks } = useNav()
const attrs = useAttrs()

const GLIDE = 'cubic-bezier(0.4, 0, 0.2, 1)'
const SOFT = 'cubic-bezier(0.22, 1, 0.36, 1)'

// Collect the `:click-N` variants, ascending. They arrive as plain attrs since
// their names are not known ahead of time.
const variants = computed<[number, Rect][]>(() => {
  const found: [number, Rect][] = []
  for (const key in attrs) {
    const m = /^click-?(\d+)$/.exec(key)
    if (m) found.push([Number(m[1]), toRect(attrs[key] as RectInput)])
  }
  return found.sort((a, b) => a[0] - b[0])
})

// Last variant whose click number has been reached wins, matching Slidev's
// ":click-x takes effect when $clicks >= x". Before the first, park on it.
const active = computed<Rect>(() => {
  const list = variants.value
  if (!list.length) return [0, 0, 0, 0]
  let rect = list[0][1]
  for (const [n, r] of list) if (clicks.value >= n) rect = r
  return rect
})

// Slidev fades v-click targets over 100ms, which reads as a pop for something
// this large. Override the duration on our own root only.
const rootStyle = computed(() => ({
  transition: `opacity ${props.fade}ms ${SOFT}`,
}))

const boxStyle = computed(() => {
  const [x0, y0, x1, y1] = active.value
  return {
    left:         `${Math.min(x0, x1) * 100}%`,
    top:          `${Math.min(y0, y1) * 100}%`,
    width:        `${Math.abs(x1 - x0) * 100}%`,
    height:       `${Math.abs(y1 - y0) * 100}%`,
    borderRadius: `${props.radius}px`,
    border:       `${props.thickness}px solid ${props.border}`,
    background:   props.fill,
    boxShadow: [
      `inset 0 0 15px ${props.inner}`,                                  // internal depth
      `0 0 ${props.glowBlur}px ${props.glowBlur / 5}px ${props.glow}`,  // external depth
      `0 0 ${props.haloBlur}px ${props.haloBlur / 4}px ${props.halo}`,  // soft halo
    ].join(', '),
    // Position changes glide; the settle scale rides the fade instead.
    transition: [
      `left ${props.duration}ms ${GLIDE}`,
      `top ${props.duration}ms ${GLIDE}`,
      `width ${props.duration}ms ${GLIDE}`,
      `height ${props.duration}ms ${GLIDE}`,
      `transform ${props.fade}ms ${SOFT}`,
    ].join(', '),
    '--hl-settle': String(props.settle),
  }
})
</script>

<template>
  <div class="hl-root absolute inset-0 pointer-events-none" :style="rootStyle">
    <div class="hl-glass" :style="boxStyle" />
  </div>
</template>

<style scoped>
.hl-glass {
  position: absolute;
  box-sizing: border-box;
  transform: scale(1);
}

/* Slidev toggles this class on the v-click root. Starting a touch oversized and
   easing down makes the frame arrive rather than blink into place. */
.hl-root.slidev-vclick-hidden .hl-glass {
  transform: scale(var(--hl-settle, 1.06));
}
</style>
