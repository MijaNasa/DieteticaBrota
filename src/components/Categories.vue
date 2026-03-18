<template>
  <section id="categorias" class="section-padding bg-light">
    <div class="container">
      <div class="section-header text-center">
        <h2 class="section-title">Nuestras Categorías</h2>
        <p class="section-subtitle">Explorá la variedad de productos naturales que tenemos para vos.</p>
      </div>

      <div class="categories-grid">
        <div v-for="cat in categories" :key="cat.name" class="category-card">
          <div class="card-icon">{{ cat.icon }}</div>
          <h3>{{ cat.name }}</h3>
          <p>{{ cat.desc }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const categories = [
  { name: 'Frutos secos', icon: '🥜', desc: 'Mixes, almendras, nueces y más.' },
  { name: 'Semillas', icon: '🌾', desc: 'Chía, lino, girasol y sésamo.' },
  { name: 'Productos sin TACC', icon: '🌾❌', desc: 'Opciones aptas para celíacos.' },
  { name: 'Productos veganos', icon: '🥦', desc: 'Alimentación 100% plant-based.' },
  { name: 'Snacks saludables', icon: '🍌', desc: 'Picoteo natural para tu día.' },
  { name: 'Harinas alternativas', icon: '🥣', desc: 'Almendra, coco, garbanzo.' },
  { name: 'Productos a granel', icon: '⚖️', desc: 'Comprá solo lo que necesitás.' },
];
</script>

<style scoped>
.bg-light {
  background-color: var(--color-secondary);
  border-radius: var(--radius-lg);
  margin: 0 var(--spacing-sm);
}

.text-center {
  text-align: center;
  max-width: 600px;
  margin: 0 auto var(--spacing-lg);
}

.section-subtitle {
  color: var(--color-text-light);
}

.categories-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: var(--spacing-md);
}

.category-card {
  background: white;
  padding: var(--spacing-md);
  border-radius: var(--radius-md);
  text-align: center;
  transition: var(--transition-normal);
  border: 1px solid rgba(0,0,0,0.05);
}

.category-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 10px 30px rgba(0,0,0,0.05);
  border-color: var(--color-primary-light);
}

.card-icon {
  font-size: 2.5rem;
  margin-bottom: var(--spacing-sm);
}

.category-card h3 {
  font-size: 1.2rem;
  margin-bottom: 0.5rem;
}

.category-card p {
  font-size: 0.9rem;
  color: var(--color-text-light);
}
</style>
