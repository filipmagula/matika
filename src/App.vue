<script setup>
import { ref } from 'vue'
import GameSelector from './components/GameSelector.vue'
import PyramidGame from './components/games/PyramidGame.vue'
import SubtractionGame from './components/games/SubtractionGame.vue'
import ThreeNumbersGame from './components/games/ThreeNumbersGame.vue'
import TestMode from './components/TestMode.vue'

const currentView = ref('selector') // 'selector', 'pyramid', 'subtraction', 'threeNumbers', 'test'

const navigateTo = (view) => {
  currentView.value = view
}
</script>

<template>
  <div class="app-container">
    <header v-if="currentView !== 'selector'" class="app-header">
      <button class="back-btn" @click="navigateTo('selector')">
        ← Zpět do menu
      </button>
      <h1 class="header-title">
        <span v-if="currentView === 'pyramid'">Pyramida</span>
        <span v-else-if="currentView === 'subtraction'">Přes desítku</span>
        <span v-else-if="currentView === 'threeNumbers'">Tři čísla</span>
        <span v-else-if="currentView === 'test'">Testík</span>
      </h1>
      <div style="width: 100px;"></div> <!-- Spacer for flexbox centering -->
    </header>

    <main>
      <transition name="fade" mode="out-in">
        <GameSelector v-if="currentView === 'selector'" @select="navigateTo" />
        <PyramidGame v-else-if="currentView === 'pyramid'" />
        <SubtractionGame v-else-if="currentView === 'subtraction'" />
        <ThreeNumbersGame v-else-if="currentView === 'threeNumbers'" />
        <TestMode v-else-if="currentView === 'test'" @finish="navigateTo('selector')" />
      </transition>
    </main>
  </div>
</template>

<style scoped>
.app-container {
  display: flex;
  flex-direction: column;
  min-height: 80vh;
}

.app-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
}

.back-btn {
  background: white;
  color: var(--text-main);
  box-shadow: var(--shadow-sm);
  font-size: 0.9rem;
  padding: 0.5rem 1rem;
}

.header-title {
  margin: 0;
  font-size: 1.8rem;
  color: var(--primary-dark);
  text-shadow: 1px 1px 2px rgba(0,0,0,0.1);
}
</style>
