<template>
  <aside class="sidebar">
    <div class="sidebar-content">
      <h3>CATEGORIAS:</h3>
      <ul>
        <li><a href="#">&gt; Ação / Aventura</a></li>
        <li><a href="#">&gt; RPG</a></li>
        <li><a href="#">&gt; Shooter</a></li>
        <li><a href="#">&gt; Corrida</a></li>
        <li><a href="#">&gt; Esportes</a></li>
        <li><a href="#">&gt; Multijogador</a></li>
      </ul>
    </div>
  </aside>
</template>

<style scoped>
.sidebar {
  width: 250px; /* Largura fixa para a sidebar */
  flex-shrink: 0; /* Impede que a sidebar encolha */
}
/* Adicionei um 'fundo' para a sidebar como na imagem */
.sidebar-content {
  background-color: #2a2a2a;
  padding: 20px;
  border-radius: 5px;
}

.sidebar h3 {
  color: #fff;
  margin-top: 0;
  margin-bottom: 15px;
  padding-bottom: 10px;
  border-bottom: 1px solid #444;
}

.sidebar ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.sidebar li {
  margin-bottom: 12px;
}

.sidebar a {
  text-decoration: none;
  color: #ccc; /* Cor cinza claro */
  font-weight: bold;
  font-size: 1.1em;
  transition: color 0.2s;
}

.sidebar a:hover {
  color: #8A2BE2; /* Roxo para o hover */
}
</style>