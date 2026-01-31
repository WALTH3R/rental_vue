<script setup>
import {ref} from 'vue';
import HomePage from './components/HomePage.vue';



</script>

<template>

 <div class="app">
  <h1> Vehicle Rental</h1>
  <div class="grille">
    <HomePage>
      brand = "Dodge"
      model = "viper"
      price = "150000"
      :available = "true"
    </HomePage>

    <HomePage>
      brand = "BMW"
      model = "M3 gtr"
      price = "70000 $"
      : available = "false"
    </HomePage>



  </div>
 </div>

</template>

<style scoped>

</style>
