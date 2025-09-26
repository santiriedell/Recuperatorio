<template>
    <h1>ejercicio 3</h1>
  <form action="">
    <label for="">Sueldo Basico</label>
    <input type="number" v-model="sueldobasico"><br>
    <label for="">MONTO DE VENTAS</label>
    <input type="number" v-model="montov"><br>
    <input type="button" @click="calcularTotal()" value="Calcular Total">
  </form>
</template>

<script setup>
import { ref } from 'vue';
var sueldobasico=ref(0)
var montov=ref(0)
</script>