<template>
  <h1>Ejercicio 1</h1>
  <h2>Kiosco</h2>
  <form action="">
    <label for="">Producto1</label>
    <input type="number" v-model="pro1"><br>
    <label for="">Producto2</label>
    <input type="number" v-model="pro2"><br>
    <label for="">Producto3</label>
    <input type="number" v-model="pro3"><br>
    <input type="button" @click="calcularTotal()" value="Calcular Total">
  </form>
  <p>total a pagar es: {{ total }}</p>
  <label for="">ingrese el pago</label>
  <input type="number" v-model="pago"><br>
  <input type="button" @click="calcularVuelto()" value="Calcular vuelto">

  <p>el vuelto es {{ vuelto }}</p>
</template>


<script setup>
import { ref } from 'vue';
var pro1 = ref(0)
var pro2 = ref(0)
var pro3 = ref(0)
var pago= ref(0)
var total = ref(0) 
var vuelto=ref(0)

function calcularTotal (){
  total.value = pro1.value + pro2.value + pro3.value
}

function calcularVuelto (){
  vuelto.value= total.value-pago.value

}
</script>