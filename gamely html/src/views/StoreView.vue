<script setup>
import { ref } from 'vue'
// Importando os componentes das pastas corretas
import Sidebar from '../components/layout/Sidebar.vue'
import StoreContent from '../components/store/StoreContent.vue'

// Nossos dados falsos (mock data)
const products = ref([
  {
    id: 1,
    image: new URL('@/assets/images/gta-v.jpg', import.meta.url),
    category: 'Combo Xbox',
    title: 'GTA 5',
    price: 40.90,
    oldPrice: 160.00,
    rating: 5
  },
  {
    id: 2,
    image: new URL('@/assets/images/horizon.jpg', import.meta.url),
    category: 'Combo Play Station',
    title: 'Horizon Zero Dawn',
    price: 35.90,
    oldPrice: 140.00,
    rating: 5
  },
  {
    id: 3,
    image: new URL('@/assets/images/dants_inferno.jpg', import.meta.url),
    category: 'Combo Play Station',
    title: 'Dante\'s Inferno',
    price: 50.90,
    oldPrice: 150.00,
    rating: 5
  },
  {
    id: 4,
    image: new URL('@/assets/images/dragon_ball.avif', import.meta.url),
    category: 'Combo Play Station',
    title: 'Dragon Ball XV 2',
    price: 18.90,
    oldPrice: 160.00,
    rating: 4
  }
])
</script>

<template>
  <div class="page-container">
    <nav class="breadcrumbs">
      Página Inicial &gt; Loja
    </nav>
    
    <div class="store-layout">
      <Sidebar />
      
      <StoreContent :products="products" />
    </div>
  </div>
</template>

<style scoped>
.page-container {
  /* Mesma largura máxima do header para alinhar */
  width: 90%;
  max-width: 1400px; 
  margin: 30px auto; /* Centraliza e dá espaço do header */
}

/* Isso cria o layout principal de duas colunas */
.store-layout {
  display: flex;
  gap: 30px; /* Espaço entre a sidebar e o conteúdo */
}

.breadcrumbs {
  margin-bottom: 20px;
  font-size: 1em;
  color: #aaa; /* Cor cinza claro */
}
</style>