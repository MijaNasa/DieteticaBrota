<template>
  <section class="section-padding bg-accent text-white">
    <div class="container benefits-grid">
      <div v-for="benefit in benefits" :key="benefit.title" class="benefit-item">
        <div class="benefit-icon">{{ benefit.icon }}</div>
        <h3>{{ benefit.title }}</h3>
        <p>{{ benefit.desc }}</p>
      </div>
    </div>
  </section>
</template>

<script setup>
const benefits = [
  { title: 'Mejor alimentación', desc: 'Nutrí tu cuerpo con lo que realmente necesita.', icon: '🥗' },
  { title: 'Más energía', desc: 'Sentite vital y renovado todos los días.', icon: '⚡' },
  { title: 'Opciones saludables', desc: 'Variedad de productos para cada estilo de vida.', icon: '🍎' },
  { title: 'Productos naturales', desc: 'Sin procesamientos innecesarios, directo a vos.', icon: '🌱' },
];
</script>

<style scoped>
.bg-accent {
  background-color: var(--color-primary);
  color: white;
  border-radius: var(--radius-lg);
  margin: 0 var(--spacing-sm);
}

.benefits-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: var(--spacing-lg);
  text-align: center;
}

.benefit-icon {
  font-size: 3rem;
  margin-bottom: var(--spacing-sm);
}

.benefit-item h3 {
  color: white;
  font-size: 1.3rem;
  margin-bottom: 0.5rem;
}

.benefit-item p {
  opacity: 0.9;
  font-size: 0.95rem;
}
</style>
