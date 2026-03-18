<template>
  <section id="galeria" class="section-padding">
    <div class="container">
      <div class="section-header text-center">
        <h2 class="section-title">Nuestra Galería</h2>
        <p class="section-subtitle">Un recorrido visual por nuestros productos y local en Rosario.</p>
      </div>

      <div class="gallery-grid">
        <div class="gallery-item large">
          <img src="../assets/images/about_img.png" alt="Local Brota" />
        </div>
        <div class="gallery-item">
          <img src="../assets/images/hero_bg.png" alt="Productos Naturales" />
        </div>
        <div class="gallery-item">
          <img src="../assets/images/placeholder_product.png" alt="Frutos Secos" />
        </div>
        <div class="gallery-item">
          <img src="../assets/images/placeholder_product.png" alt="Cereales" />
        </div>
        <div class="gallery-item">
          <img src="../assets/images/about_img.png" alt="Detalle Productos" />
        </div>
      </div>
      
      <div id="instagram" class="instagram-section" style="margin-top: var(--spacing-xl);">
        <div class="instagram-header text-center">
          <h3 class="insta-handle">@brota.mercado</h3>
          <p>Seguinos para recetas, tips y novedades.</p>
        </div>
        <div class="insta-simulation-grid">
          <div v-for="i in 4" :key="i" class="insta-post-placeholder">
            <img src="../assets/images/hero_bg.png" alt="Insta Post" />
          </div>
        </div>
        <div class="text-center" style="margin-top: var(--spacing-md);">
          <a href="https://www.instagram.com/brota.market/" target="_blank" class="btn btn-outline">Ver Instagram</a>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.text-center { text-align: center; margin-bottom: var(--spacing-lg); }

.gallery-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  grid-auto-rows: 200px;
  gap: var(--spacing-sm);
}

.gallery-item {
  position: relative;
  overflow: hidden;
  border-radius: var(--radius-md);
}

.gallery-item img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: var(--transition-normal);
}

.gallery-item:hover img {
  transform: scale(1.1);
}

.gallery-item.large {
  grid-column: span 2;
  grid-row: span 2;
}

@media (max-width: 768px) {
  .gallery-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

.insta-handle {
  font-size: 2rem;
  color: #e1306c;
  margin-bottom: 0.5rem;
}

.insta-simulation-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: var(--spacing-sm);
  margin-top: var(--spacing-md);
}

.insta-post-placeholder {
  aspect-ratio: 1;
  background-color: #eee;
  border-radius: var(--radius-sm);
  overflow: hidden;
}

.insta-post-placeholder img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
</style>
