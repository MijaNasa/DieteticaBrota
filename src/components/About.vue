<template>
  <section id="nosotros" class="section-padding">
    <div class="container about-grid">
      <div class="about-content">
        <span class="section-tag">Sobre Nosotros</span>
        <h2 class="section-title">Promovemos una vida saludable y consciente</h2>
        <p class="about-text">
          En Brota Mercado Saludable, creemos que la alimentación es el pilar fundamental de nuestro bienestar. Por eso, seleccionamos cuidadosamente productos naturales y nutritivos que cuidan tu cuerpo y el medio ambiente.
        </p>
        <div class="about-highlights">
          <div class="highlight-item">
            <span class="icon">🌿</span>
            <div>
              <h3>Productos Naturales</h3>
              <p>Seleccionamos lo mejor de la naturaleza para vos.</p>
            </div>
          </div>
          <div class="highlight-item">
            <span class="icon">🧘</span>
            <div>
              <h3>Alimentación Consciente</h3>
              <p>Fomentamos hábitos que nutren cuerpo y alma.</p>
            </div>
          </div>
          <div class="highlight-item">
            <span class="icon">✨</span>
            <div>
              <h3>Calidad y Selección</h3>
              <p>Solo productos de alta calidad para tu bienestar.</p>
            </div>
          </div>
        </div>
      </div>
      <div class="about-image">
        <div class="image-wrapper">
          <img src="../assets/images/about_img.png" alt="Interior de la tienda" />
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.about-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--spacing-lg);
  align-items: center;
}

.section-tag {
  display: inline-block;
  color: var(--color-primary);
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 2px;
  font-size: 0.8rem;
  margin-bottom: var(--spacing-sm);
}

.section-title {
  font-size: 2.5rem;
  margin-bottom: var(--spacing-md);
}

.about-text {
  font-size: 1.1rem;
  color: var(--color-text-light);
  margin-bottom: var(--spacing-lg);
}

.about-highlights {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-md);
}

.highlight-item {
  display: flex;
  gap: var(--spacing-sm);
  align-items: flex-start;
}

.highlight-item .icon {
  font-size: 1.5rem;
  background: var(--color-secondary);
  width: 50px;
  height: 50px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: var(--radius-md);
  flex-shrink: 0;
}

.highlight-item h3 {
  font-size: 1.1rem;
  margin-bottom: 0.2rem;
}

.highlight-item p {
  color: var(--color-text-light);
  font-size: 0.95rem;
}

.image-wrapper {
  position: relative;
  border-radius: var(--radius-lg);
  overflow: hidden;
  box-shadow: 0 20px 40px rgba(0,0,0,0.1);
}

@media (max-width: 992px) {
  .about-grid {
    grid-template-columns: 1fr;
  }
  
  .about-image {
    order: -1;
  }
}
</style>
