<template>
  <nav>
    <h2>Menú</h2>
    <ul>
      <li><NuxtLink :to="{name: 'index' }">Inicio</NuxtLink></li>
      <li><NuxtLink to="/about">Acerca</NuxtLink></li>
    </ul>
  </nav>
</template>

<script setup>
</script>

<style scoped>
nav {
  background: #222;
  color: white;
  padding: 10px;
}
</style>