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
const numB = ref(0)
const userAnswer = ref('')
const status = ref('neutral')
const message = ref('')
const isSolved = ref(false)

const generateGame = () => {
  message.value = ''
  status.value = 'neutral'
  userAnswer.value = ''
  isSolved.value = false

  // Number to subtract (2 to 9)
  const b = Math.floor(Math.random() * 8) + 2
  
  // Last digit of A must be less than B to force crossing a 10
  const aLastDigit = Math.floor(Math.random() * b)
  
  // Tens of A (1 to 9)
  const aTens = Math.floor(Math.random() * 9) + 1
  
  const a = aTens * 10 + aLastDigit

  numA.value = a
  numB.value = b
}

const checkResult = () => {
  if (userAnswer.value === '') {
    status.value = 'neutral'
    return
  }
  
  const correct = numA.value - numB.value
  if (Number(userAnswer.value) === correct) {
    status.value = 'correct'
    isSolved.value = true
    message.value = 'Skvělé!'
    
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
      <span class="operator">-</span>
      <span class="number">{{ numB }}</span>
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
  padding: 4rem 2rem;
}

.equation {
  display: flex;
  align-items: center;
  gap: 15px;
  font-size: 3rem;
  font-weight: 900;
  color: var(--primary-dark);
  margin-bottom: 2rem;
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
</style>
