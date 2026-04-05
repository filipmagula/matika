<script setup>
import { ref, onMounted } from 'vue'
import NumberInput from '../ui/NumberInput.vue'

const props = defineProps({
  isTestMode: {
    type: Boolean,
    default: false
  }
})

const emit = defineEmits(['test-success'])

const cells = ref(Array(10).fill(''))
const solution = ref(Array(10).fill(0))
const isVisible = ref(Array(10).fill(false))
const status = ref(Array(10).fill('neutral'))

const message = ref('')
const isSolved = ref(false)

// Row configurations for rendering
const rows = [
  { id: 3, count: 1, indices: [0], operator: null },
  { id: 2, count: 2, indices: [1, 2], operator: '+' },
  { id: 1, count: 3, indices: [3, 4, 5], operator: '-' },
  { id: 0, count: 4, indices: [6, 7, 8, 9], operator: '+' }
]

// The 6 relationships (equations)
// format: [result, op, left, right] where op is + or -
// e.g., result = left + right => if we know any two, we can find the third
const equations = [
  [3, '+', 6, 7],
  [4, '+', 7, 8],
  [5, '+', 8, 9],
  [1, '-', 3, 4], // 1 = 3 - 4  => 3 = 1 + 4, 4 = 3 - 1
  [2, '-', 4, 5], // 2 = 4 - 5  => 4 = 2 + 5, 5 = 4 - 2
  [0, '+', 1, 2],
]

const isSolvable = (visibleMask) => {
  let known = [...visibleMask]
  let progress = true
  
  while (progress) {
    progress = false
    for (const [res, op, a, b] of equations) {
      if (known[a] && known[b] && !known[res]) {
        known[res] = true; progress = true;
      } else if (known[res] && known[b] && !known[a]) {
        known[a] = true; progress = true;
      } else if (known[res] && known[a] && !known[b]) {
        known[b] = true; progress = true;
      }
    }
  }
  return known.every(k => k)
}

const generateGame = () => {
  message.value = ''
  isSolved.value = false
  status.value = Array(10).fill('neutral')
  
  // 1. Generate bottom row
  const d2 = Math.floor(Math.random() * 8) + 1
  const d3 = Math.floor(Math.random() * 8) + 1
  const d0 = d2 + Math.floor(Math.random() * 5)
  const d1 = d3 + Math.floor(Math.random() * 5)
  
  const sol = Array(10).fill(0)
  sol[6] = d0; sol[7] = d1; sol[8] = d2; sol[9] = d3;
  sol[3] = sol[6] + sol[7]; sol[4] = sol[7] + sol[8]; sol[5] = sol[8] + sol[9];
  sol[1] = sol[3] - sol[4]; sol[2] = sol[4] - sol[5];
  sol[0] = sol[1] + sol[2];
  solution.value = sol

  // 2. Find a solvable mask with exactly 4 visible items
  let mask
  let solvable = false
  while (!solvable) {
    mask = Array(10).fill(false)
    let visibleCount = 0
    while (visibleCount < 4) {
      let r = Math.floor(Math.random() * 10)
      if (!mask[r]) {
        mask[r] = true
        visibleCount++
      }
    }
    solvable = isSolvable(mask)
  }

  isVisible.value = mask
  cells.value = sol.map((val, idx) => mask[idx] ? val : '')
}

const checkRowResult = () => {
  let allCorrect = true
  status.value = Array(10).fill('neutral')
  
  for (let i = 0; i < 10; i++) {
    if (!isVisible.value[i]) {
      if (cells.value[i] === '') {
        allCorrect = false
      } else if (Number(cells.value[i]) === solution.value[i]) {
        status.value[i] = 'correct'
      } else {
        status.value[i] = 'wrong'
        allCorrect = false
      }
    }
  }

  if (allCorrect) {
    isSolved.value = true
    message.value = 'Výborně! Pyramida je správně.'
    if (props.isTestMode) {
      setTimeout(() => emit('test-success'), 1000)
    }
  }
}

onMounted(() => {
  generateGame()
})
</script>

<template>
  <div class="card game-board">
    <div class="pyramid-container">
      <div v-for="r in rows" :key="r.id" class="pyramid-row-wrapper">
        <div class="pyramid-row">
          <div v-for="(idx, colIdx) in r.indices" :key="idx" class="cell-wrapper">
            <NumberInput 
              v-model="cells[idx]" 
              :readonly="isVisible[idx]"
              :status="status[idx]"
              @update:modelValue="checkRowResult"
            />
            <span v-if="r.operator && colIdx < r.indices.length - 1" class="operator">
              {{ r.operator }}
            </span>
          </div>
        </div>
      </div>
    </div>

    <div class="controls">
      <p class="message" v-if="message">{{ message }}</p>
      <button v-if="isSolved && !isTestMode" @click="generateGame" class="success">Další pyramida!</button>
    </div>
  </div>
</template>

<style scoped>
.game-board {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.pyramid-container {
  display: flex;
  flex-direction: column;
  gap: 15px;
  margin-bottom: 2rem;
  padding-top: 1rem;
}

.pyramid-row-wrapper {
  display: flex;
  justify-content: center;
  position: relative;
}

.pyramid-row {
  display: flex;
  gap: 20px;
  position: relative;
}

.cell-wrapper {
  position: relative;
  display: flex;
  align-items: center;
}

.operator {
  position: absolute;
  right: -15px; /* Between cells */
  top: 50%;
  transform: translate(50%, -50%);
  font-weight: 900;
  color: var(--primary);
  font-size: 1.5rem;
  z-index: 10;
  pointer-events: none;
}

/* Adjust operator position explicitly for small screens if needed, 
   but absolute positioning mostly works because of gap: 20px */
   
.message {
  font-size: 1.4rem;
  font-weight: bold;
  color: var(--success);
  text-align: center;
  margin-bottom: 1rem;
}

.controls {
  text-align: center;
  min-height: 80px;
}
</style>
