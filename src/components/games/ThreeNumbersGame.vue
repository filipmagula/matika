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

const numA = ref(0)
const op1 = ref('+')
const numB = ref(0)
const op2 = ref('-')
const numC = ref(0)

const userAnswer = ref('')
const status = ref('neutral')
const message = ref('')
const isSolved = ref(false)
const correctResult = ref(0)

const generateGame = () => {
  message.value = ''
  status.value = 'neutral'
  userAnswer.value = ''
  isSolved.value = false

  const pattern = Math.random() > 0.5 ? 1 : 2; // 1: A + B - C, 2: A - B + C
  
  if (pattern === 1) {
    op1.value = '+'
    op2.value = '-'
    numA.value = Math.floor(Math.random() * 20) + 1
    numB.value = Math.floor(Math.random() * 10) + 1
    // ensure C is smaller than A+B to avoid negative
    const maxC = numA.value + numB.value
    numC.value = Math.floor(Math.random() * (maxC - 1)) + 1
    correctResult.value = numA.value + numB.value - numC.value
  } else {
    op1.value = '-'
    op2.value = '+'
    numA.value = Math.floor(Math.random() * 20) + 10 // 10 to 29
    numB.value = Math.floor(Math.random() * (numA.value - 1)) + 1 // 1 to A-1
    numC.value = Math.floor(Math.random() * 15) + 1
    correctResult.value = numA.value - numB.value + numC.value
  }
}

const checkResult = () => {
  if (userAnswer.value === '') {
    status.value = 'neutral'
    return
  }
  
  if (Number(userAnswer.value) === correctResult.value) {
    status.value = 'correct'
    isSolved.value = true
    message.value = 'Výborně!'
    
    if (props.isTestMode) {
      setTimeout(() => emit('test-success'), 800)
    }
  } else {
    status.value = 'wrong'
  }
}

onMounted(() => {
  generateGame()
})
</script>

<template>
  <div class="card game-board">
    <div class="equation">
      <span class="number">{{ numA }}</span>
      <span class="operator">{{ op1 }}</span>
      <span class="number">{{ numB }}</span>
      <span class="operator">{{ op2 }}</span>
      <span class="number">{{ numC }}</span>
      <span class="operator">=</span>
      <NumberInput 
        v-model="userAnswer" 
        :status="status"
        @update:modelValue="checkResult"
      />
    </div>

    <div class="controls">
      <p class="message" v-if="message">{{ message }}</p>
      <button v-if="isSolved && !isTestMode" @click="generateGame" class="success">Další příklad!</button>
    </div>
  </div>
</template>

<style scoped>
.game-board {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 4rem 1rem;
}

.equation {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  font-size: 2.5rem;
  font-weight: 900;
  color: var(--primary-dark);
  margin-bottom: 2rem;
  flex-wrap: wrap;
}

.operator {
  color: var(--secondary);
}

.message {
  font-size: 1.4rem;
  font-weight: bold;
  color: var(--success);
  text-align: center;
  margin-bottom: 1rem;
  min-height: 2rem;
}

.controls {
  text-align: center;
  min-height: 80px;
}

@media (max-width: 500px) {
  .equation {
    font-size: 1.8rem;
    gap: 8px;
  }
}
</style>
