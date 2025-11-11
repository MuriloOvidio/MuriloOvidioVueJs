<script setup>
import ProductCard from './ProductCard.vue'

// Recebe a lista de produtos
defineProps({
  products: Array
})
</script>

<template>
  <div class="product-grid">
    <ProductCard
      v-for="product in products"
      :key="product.id"
      :product-data="product"
    />
  </div>
</template>

<style scoped>
.product-grid {
  display: grid;
  /* Cria colunas que tentam ter 250px, 
    mas se ajustam para preencher o espaço (1fr).
    Isso é mais responsivo do que 'repeat(4, 1fr)'.
  */
  grid-template-columns: repeat(auto-fill, minmax(230px, 1fr));
  gap: 20px; /* Espaço entre os cards */
}
</style>