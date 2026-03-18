<template>
  <section id="productos" class="section-padding">
    <div class="container">
      <div class="section-header text-center">
        <h2 class="section-title">Productos Destacados</h2>
        <p class="section-subtitle">Lo más elegido por nuestra comunidad saludable.</p>
      </div>

      <div class="products-grid">
        <div v-for="product in products" :key="product.name" class="product-card">
          <div class="product-img">
            <img :src="product.img" :alt="product.name" />
          </div>
          <div class="product-info">
            <h3>{{ product.name }}</h3>
            <p>{{ product.desc }}</p>
            <a href="https://wa.me/543413013417" target="_blank" class="btn btn-outline btn-sm">Consultar</a>
          </div>
        </div>
      </div>
      
      <div class="view-more text-center" style="margin-top: var(--spacing-lg);">
        <a href="https://www.instagram.com/brota.mercado/" target="_blank" class="btn btn-primary">Ver más en Instagram</a>
      </div>
    </div>
  </section>
</template>

<script setup>
const products = [
  { name: 'Mix Premium', desc: 'Mix de frutos secos seleccionados sin sal.', img: '/src/assets/images/placeholder_product.png' },
  { name: 'Granola Energética', desc: 'Con avena, miel, coco y frutos secos.', img: '/src/assets/images/placeholder_product.png' },
  { name: 'Semillas de Chía', desc: 'Fuente natural de Omega-3 y fibra.', img: '/src/assets/images/placeholder_product.png' },
  { name: 'Harina de Almendras', desc: 'Ideal para repostería saludable y sin gluten.', img: '/src/assets/images/placeholder_product.png' },
  { name: 'Snacks de Coco', desc: 'Chips de coco natural, sin azúcar agregada.', img: '/src/assets/images/placeholder_product.png' },
];
</script>

<style scoped>
.text-center {
  text-align: center;
  max-width: 600px;
  margin: 0 auto var(--spacing-lg);
}

.products-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: var(--spacing-md);
}

.product-card {
  background: white;
  border-radius: var(--radius-md);
  overflow: hidden;
  border: 1px solid rgba(0,0,0,0.05);
  transition: var(--transition-normal);
}

.product-card:hover {
  transform: scale(1.02);
  box-shadow: 0 10px 25px rgba(0,0,0,0.08);
}

.product-img {
  height: 200px;
  background-color: #f9f9f9;
  display: flex;
  align-items: center;
  justify-content: center;
}

.product-img img {
  max-height: 80%;
  object-fit: contain;
}

.product-info {
  padding: var(--spacing-md);
  text-align: center;
}

.product-info h3 {
  font-size: 1.1rem;
  margin-bottom: 0.5rem;
}

.product-info p {
  font-size: 0.9rem;
  color: var(--color-text-light);
  margin-bottom: var(--spacing-md);
  height: 2.7rem;
  overflow: hidden;
}

.btn-sm {
  padding: 0.5rem 1.2rem;
  font-size: 0.85rem;
}
</style>
