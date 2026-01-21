<script setup>
import { reactive, computed } from 'vue'
import Header from './components/Header.vue'

const state = reactive({
  primaryNum: 0,
  secondaryNum: 0,
  operation: 'soma'
})

const result = computed(() => {
  switch (state.operation) {
    case 'soma':
      return `Resultado: ${state.primaryNum + state.secondaryNum}`
    case 'subtracao':
      return `Resultado: ${state.primaryNum - state.secondaryNum}`
    case 'multiplicacao':
      return `Resultado: ${state.primaryNum * state.secondaryNum}`
    case 'divisao':
      return state.secondaryNum !== 0 && state.secondaryNum
        ? `Resultado: ${state.primaryNum / state.secondaryNum}`
        : 'Erro: Não é possível dividir por zero'
    default:
      return 'Resultado: 0'
  }
})
</script>

<template>
  <div class="container d-flex flex-column vh-100 justify-content-center">
    <Header />
    <div class="row">
      <div class="col-4 form-floating">
        <input type="number" class="form-control" id="operando1" placeholder="Primeiro operando" v-model.number="state.primaryNum"">
        <label class="ps-4" for="operando1">Primeiro operando</label>
      </div>
      <div class="col-4 form-floating">
        <input type="number" class="form-control" id="operando2" placeholder="Segundo operando" v-model.number="state.secondaryNum"">
        <label class="ps-4" for="operando2">Segundo operando</label>
      </div>
      <div class="col-4 form-floating">
        <select name="operacao" id="operacao" class="form-select" v-model="state.operation">
          <option value="soma">Soma</option>
          <option value="subtracao">Subtração</option>
          <option value="multiplicacao">Multiplicação</option>
          <option value="divisao">Divisão</option>
        </select>
        <label class="ps-4" for="operacao">Operação</label>
      </div>
    </div>
    <div class="text-center fs-1 text">{{ result }}</div>
  </div>
</template>

<style scoped>
</style>
