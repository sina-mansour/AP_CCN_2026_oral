<script setup lang="ts">
import { ref, computed, watch, onMounted, onUnmounted } from 'vue'
import { useNav } from '@slidev/client'
import { useMotion } from '@vueuse/motion'

type MotionState = Record<string, any>
type CropDef = { x0?: number; x1?: number; y0?: number; y1?: number }

const props = defineProps<{
  src: string
  cx?: number    // center-x % of slide (default 50)
  cy?: number    // center-y % of slide (default 50)
  w?: number     // width % of slide    (default 30)
  h?: number     // height % of slide   (default 25)
  x0?: number    // left crop fraction  (default 0)
  x1?: number    // right crop fraction (default 1)
  y0?: number    // top crop fraction   (default 0)
  y1?: number    // bottom crop fraction(default 1)
  initial?: MotionState
  enter?: MotionState
  leave?: MotionState
  // NOTE: clickStates drives v-motion (transforms), which writes to the same
  // element that containerStates styles via Vue. Do not use both on one image —
  // the two fight and the container stops moving. Put opacity in
  // containerStates instead; it is applied as plain CSS on the <img>.
  clickStates?: Record<number, MotionState>
  cropStates?: Record<number, CropDef>
  containerStates?: Record<number, { cx?: number; cy?: number; w?: number; h?: number; opacity?: number }>
  duration?: number   // container move/resize/fade duration, ms
}>()

// Gentle ease-in-out: mostly linear through the middle, softened at both ends.
const EASE = 'cubic-bezier(0.4, 0, 0.2, 1)'
const dur = computed(() => props.duration ?? 500)

const { clicks } = useNav()

// Resolve `./assets/foo.webp` to a bundled, hashed, base-correct URL.
// Vite does NOT transform dynamic `:src` bindings, so the raw relative path
// 404s on a deployed sub-path (only `pnpm dev` happens to serve it from root).
// Eager-glob every asset and look it up by file name.
const assetUrls = import.meta.glob('../assets/*', { eager: true, import: 'default', query: '?url' })
const assetByName: Record<string, string> = {}
for (const k in assetUrls) assetByName[k.split('/').pop()!] = assetUrls[k] as string
const resolvedSrc = computed(() => assetByName[props.src.split('/').pop()!] ?? props.src)

const rootRef = ref<HTMLElement | null>(null)
const containerRef = ref<HTMLElement | null>(null)
const imgRef = ref<HTMLImageElement | null>(null)
const isVisible = ref(false)

// ── Sharpness: drop the transform once the element settles ────────────────────
// Slidev lays slides out on a fixed 980x552 canvas and scales the whole thing to
// the screen. An element carrying a transform is promoted to its own compositing
// layer, which Chromium rasterises at the *canvas* scale and only then scales up,
// so a detailed figure arrives soft. v-motion leaves a transform behind after
// every animation, and since all our enter states resolve to identity it is doing
// nothing at rest. Clearing it lets the layer collapse back into the slide, where
// rasterisation happens at device scale.
const atRest = ref(false)
let restTimer: ReturnType<typeof setTimeout> | null = null
function settle(afterMs: number) {
  atRest.value = false
  if (restTimer) clearTimeout(restTimer)
  restTimer = setTimeout(() => { atRest.value = true }, afterMs)
}

// ── Natural image dimensions (set on load) ────────────────────────────────────
const naturalW = ref(0)
const naturalH = ref(0)

function onImgLoad() {
  if (!imgRef.value) return
  naturalW.value = imgRef.value.naturalWidth
  naturalH.value = imgRef.value.naturalHeight
}

// ── Container pixel dimensions (set by ResizeObserver) ───────────────────────
const containerW = ref(0)
const containerH = ref(0)

let resizeObs: ResizeObserver | null = null

// ── First-paint guard ─────────────────────────────────────────────────────────
// The <img> starts at 0×0 because neither the natural size nor the container
// size is known until the image has loaded and the ResizeObserver has reported.
// If the width/height CSS transition below is already live when that first real
// size lands, the browser animates 0 → full and the figure inflates out of
// nothing. Stepping forward this is invisible (the element is still hidden
// behind its v-click), but navigating *back* into a slide whose clicks are
// already spent shows the container immediately and the inflation is obvious.
// So keep transitions off until the first real size has been painted.
const sized = ref(false)
watch([naturalW, naturalH, containerW, containerH], ([nw, nh, cw, ch]) => {
  if (sized.value || !nw || !nh || !cw || !ch) return
  requestAnimationFrame(() => requestAnimationFrame(() => { sized.value = true }))
})

// ── Default motion states ─────────────────────────────────────────────────────
// Only `initial` normally needs stating. `enter` is derived from it by returning
// every property it animates to rest, and `leave` mirrors it, so a custom
// `:initial="{ scaleX: 0 }"` grows in and collapses back out on its own.
// Pass `enter`/`leave` explicitly only for a genuinely asymmetric effect
// (e.g. a spring on the way in, or an exit that continues rather than rewinds).
const REST: MotionState = {
  x: 0, y: 0, z: 0,
  scale: 1, scaleX: 1, scaleY: 1,
  opacity: 1,
  rotate: 0, rotateX: 0, rotateY: 0, rotateZ: 0,
}

const DEFAULT_INITIAL: MotionState = { x: -50, opacity: 0 }
const effectiveInitial = computed<MotionState>(() => props.initial ?? DEFAULT_INITIAL)

const effectiveEnter = computed<MotionState>(() => {
  if (props.enter) return props.enter
  // Baseline covers the historical default; anything else `initial` touches is
  // added on top so custom initial states resolve without spelling `enter` out.
  const rest: MotionState = { x: 0, y: 0, scale: 1, opacity: 1 }
  for (const k in effectiveInitial.value)
    if (k in REST) rest[k] = REST[k]
  return { ...rest, transition: { type: 'tween', duration: 500 } }
})

const effectiveLeave = computed<MotionState>(() => {
  if (props.leave) return props.leave
  // A custom `initial` is that element's hidden state, so exit by rewinding to
  // it. Without one, keep the historical exit (enters left, leaves right).
  const target = props.initial ?? { x: 50, opacity: 0 }
  return { ...target, transition: { type: 'tween', duration: 400 } }
})

// ── Container motion ──────────────────────────────────────────────────────────
const { apply: containerApply } = useMotion(containerRef, { initial: effectiveInitial.value })

// ── Container visibility (v-click via MutationObserver) ───────────────────────
let observer: MutationObserver | null = null
onMounted(() => {
  if (!rootRef.value) return
  isVisible.value = !rootRef.value.classList.contains('slidev-vclick-hidden')
  observer = new MutationObserver(() => {
    isVisible.value = !rootRef.value!.classList.contains('slidev-vclick-hidden')
  })
  observer.observe(rootRef.value, { attributes: true, attributeFilter: ['class'] })
  if (isVisible.value) {
    containerApply({ ...effectiveEnter.value, transition: { duration: 0 } })
    atRest.value = true            // no animation ran, so it is already settled
  } else {
    containerApply({ ...effectiveInitial.value, transition: { duration: 0 } })
  }

  resizeObs = new ResizeObserver(([e]) => {
    containerW.value = e.contentRect.width
    containerH.value = e.contentRect.height
  })
  if (containerRef.value) resizeObs.observe(containerRef.value)
})
onUnmounted(() => {
  observer?.disconnect()
  resizeObs?.disconnect()
  if (restTimer) clearTimeout(restTimer)
})

watch(isVisible, (v) => {
  if (v) {
    containerApply(effectiveEnter.value)
    settle((effectiveEnter.value.transition?.duration ?? 500) + 50)
  } else {
    atRest.value = false           // let the transform take effect again to exit
    containerApply(effectiveLeave.value)
    setTimeout(() => {
      if (!isVisible.value) containerApply({ ...effectiveInitial.value, transition: { duration: 0 } })
    }, (effectiveLeave.value.transition?.duration ?? 400) + 50)
  }
})

// ── clickStates (container position/scale overrides) ─────────────────────────
watch(clicks, (n) => {
  if (!isVisible.value) return
  if (props.clickStates) {
    const sorted = Object.entries(props.clickStates)
      .map(([k, v]) => [Number(k), v] as [number, MotionState])
      .sort((a, b) => a[0] - b[0])
    let state: MotionState | null = null
    for (const [threshold, s] of sorted)
      if (n >= threshold) state = s
    const next = state ?? effectiveEnter.value
    containerApply(next)
    settle((next.transition?.duration ?? 500) + 50)
  }
})

// ── Active crop helper ────────────────────────────────────────────────────────
function activeCrop(): Required<CropDef> {
  const crop: Required<CropDef> = {
    x0: props.x0 ?? 0,
    x1: props.x1 ?? 1,
    y0: props.y0 ?? 0,
    y1: props.y1 ?? 1,
  }
  if (props.cropStates) {
    const n = clicks.value
    const sorted = Object.entries(props.cropStates)
      .map(([k, v]) => [Number(k), v] as [number, CropDef])
      .sort((a, b) => a[0] - b[0])
    for (const [t, s] of sorted) if (n >= t) Object.assign(crop, s)
  }
  return crop
}

// ── Container positioning ─────────────────────────────────────────────────────
const containerDims = computed(() => {
  const base = { cx: props.cx ?? 50, cy: props.cy ?? 50, w: props.w ?? 30, h: props.h ?? 25, opacity: 1 }
  if (!props.containerStates) return base
  const n = clicks.value
  const sorted = Object.entries(props.containerStates)
    .map(([k, v]) => [Number(k), v] as [number, typeof base])
    .sort((a, b) => a[0] - b[0])
  const result = { ...base }
  for (const [t, s] of sorted)
    if (n >= t) Object.assign(result, s)
  return result
})

const containerStyle = computed(() => {
  const { cx, cy, w, h } = containerDims.value
  return {
    position: 'absolute' as const,
    left:   `${cx - w / 2}%`,
    top:    `${cy - h / 2}%`,
    width:  `${w}%`,
    height: `${h}%`,
    // All four interpolate on one timing function, so the centre travels in a
    // straight line while the box resizes.
    transition: (['left', 'top', 'width', 'height'])
      .map(p => `${p} ${dur.value}ms ${EASE}`).join(', '),
  }
})

// ── Image crop via object-fit/object-position inside overflow:hidden container ─
const imgStyle = computed(() => {
  // Hide until all dimensions are loaded — avoids % → px transition bug
  if (!naturalW.value || !naturalH.value || !containerW.value || !containerH.value) {
    return {
      position: 'absolute' as const,
      left: '0px', top: '0px',
      width: '0px', height: '0px',
      opacity: '0',
      transition: 'none',
      display: 'block',
    }
  }

  const { x0, x1, y0, y1 } = activeCrop()
  const fw = x1 - x0   // fraction of natural width to show
  const fh = y1 - y0   // fraction of natural height to show

  // Size the img so the crop region exactly fills the container
  // (same as cover semantics applied to the crop window)
  const imgW = containerW.value / fw
  const imgH = containerH.value / fh
  const scale = Math.max(imgW / naturalW.value, imgH / naturalH.value)

  // Pixel object-position: shift the scaled natural image so that
  // the crop origin (x0, y0) aligns with the img element's top-left.
  // The container then clips the img to containerW × containerH,
  // revealing exactly the crop region.
  const ox = -(x0 * naturalW.value * scale)
  const oy = -(y0 * naturalH.value * scale)

  return {
    position: 'absolute' as const,
    left: '0px',
    top: '0px',
    width: `${Math.round(imgW)}px`,
    height: `${Math.round(imgH)}px`,
    objectFit: 'cover' as const,
    objectPosition: `${ox.toFixed(1)}px ${oy.toFixed(1)}px`,
    // width/height are driven frame-by-frame by the ResizeObserver as the
    // container transitions. Transitioning them too made the image chase its
    // own container with a half-second lag, which read as sloshing. Let them
    // track instantly; the container's transition carries the motion.
    transition: sized.value
      ? `object-position ${dur.value}ms ${EASE}, opacity ${dur.value}ms ${EASE}`
      : 'none',
    display: 'block',
    opacity: String(containerDims.value.opacity ?? 1),
  }
})
</script>

<template>
  <div ref="rootRef" class="absolute inset-0 pointer-events-none">
    <div ref="containerRef" class="overflow-hidden relative" :class="{ 'at-rest': atRest }" :style="containerStyle">
      <img ref="imgRef" :src="resolvedSrc" :style="imgStyle" @load="onImgLoad" />
    </div>
  </div>
</template>

<style scoped>
/* Collapse the compositing layer once settled, so the figure rasterises at
   device scale rather than at the 980px canvas scale. See note above. */
.at-rest {
  transform: none !important;
}
</style>
