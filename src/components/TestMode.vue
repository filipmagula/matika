<script setup>
import { ref, computed } from 'vue'
import SubtractionGame from './games/SubtractionGame.vue'
import ThreeNumbersGame from './games/ThreeNumbersGame.vue'
import PyramidGame from './games/PyramidGame.vue'

const emit = defineEmits(['finish'])

// 10x subtraction, 5x threeNumbers, 1x pyramid
const plan = [
  ...Array(10).fill('subtraction'),
  ...Array(5).fill('threeNumbers'),
  'pyramid'
]

const currentIndex = ref(0)
const isFinished = ref(false)

const currentComponent = computed(() => {
  const name = plan[currentIndex.value]
  if (name === 'subtraction') return SubtractionGame
  if (name === 'threeNumbers') return ThreeNumbersGame
  if (name === 'pyramid') return PyramidGame
  return null
})

const gameKey = ref(0) // Used to force re-render/re-generate of the same game component type

const nextQuestion = () => {
  if (currentIndex.value < plan.length - 1) {
    currentIndex.value++
    gameKey.value++ // Force new game instance
  } else {
    isFinished.value = true
  }
}
</script>

<template>
  <div class="test-container">
    <div v-if="!isFinished" class="progress-bar-container">
      <div class="progress-info">
        Otázka {{ currentIndex + 1 }} / {{ plan.length }}
      </div>
      <div class="progress-track">
        <div class="progress-fill" :style="{ width: `${((currentIndex) / plan.length) * 100}%` }"></div>
      </div>
    </div>

    <transition name="fade" mode="out-in">
      <div v-if="!isFinished" :key="'game-' + currentIndex">
        <!-- Render the active game, pass a unique key so it completely re-mounts on nextQuestion if it's the exact same type -->
        <component 
          :is="currentComponent" 
          :isTestMode="true"
          :key="gameKey"
          @test-success="nextQuestion" 
        />
      </div>

      <div v-else class="finish-screen card">
        <h1 class="title-bounce">🎉 G R A T U L U J I ! 🎉</h1>
        <div class="medal">🥇</div>
        <h2>Zvládl jsi celý test!</h2>
        <p>Jsi opravdový matematik!</p>
        <button class="success finish-btn" @click="$emit('finish')">Zpět do menu</button>
      </div>
    </transition>
  </div>
</template>

<style scoped>
.test-container {
  max-width: 600px;
  margin: 0 auto;
}

.progress-bar-container {
  margin-bottom: 2rem;
  background: var(--card-bg);
  padding: 1rem 1.5rem;
  border-radius: var(--border-radius);
  box-shadow: var(--shadow-sm);
}

.progress-info {
  font-weight: 800;
  color: var(--text-muted);
  margin-bottom: 0.5rem;
  text-align: right;
  font-size: 0.9rem;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.progress-track {
  height: 12px;
  background: #e2e8f0;
  border-radius: 6px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(to right, var(--success), var(--success-dark));
  transition: width 0.4s ease-out;
}

.finish-screen {
  text-align: center;
  padding: 4rem 2rem;
}

.finish-screen h1 {
  color: var(--warning-dark);
  font-size: 2.5rem;
  margin-bottom: 1rem;
}

.medal {
  font-size: 6rem;
  margin: 1rem 0 2rem 0;
  animation: float 3s ease-in-out infinite;
}

.finish-btn {
  margin-top: 2rem;
  font-size: 1.2rem;
  padding: 1rem 2rem;
}

@keyframes float {
  0%, 100% { transform: translateY(0) rotate(0deg); }
  50% { transform: translateY(-15px) rotate(5deg); }
}
</style>
