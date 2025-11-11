<script setup>
import AppHeader from './components/layout/AppHeader.vue'
import StoreView from './views/StoreView.vue'
</script>

<template>
  <AppHeader />
  <main>
    <StoreView />
  </main>
  </template>

<style scoped>
/* 'main' aqui é só um container, 
   a 'StoreView' já tem suas próprias margens */
main {
  width: 100%;
}
</style>
