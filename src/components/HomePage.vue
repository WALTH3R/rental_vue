<script setup>
defineProps (['brand','model','price','available'])
</script>

<template>

<div class="car">
    <h3 class = "card-title">{{ brand }} {{ model }}</h3>
    <p clcass = "card-price">price <span>{{ price }} BIF/day</span> </p>
    <button calss = "['btn-status', available? 'green' : 'red']">{{ available? 'available':'not available' }}</button>
</div>

</template>

<style scoped>

</style>
