<template>
  <section id="contacto" class="section-padding">
    <div class="container location-grid">
      <div class="contact-info">
        <h2 class="section-title">Estamos cerca tuyo</h2>
        <p class="contact-desc">Visitá nuestro local en el corazón de Rosario.</p>
        
        <div class="contact-details">
          <div class="detail-item">
            <span class="icon">📍</span>
            <div>
              <h3>Dirección</h3>
              <p>Catamarca 1991, Rosario, Santa Fe</p>
            </div>
          </div>
          <div class="detail-item">
            <span class="icon">📞</span>
            <div>
              <h3>Teléfono / WhatsApp</h3>
              <p>+54 341 301-3417</p>
            </div>
          </div>
          <div class="detail-item">
            <span class="icon">⏰</span>
            <div>
              <h3>Horarios</h3>
              <p>Lunes a Viernes: 09:00 - 20:00<br>Sábados: 09:00 - 14:00</p>
            </div>
          </div>
        </div>

        <div class="contact-actions">
          <a href="https://wa.me/543413013417" target="_blank" class="btn btn-whatsapp">
            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="currentColor" style="margin-right: 8px;">
              <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413Z"/>
            </svg>
            Enviar WhatsApp
          </a>
          <a href="tel:+543413013417" class="btn btn-outline">Llamar ahora</a>
        </div>
      </div>
      
      <div class="map-placeholder">
        <div class="map-box">
          <span class="map-icon">🗺️</span>
          <p>Catamarca 1991, Rosario</p>
          <a href="https://maps.google.com/?q=Catamarca+1991+Rosario" target="_blank" class="btn btn-sm btn-primary">Ver en Google Maps</a>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.location-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--spacing-lg);
  align-items: center;
}

.contact-desc {
  font-size: 1.1rem;
  color: var(--color-text-light);
  margin-bottom: var(--spacing-md);
}

.contact-details {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-md);
  margin-bottom: var(--spacing-lg);
}

.detail-item {
  display: flex;
  gap: var(--spacing-sm);
}

.detail-item .icon {
  font-size: 1.5rem;
}

.detail-item h3 {
  font-size: 1.1rem;
  margin-bottom: 0.2rem;
}

.detail-item p {
  color: var(--color-text-light);
}

.contact-actions {
  display: flex;
  gap: var(--spacing-sm);
  flex-wrap: wrap;
}

.map-placeholder {
  height: 400px;
  background-color: var(--color-secondary);
  border-radius: var(--radius-lg);
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  overflow: hidden;
}

.map-box {
  text-align: center;
  z-index: 10;
  background: white;
  padding: var(--spacing-md);
  border-radius: var(--radius-md);
  box-shadow: 0 10px 20px rgba(0,0,0,0.1);
}

.map-icon {
  font-size: 3rem;
  margin-bottom: var(--spacing-sm);
  display: block;
}

.map-box p {
  font-weight: 600;
  margin-bottom: var(--spacing-sm);
}

@media (max-width: 992px) {
  .location-grid {
    grid-template-columns: 1fr;
  }
}
</style>
