<script setup>
import ProductGrid from './ProductGrid.vue'

// Recebe a lista de produtos que veio do "StoreView.vue"
defineProps({
  products: Array
})
</script>

<template>
  <main class="store-content">
    <h1 class="store-title">
      Loja - Playstation 4 e 5 
      <span class="console-icon">🎮</span> 
    </h1>

    <div class="filter-bar">
      <div class="view-options">
        <span class="grid-icon active">&#9638;</span>
        <span class="list-icon">&#9776;</span>
        <span>Exibindo 1–20 de 106 resultados</span>
      </div>
      <div class="sort-options">
        <select>
          <option value="default">Ordenação padrão</option>
          <option value="price-asc">Menor Preço</option>
          <option value="price-desc">Maior Preço</option>
        </select>
         <select>
          <option value="20">Show 20</option>
          <option value="40">Show 40</option>
        </select>
      </div>
    </div>

    <ProductGrid :products="products" />
  </main>
</template>

<style scoped>
.store-content {
  width: 100%; /* Ocupa o resto do espaço */
}

.store-title {
  color: #fff;
  font-size: 1.8em;
  margin-top: 0;
  margin-bottom: 20px;
  border-bottom: 3px solid #8A2BE2; /* Linha roxa */
  padding-bottom: 10px;
  display: inline-block; /* Faz a borda ficar só no texto */
}

.filter-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  color: #ccc;
  font-size: 1em;
  background-color: #2a2a2a;
  padding: 15px;
  border-radius: 5px;
}

.view-options {
  display: flex;
  align-items: center;
  gap: 15px;
}

.grid-icon, .list-icon {
  font-size: 1.5em;
  cursor: pointer;
}
.grid-icon.active, .list-icon.active {
  color: #8A2BE2; /* Roxo */
}

.sort-options {
  display: flex;
  gap: 10px;
}

select {
  background-color: #333;
  color: #fff;
  border: 1px solid #555;
  padding: 8px 12px;
  border-radius: 5px;
  font-size: 1em;
}
</style>