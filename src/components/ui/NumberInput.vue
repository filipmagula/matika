<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
  modelValue: {
    type: [Number, String],
    default: ''
  },
  status: {
    type: String, // 'neutral', 'correct', 'wrong'
    default: 'neutral'
  },
  readonly: {
    type: Boolean,
    default: false
  }
})

const emit = defineEmits(['update:modelValue'])

const onInput = (e) => {
  const val = e.target.value
  emit('update:modelValue', val === '' ? '' : Number(val))
}
</script>

<template>
  <input
    type="number"
    inputmode="numeric"
    pattern="[0-9]*"
    :value="modelValue"
    @input="onInput"
    :readonly="readonly"
    :class="['num-input', status, { readonly }]"
  />
</template>

<style scoped>
.num-input {
  width: 65px;
  height: 60px;
  border: 3px solid #e2e8f0;
  border-radius: 12px;
  text-align: center;
  font-size: 1.6rem;
  font-weight: 800;
  color: var(--text-main);
  background: white;
  transition: all 0.2s;
  box-shadow: inset 0 2px 4px rgba(0,0,0,0.05);
}

.num-input:focus {
  outline: none;
  border-color: var(--primary);
  box-shadow: 0 0 0 3px rgba(79, 172, 254, 0.3);
}

.num-input.readonly {
  background-color: #f1f5f9;
  border-color: #cbd5e1;
  color: #475569;
}

.num-input.correct {
  background-color: #dcfce7;
  border-color: #22c55e;
  color: #166534;
}

.num-input.wrong {
  background-color: #fee2e2;
  border-color: #ef4444;
  color: #991b1b;
  animation: shake 0.4s cubic-bezier(.36,.07,.19,.97) both;
}

@keyframes shake {
  10%, 90% { transform: translate3d(-1px, 0, 0); }
  20%, 80% { transform: translate3d(2px, 0, 0); }
  30%, 50%, 70% { transform: translate3d(-4px, 0, 0); }
  40%, 60% { transform: translate3d(4px, 0, 0); }
}

/* Hide arrows */
.num-input::-webkit-outer-spin-button,
.num-input::-webkit-inner-spin-button {
  -webkit-appearance: none;
  margin: 0;
}
.num-input {
  -moz-appearance: textfield;
}
</style>
