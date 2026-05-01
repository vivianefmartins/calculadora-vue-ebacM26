<template>
<div class="calculadora">
  <h1>Calculadora</h1>

  <div class="inputs">
    <!-- Número 1 -->
    <input type="number" v-model="numero1" placeholder="digite o primeiro número">

    <!-- Operação -->
    <select v-model="operacao">
      <option value="+">+</option>
      <option value="-">-</option>
      <option value="*">*</option>
      <option value="/">/</option>
    </select>

    <!-- Número 2 -->
    <input type="number" v-model="numero2" placeholder="digite o segundo número">
  </div>

  <!-- Resultado -->
  <h2 class="resultado">Resultado: {{ resultado }}</h2>
</div>
</template>

<script>
export default {
  data() {
    return {
      numero1: '',
      numero2: '',
      operacao: '+'
    }
  },

  computed: {
    resultado() {
      const n1 = Number(this.numero1)
      const n2 = Number(this.numero2)

      switch (this.operacao) {
        case '+':
          return n1 + n2
        case '-':
          return n1 - n2
        case '*':
          return n1 * n2
        case '/':
          return n2 !== 0 ? n1 / n2 : 'Erro'
      }
    }
  }
}
</script>

<style>
body {
  background-color: #e5e5e5;
  margin: 0;
  font-family: Arial, sans-serif;
}

/* Caixa da calculadora */
.calculadora {
  background-color: #87d7f5;
  max-width: 600px;
  margin: 80px auto;
  padding: 40px;
  border-radius: 20px;
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.15);
  text-align: center;
}

/* Título */
.calculadora h1 {
  font-size: 2.5rem;
  margin-bottom: 50px;
  color: #000;
  font-weight: bold;
}

/* Área dos inputs */
.inputs {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 15px;
}

/* Inputs e select */
.inputs input,
.inputs select {
  height: 45px;
  padding: 0 15px;
  font-size: 1.1rem;
  border: 2px solid #2d6cdf;
  border-radius: 10px;
  outline: none;
  background-color: #fff;
  color: #000;
  text-align: center;
  transition: 0.2s;
}

/* Efeito quando clica */
.inputs input:focus,
.inputs select:focus {
  border-color: #1a4fbf;
}

/* Resultado */
.resultado {
  margin-top: 30px;
  font-size: 2rem;
  color: #1a237e;
  font-weight: 500;
}
</style>
