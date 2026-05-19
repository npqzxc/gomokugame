<template>
  <div class="app-container">
    <Gomoku />
  </div>
</template>

<script setup>
import Gomoku from './components/Gomoku.vue'
</script>

<style scoped>
.app-container {
  width: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
}
</style>
