<script setup>
// Recebe os dados de UM produto específico
defineProps({
  productData: Object
})
</script>

<template>
  <div class="product-card">
    <div class="card-image">
      <img :src="productData.image" :alt="productData.title">
    </div>
    <div class="card-content">
      <span class="category">{{ productData.category }}</span>
      <h4 class="title">{{ productData.title }}</h4>
      <div class="price-container">
        <span class="price">R${{ productData.price.toFixed(2).replace('.', ',') }}</span>
        <span class="old-price">R${{ productData.oldPrice.toFixed(2).replace('.', ',') }}</span>
      </div>
      <div class="rating">
        <span class="star" v-for="n in productData.rating" :key="'full-' + n">★</span>
        <span class="star empty" v-for="n in (5 - productData.rating)" :key="'empty-' + n">★</span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.product-card {
  background-color: #2a2a2a; /* Cor de fundo do card */
  border-radius: 8px;
  overflow: hidden; /* Garante que a imagem não vaze */
  transition: transform 0.2s ease, box-shadow 0.2s ease;
  cursor: pointer;
}

.product-card:hover {
  transform: translateY(-5px); /* Efeito de "levantar" */
  box-shadow: 0 5px 15px rgba(138, 43, 226, 0.3); /* Sombra roxa */
}

.card-image img {
  width: 100%;
  height: 250px; /* Aumentei a altura para ficar mais parecido */
  object-fit: cover; /* Faz a imagem cobrir o espaço sem distorcer */
}

.card-content {
  padding: 15px;
  color: #fff;
}

.category {
  font-size: 0.8em;
  color: #aaa;
  display: block;
  margin-bottom: 5px;
}

.title {
  font-size: 1.1em;
  font-weight: bold;
  margin: 0 0 10px 0;
  color: #fff;
  /* Garante que o título não quebre em 3 linhas */
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.price-container {
  margin-bottom: 10px;
}

.price {
  font-size: 1.2em;
  font-weight: bold;
  /* Na imagem o preço não é verde, é branco ou cinza claro */
  color: #fff; 
  margin-right: 10px;
}

.old-price {
  font-size: 0.9em;
  color: #777;
  text-decoration: line-through; /* Preço riscado */
}

.rating .star {
  color: #f39c12; /* Amarelo para estrelas */
}
.rating .star.empty {
  color: #555; /* Estrela vazia */
}
</style>