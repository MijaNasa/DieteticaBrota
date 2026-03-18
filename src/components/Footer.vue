<template>
  <footer class="footer">
    <div class="container section-padding">
      <div class="footer-grid">
        <div class="footer-info">
          <div class="logo">
            <span class="logo-text">Brota</span>
            <span class="logo-subtext">Mercado Saludable</span>
          </div>
          <p class="footer-description">
            Alimentación saludable, natural y consciente para mejorar tu calidad de vida.
          </p>
        </div>

        <div class="footer-contact">
          <h3>Contacto</h3>
          <ul>
            <li>
              <strong>Dirección:</strong><br>
              Catamarca 1991, Rosario
            </li>
            <li>
              <strong>Teléfono / WhatsApp:</strong><br>
              +54 341 301-3417
            </li>
          </ul>
        </div>

        <div class="footer-social">
          <h3>Seguinos</h3>
          <a href="https://www.instagram.com/brota.market/" target="_blank" class="instagram-link">
            Instagram @brota.mercado
          </a>
        </div>
      </div>
      
      <div class="footer-bottom">
        <p>&copy; {{ new Date().getFullYear() }} Brota Mercado Saludable. Todos los derechos reservados.</p>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  background-color: var(--color-secondary);
  border-top: 1px solid rgba(0,0,0,0.05);
}

.footer-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: var(--spacing-lg);
  margin-bottom: var(--spacing-lg);
}

.logo {
  display: flex;
  flex-direction: column;
  margin-bottom: var(--spacing-sm);
}

.logo-text {
  font-size: 1.8rem;
  font-weight: 800;
  color: var(--color-primary);
  line-height: 1;
}

.logo-subtext {
  font-size: 0.8rem;
  font-weight: 600;
  color: var(--color-primary-light);
  text-transform: uppercase;
  letter-spacing: 1px;
}

.footer-description {
  max-width: 300px;
  color: var(--color-text-light);
}

.footer h3 {
  font-size: 1.2rem;
  margin-bottom: var(--spacing-sm);
}

.footer ul li {
  margin-bottom: var(--spacing-sm);
  color: var(--color-text-light);
}

.instagram-link {
  color: var(--color-primary);
  font-weight: 600;
}

.footer-bottom {
  text-align: center;
  padding-top: var(--spacing-md);
  border-top: 1px solid rgba(0,0,0,0.1);
  color: var(--color-text-light);
  font-size: 0.9rem;
}
</style>
