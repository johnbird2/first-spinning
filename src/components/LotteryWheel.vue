<template>
  <div class="lottery-wheel-wrap">
    <div class="pointer" />
    <div
      class="wheel"
      :style="wheelTransform"
    >
      <div class="wheel-inner" :style="wheelBg" />
      <div class="wheel-labels">
        <div
          v-for="(prize, i) in prizes"
          :key="i"
          class="label"
          :style="getLabelStyle(i)"
        >
          {{ prize.label }}
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed, ref, watch, onUnmounted } from 'vue'

const props = defineProps({
  prizes: { type: Array, required: true },
  rotation: { type: Number, default: 0 }
})

const n = computed(() => props.prizes.length)
const step = computed(() => 360 / n.value)

const displayRotation = ref(0)
let rafId = null
let animStart = 0
let animFrom = 0
let animDelta = 0
const DURATION = 8000

function easeOutQuart(t) {
  return 1 - (1 - t) ** 4
}

function tick() {
  const elapsed = performance.now() - animStart
  const progress = Math.min(elapsed / DURATION, 1)
  const eased = easeOutQuart(progress)
  displayRotation.value = animFrom + animDelta * eased
  if (progress < 1) rafId = requestAnimationFrame(tick)
}

watch(
  () => props.rotation,
  (next) => {
    if (rafId) cancelAnimationFrame(rafId)
    animFrom = displayRotation.value
    animDelta = next - animFrom
    if (animFrom > 360 && next < animFrom - 180) {
      displayRotation.value = next
      return
    }
    animStart = performance.now()
    rafId = requestAnimationFrame(tick)
  },
  { immediate: true }
)

onUnmounted(() => {
  if (rafId) cancelAnimationFrame(rafId)
})

const wheelTransform = computed(() => {
  const deg = Math.round(displayRotation.value * 10) / 10
  return {
    transform: `translateZ(0) rotate(${deg}deg)`
  }
})

const wheelBg = computed(() => {
  const fromAngle = -90 - 180 / n.value
  const parts = props.prizes.map((p, i) => {
    const start = i * step.value
    const end = start + step.value
    return `${p.color || '#555'} ${start}deg ${end}deg`
  })
  return {
    background: `conic-gradient(from ${fromAngle}deg, ${parts.join(', ')})`
  }
})

/* 扇区弧长约 90px，竖排字数×字号×行高 不超过此高度 */
const LABEL_MAX_HEIGHT = 88
const LABEL_LINE_HEIGHT = 1.35
const LABEL_FONT_SIZE_MIN = 9
const LABEL_FONT_SIZE_MAX = 14

function getLabelStyle(index) {
  const fromAngle = -90 - 180 / n.value
  const centerAngle = (index + 0.5) * step.value + fromAngle
  const text = props.prizes[index]?.label ?? ''
  const len = text.length || 1
  const fitSize = LABEL_MAX_HEIGHT / (len * LABEL_LINE_HEIGHT)
  const fontSize = Math.round(
    Math.max(LABEL_FONT_SIZE_MIN, Math.min(LABEL_FONT_SIZE_MAX, fitSize))
  )
  return {
    transform: `translate(-50%, -50%) rotate(${centerAngle}deg) translateY(-115px)`,
    fontSize: `${fontSize}px`,
    maxHeight: `${LABEL_MAX_HEIGHT}px`
  }
}
</script>

<style scoped>
.lottery-wheel-wrap {
  position: relative;
  width: 340px;
  height: 340px;
  aspect-ratio: 1;
  margin: 0 auto;
  /* 不用 perspective，避免旋转时 3D 透视把圆压成椭圆 */
}

.pointer {
  position: absolute;
  top: -8px;
  left: 50%;
  transform: translateX(-50%);
  width: 0;
  height: 0;
  border-left: 24px solid transparent;
  border-right: 24px solid transparent;
  border-top: 36px solid var(--neon-cyan);
  filter: drop-shadow(0 0 12px var(--neon-cyan));
  z-index: 10;
  animation: pointer-pulse 1.5s ease-in-out infinite;
}

@keyframes pointer-pulse {
  0%, 100% { filter: drop-shadow(0 0 12px var(--neon-cyan)); }
  50% { filter: drop-shadow(0 0 24px var(--neon-cyan)); }
}

.wheel {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  border-radius: 50%;
  overflow: hidden;
  /* 由 JS requestAnimationFrame 驱动，不用 transition */
  box-shadow:
    0 0 0 6px rgba(0, 245, 255, 0.4),
    0 0 50px rgba(0, 245, 255, 0.15),
    inset 0 0 80px rgba(0, 0, 0, 0.4);
  /* GPU 加速，纯 2D 旋转，保持正圆 */
  will-change: transform;
  backface-visibility: hidden;
  transform-origin: 50% 50%;
  contain: layout style paint;
}

.wheel-inner {
  position: absolute;
  inset: 12px;
  border-radius: 50%;
  border: 3px solid rgba(255, 255, 255, 0.2);
  backface-visibility: hidden;
  transform: translateZ(0);
}

.wheel-labels {
  position: absolute;
  inset: 0;
  pointer-events: none;
}

.label {
  position: absolute;
  left: 50%;
  top: 50%;
  width: 1.2em;
  margin: 0;
  writing-mode: vertical-rl;
  text-orientation: upright;
  letter-spacing: 0.05em;
  line-height: 1.35;
  text-align: center;
  font-weight: 900;
  font-size: 14px; /* 由 getLabelStyle 按字数覆盖 */
  color: #fff;
  text-shadow: 0 0 10px rgba(0,0,0,0.9), 0 2px 4px #000;
  overflow: hidden;
}
</style>
