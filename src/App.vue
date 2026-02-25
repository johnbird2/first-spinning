<template>
  <div class="app">
    <div class="bg-effects">
      <div class="grid-bg" />
      <div class="glow-orb glow-orb-1" />
      <div class="glow-orb glow-orb-2" />
      <div class="particles">
        <span v-for="i in 30" :key="i" class="particle" :style="particleStyle(i)" />
      </div>
    </div>

    <header class="header">
      <h1 class="title">
        <span class="title-icon">🎰</span>
        幸运抽奖
      </h1>
      <p class="subtitle">转动转盘 · 好运连连</p>
    </header>

    <main class="main">
      <LotteryWheel
        ref="wheelRef"
        :prizes="prizes"
        :rotation="currentRotation"
      />
      <button
        class="btn-spin"
        :class="{ spinning: isSpinning }"
        :disabled="isSpinning"
        @click="spin"
      >
        <span class="btn-text">{{ isSpinning ? '抽奖中...' : '立即抽奖' }}</span>
        <span class="btn-glow" />
      </button>
    </main>

    <Teleport to="body">
      <Transition name="confetti">
        <div v-if="showConfetti" class="confetti-layer">
          <div
            v-for="(c, i) in confettiList"
            :key="i"
            class="confetti"
            :style="c.style"
          />
        </div>
      </Transition>
    </Teleport>

    <Transition name="modal">
      <div v-if="showResult" class="modal-overlay" @click.self="showResult = false">
        <div class="modal">
          <div class="modal-glow" />
          <h2 class="modal-title">恭喜中奖</h2>
          <p class="modal-prize">{{ resultPrize?.label }}</p>
          <button class="btn-close" @click="showResult = false">再抽一次</button>
        </div>
      </div>
    </Transition>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import LotteryWheel from './components/LotteryWheel.vue'

const prizes = [
  { label: '谢谢参与', color: '#4a5568' },
  { label: '红包 8.8 元', color: '#e53e3e' },
  { label: '再来一次', color: '#38a169' },
  { label: '奶茶一杯', color: '#d69e2e' },
  { label: '谢谢参与', color: '#4a5568' },
  { label: '现金 66 元', color: '#dd6b20' },
  { label: '盲盒一个', color: '#805ad5' },
  { label: '谢谢参与', color: '#4a5568' }
]

const wheelRef = ref(null)
const currentRotation = ref(0)
const isSpinning = ref(false)
const showResult = ref(false)
const resultPrize = ref(null)
const showConfetti = ref(false)
const confettiList = ref([])

const n = prizes.length
const segmentAngle = 360 / n

function spin() {
  if (isSpinning.value) return
  isSpinning.value = true
  const winnerIndex = Math.floor(Math.random() * n)
  const fullSpins = 5 + Math.floor(Math.random() * 2)
  let base = (90 - winnerIndex * segmentAngle) - (currentRotation.value % 360)
  if (base < 0) base += 360
  const finalAngle = 360 * fullSpins + base
  currentRotation.value = currentRotation.value + finalAngle

  setTimeout(() => {
    isSpinning.value = false
    currentRotation.value = currentRotation.value % 360
    resultPrize.value = prizes[winnerIndex]
    burstConfetti()
    showResult.value = true
  }, 8000)
}

function burstConfetti() {
  const colors = ['#00f5ff', '#ff00aa', '#ffeb3b', '#39ff14', '#ff6b6b', '#a855f7']
  confettiList.value = Array.from({ length: 80 }, (_, i) => ({
    style: {
      '--x': `${Math.random() * 100 - 50}vw`,
      '--y': `${Math.random() * 100 + 50}vh`,
      '--r': `${Math.random() * 360}deg`,
      '--d': `${0.8 + Math.random() * 1.2}s`,
      '--delay': `${Math.random() * 0.3}s`,
      left: `${Math.random() * 100}%`,
      top: `${Math.random() * 100}%`,
      width: `${8 + Math.random() * 12}px`,
      height: `${8 + Math.random() * 12}px`,
      background: colors[Math.floor(Math.random() * colors.length)]
    }
  }))
  showConfetti.value = true
  setTimeout(() => {
    showConfetti.value = false
  }, 2500)
}

function particleStyle(i) {
  return {
    left: `${(i * 7) % 100}%`,
    top: `${(i * 13) % 100}%`,
    '--animation-delay': `${(i * 0.2) % 3}s`
  }
}
</script>

<style scoped>
.app {
  min-height: 100vh;
  position: relative;
  padding: 2rem 1rem 4rem;
}

.bg-effects {
  position: fixed;
  inset: 0;
  pointer-events: none;
  overflow: hidden;
}

.grid-bg {
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(rgba(0, 245, 255, 0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(0, 245, 255, 0.03) 1px, transparent 1px);
  background-size: 40px 40px;
}

.glow-orb {
  position: absolute;
  width: 400px;
  height: 400px;
  border-radius: 50%;
  filter: blur(100px);
  opacity: 0.25;
}

.glow-orb-1 {
  background: var(--neon-cyan);
  top: -100px;
  left: -100px;
  animation: orb-float 15s ease-in-out infinite;
}

.glow-orb-2 {
  background: var(--neon-magenta);
  bottom: -100px;
  right: -100px;
  animation: orb-float 18s ease-in-out infinite reverse;
}

@keyframes orb-float {
  0%, 100% { transform: translate(0, 0); }
  50% { transform: translate(30px, -30px); }
}

.particles .particle {
  position: absolute;
  width: 4px;
  height: 4px;
  background: var(--neon-cyan);
  border-radius: 50%;
  opacity: 0.6;
  animation: particle-float 4s ease-in-out infinite;
  animation-delay: var(--animation-delay, 0s);
}

@keyframes particle-float {
  0%, 100% { transform: translateY(0) scale(1); opacity: 0.6; }
  50% { transform: translateY(-20px) scale(1.2); opacity: 0.3; }
}

.header {
  text-align: center;
  margin-bottom: 2rem;
  position: relative;
  z-index: 1;
}

.title {
  font-family: 'Orbitron', 'Noto Sans SC', sans-serif;
  font-weight: 900;
  font-size: clamp(2rem, 6vw, 3rem);
  letter-spacing: 0.2em;
  background: linear-gradient(135deg, var(--neon-cyan), var(--neon-magenta));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  text-shadow: 0 0 40px rgba(0, 245, 255, 0.5);
}

.title-icon {
  -webkit-text-fill-color: initial;
  display: inline-block;
  margin-right: 0.25em;
}

.subtitle {
  margin-top: 0.5rem;
  color: rgba(255, 255, 255, 0.6);
  font-size: 0.95rem;
}

.main {
  position: relative;
  z-index: 1;
}

.btn-spin {
  display: block;
  margin: 2rem auto 0;
  padding: 1rem 3rem;
  font-size: 1.25rem;
  font-weight: 700;
  font-family: inherit;
  color: #0a0a0f;
  background: linear-gradient(135deg, var(--neon-cyan), #00c8ff);
  border: none;
  border-radius: 50px;
  cursor: pointer;
  position: relative;
  overflow: hidden;
  box-shadow: 0 0 30px rgba(0, 245, 255, 0.5);
  transition: transform 0.2s, box-shadow 0.2s;
}

.btn-spin:hover:not(:disabled) {
  transform: scale(1.05);
  box-shadow: 0 0 50px rgba(0, 245, 255, 0.7);
}

.btn-spin:disabled {
  cursor: not-allowed;
  opacity: 0.8;
}

.btn-spin .btn-glow {
  position: absolute;
  inset: -2px;
  background: linear-gradient(135deg, var(--neon-cyan), var(--neon-magenta));
  border-radius: 50px;
  opacity: 0;
  filter: blur(15px);
  transition: opacity 0.3s;
}

.btn-spin:hover:not(:disabled) .btn-glow {
  opacity: 0.5;
}

.confetti-layer {
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 9999;
}

.confetti {
  position: absolute;
  border-radius: 2px;
  animation: confetti-fly 1.5s ease-out forwards;
  animation-duration: var(--d);
  animation-delay: var(--delay);
  opacity: 0;
  transform: translate(0, 0) rotate(0deg);
}

@keyframes confetti-fly {
  0% {
    opacity: 1;
    transform: translate(0, 0) rotate(0deg);
  }
  100% {
    opacity: 0;
    transform: translate(var(--x), var(--y)) rotate(var(--r));
  }
}

.confetti-enter-active,
.confetti-leave-active {
  transition: opacity 0.3s;
}

.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.75);
  backdrop-filter: blur(8px);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  padding: 1rem;
}

.modal {
  position: relative;
  background: linear-gradient(145deg, #1a1a2e 0%, #0f0f1a 100%);
  border: 2px solid rgba(0, 245, 255, 0.4);
  border-radius: 24px;
  padding: 2.5rem;
  max-width: 380px;
  width: 100%;
  box-shadow: 0 0 60px rgba(0, 245, 255, 0.2);
}

.modal-glow {
  position: absolute;
  inset: -20px;
  background: radial-gradient(circle, rgba(0, 245, 255, 0.15) 0%, transparent 70%);
  border-radius: 50%;
  pointer-events: none;
}

.modal-title {
  font-size: 1.5rem;
  color: var(--neon-cyan);
  text-align: center;
  margin-bottom: 0.5rem;
}

.modal-prize {
  font-size: 1.75rem;
  font-weight: 900;
  text-align: center;
  background: linear-gradient(135deg, #fff, var(--neon-yellow));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  margin-bottom: 1.5rem;
}

.btn-close {
  display: block;
  width: 100%;
  padding: 0.9rem;
  font-size: 1rem;
  font-weight: 700;
  font-family: inherit;
  color: #0a0a0f;
  background: linear-gradient(135deg, var(--neon-cyan), #00c8ff);
  border: none;
  border-radius: 12px;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
}

.btn-close:hover {
  transform: scale(1.02);
  box-shadow: 0 0 30px rgba(0, 245, 255, 0.5);
}

.modal-enter-active,
.modal-leave-active {
  transition: opacity 0.3s ease;
}

.modal-enter-from,
.modal-leave-to {
  opacity: 0;
}

.modal-enter-active .modal,
.modal-leave-active .modal {
  transition: transform 0.3s ease;
}

.modal-enter-from .modal,
.modal-leave-to .modal {
  transform: scale(0.9);
}
</style>
