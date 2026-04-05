<script setup>
defineEmits(['select'])
</script>

<template>
  <div class="selector-container">
    <h1 class="title-bounce">Vybírej Hru! 🎲</h1>
    <p class="subtitle">Vyber si, co chceš dneska trénovat.</p>

    <div class="games-grid">
      <div class="game-card" @click="$emit('select', 'pyramid')">
        <div class="icon">🔺</div>
        <h2>Pyramida</h2>
        <p>Sčítání a odčítání v pyramidě s čísly.</p>
      </div>

      <div class="game-card" @click="$emit('select', 'subtraction')">
        <div class="icon">➖</div>
        <h2>Přes desítku</h2>
        <p>Procvič si odčítání se záludným přechodem.</p>
      </div>

      <div class="game-card" @click="$emit('select', 'threeNumbers')">
        <div class="icon">➕➖</div>
        <h2>Tři čísla</h2>
        <p>Sčítej a odčítej v jednom dlouhém příkladu.</p>
      </div>
    </div>

    <div class="test-section">
      <button class="test-btn success" @click="$emit('select', 'test')">
        🏆 Spustit velký test! 🏆
      </button>
    </div>
  </div>
</template>

<style scoped>
.selector-container {
  text-align: center;
}

.subtitle {
  font-size: 1.2rem;
  color: var(--text-muted);
  margin-bottom: 3rem;
}

.games-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1.5rem;
  margin-bottom: 3rem;
}

.game-card {
  background: var(--card-bg);
  padding: 2rem 1rem;
  border-radius: var(--border-radius);
  box-shadow: var(--shadow-sm);
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
  border: 2px solid transparent;
}

.game-card:hover {
  transform: translateY(-5px);
  box-shadow: var(--shadow-md);
  border-color: var(--primary);
}

.game-card .icon {
  font-size: 3rem;
  margin-bottom: 1rem;
}

.game-card h2 {
  font-size: 1.4rem;
  margin-bottom: 0.5rem;
  color: var(--primary-dark);
}

.game-card p {
  color: var(--text-muted);
  font-size: 0.95rem;
  margin: 0;
}

.test-section {
  margin-top: 2rem;
}

.test-btn {
  font-size: 1.3rem;
  padding: 1rem 3rem;
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0% { box-shadow: 0 0 0 0 rgba(67, 233, 123, 0.7); }
  70% { box-shadow: 0 0 0 15px rgba(67, 233, 123, 0); }
  100% { box-shadow: 0 0 0 0 rgba(67, 233, 123, 0); }
}
</style>
