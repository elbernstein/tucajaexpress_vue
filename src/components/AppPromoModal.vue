<template>
  <Transition name="promo-fade">
    <div
      v-if="isVisible"
      class="app-promo-backdrop"
      role="dialog"
      aria-modal="true"
      aria-labelledby="app-promo-title"
      @click.self="closeModal"
    >
      <div class="app-promo-modal">
        <!-- Botón cerrar -->
        <button
          type="button"
          class="promo-close-btn"
          @click="closeModal"
          aria-label="Cerrar anuncio de la aplicación"
        >
          <i class="fas fa-times"></i>
        </button>

        <!-- Columna izquierda: Arte promocional -->
        <div class="promo-visual">
          <span class="promo-pill">
            <i class="fas fa-mobile-alt"></i> ¡Ya disponible en iOS!
          </span>

          <img
            src="/images/app-promo.jpg"
            alt="Aplicación móvil Tu Caja Express en iPhone"
            class="promo-hero-img"
            @error="handleHeroImgError"
          />

          <div class="promo-highlights">
            <span><i class="fas fa-map-marked-alt"></i> Rastreo en vivo</span>
            <span><i class="fas fa-bolt"></i> Envíos más rápidos</span>
            <span><i class="fas fa-bell"></i> Notificaciones</span>
          </div>
        </div>

        <!-- Columna derecha: Logo, mensaje, QR y botón App Store -->
        <div class="promo-content">
          <div class="promo-brand">
            <img
              src="/images/logo-light.png"
              alt="Tu Caja Express"
              class="promo-logo"
            />
          </div>

          <h2 id="app-promo-title" class="promo-title">
            Descarga nuestra <span class="text-accent">App Oficial</span>
          </h2>

          <p class="promo-subtitle">
            Lleva el control de tus envíos puerta a puerta en la palma de tu mano. Rastrea tus cajas en tiempo real, cotiza al instante y recibe alertas de entrega.
          </p>

          <!-- Caja del Código QR -->
          <div class="qr-card">
            <div class="qr-frame">
              <img
                src="/images/qr-app-ios.svg"
                alt="Código QR para descargar Tu Caja Express en App Store"
                class="qr-image"
              />
            </div>
            <div class="qr-instructions">
              <p class="qr-heading">
                <i class="fas fa-qrcode"></i> Escanea el código QR
              </p>
              <p class="qr-subtext">
                Apunta con la cámara de tu iPhone para ir directo a la descarga gratuita.
              </p>
            </div>
          </div>

          <!-- Botón oficial App Store -->
          <div class="promo-actions">
            <a
              :href="APP_STORE_URL"
              target="_blank"
              rel="noopener noreferrer"
              class="btn-app-store"
              @click="closeModal"
            >
              <i class="fab fa-apple apple-icon"></i>
              <span class="btn-store-text">
                <small>Descárgalo en el</small>
                <strong>App Store</strong>
              </span>
              <i class="fas fa-arrow-right arrow-icon"></i>
            </a>

            <button type="button" class="btn-dismiss" @click="closeModal">
              Ahora no, continuar en la web
            </button>
          </div>
        </div>
      </div>
    </div>
  </Transition>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const APP_STORE_URL = 'https://apps.apple.com/co/app/tu-caja-express/id6744564894'
const STORAGE_KEY = 'tce_app_promo_dismissed'

const isVisible = ref(false)
let openTimer = null

const openModal = () => {
  isVisible.value = true
  document.body.style.overflow = 'hidden'
}

const closeModal = () => {
  isVisible.value = false
  document.body.style.overflow = ''
  try {
    sessionStorage.setItem(STORAGE_KEY, '1')
  } catch {
    // Ignorar si sessionStorage no está disponible
  }
}

const handleHeroImgError = (e) => {
  e.target.style.display = 'none'
}

const handleKeydown = (e) => {
  if (e.key === 'Escape' && isVisible.value) {
    closeModal()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
  let alreadySeen = false
  try {
    alreadySeen = sessionStorage.getItem(STORAGE_KEY) === '1'
  } catch {
    alreadySeen = false
  }

  if (!alreadySeen) {
    openTimer = setTimeout(() => {
      openModal()
    }, 1200)
  }
})

onUnmounted(() => {
  if (openTimer) clearTimeout(openTimer)
  window.removeEventListener('keydown', handleKeydown)
  document.body.style.overflow = ''
})

defineExpose({ openModal, closeModal })
</script>

<style scoped>
.app-promo-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(15, 23, 42, 0.78);
  backdrop-filter: blur(6px);
  z-index: 10050;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  font-family: 'Poppins', sans-serif;
}

.app-promo-modal {
  position: relative;
  width: 100%;
  max-width: 860px;
  max-height: 92vh;
  overflow-y: auto;
  background: #ffffff;
  border-radius: 22px;
  box-shadow: 0 28px 70px rgba(0, 0, 0, 0.4);
  display: grid;
  grid-template-columns: 1fr 1.12fr;
  overflow: hidden;
  animation: modalPop 0.35s cubic-bezier(0.16, 1, 0.3, 1);
}

@keyframes modalPop {
  from {
    opacity: 0;
    transform: translateY(18px) scale(0.96);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

.promo-close-btn {
  position: absolute;
  top: 14px;
  right: 14px;
  z-index: 10;
  width: 38px;
  height: 38px;
  border-radius: 50%;
  border: none;
  background: rgba(15, 23, 42, 0.08);
  color: #334155;
  font-size: 1.05rem;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.2s, color 0.2s, transform 0.2s;
}

.promo-close-btn:hover {
  background: #dc2626;
  color: #ffffff;
  transform: rotate(90deg);
}

/* Columna Visual */
.promo-visual {
  position: relative;
  background: linear-gradient(155deg, #111827 0%, #7f1d1d 55%, #dc2626 100%);
  padding: 28px 24px 24px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  overflow: hidden;
}

.promo-pill {
  align-self: flex-start;
  display: inline-flex;
  align-items: center;
  gap: 7px;
  background: rgba(255, 255, 255, 0.16);
  backdrop-filter: blur(6px);
  border: 1px solid rgba(255, 255, 255, 0.28);
  color: #ffffff;
  padding: 6px 14px;
  border-radius: 999px;
  font-size: 0.78rem;
  font-weight: 600;
  letter-spacing: 0.3px;
}

.promo-hero-img {
  width: 100%;
  max-width: 310px;
  aspect-ratio: 1 / 1;
  object-fit: cover;
  border-radius: 16px;
  box-shadow: 0 18px 40px rgba(0, 0, 0, 0.38);
  border: 2px solid rgba(255, 255, 255, 0.18);
}

.promo-highlights {
  width: 100%;
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 8px;
}

.promo-highlights span {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  background: rgba(15, 23, 42, 0.45);
  border: 1px solid rgba(255, 255, 255, 0.16);
  color: #f8fafc;
  padding: 5px 10px;
  border-radius: 999px;
  font-size: 0.75rem;
  font-weight: 500;
}

.promo-highlights i {
  color: #fca5a5;
}

/* Columna Contenido */
.promo-content {
  padding: 32px 32px 26px;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.promo-brand {
  margin-bottom: 12px;
}

.promo-logo {
  height: 44px;
  width: auto;
  object-fit: contain;
  display: block;
}

.promo-title {
  font-size: 1.65rem;
  font-weight: 700;
  color: #0f172a;
  line-height: 1.25;
  margin: 0 0 10px;
}

.text-accent {
  color: #dc2626;
}

.promo-subtitle {
  font-size: 0.93rem;
  line-height: 1.6;
  color: #475569;
  margin: 0 0 20px;
}

/* Tarjeta QR */
.qr-card {
  display: flex;
  align-items: center;
  gap: 16px;
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  border-radius: 14px;
  padding: 14px;
  margin-bottom: 22px;
}

.qr-frame {
  flex-shrink: 0;
  width: 112px;
  height: 112px;
  background: #ffffff;
  border-radius: 12px;
  padding: 8px;
  border: 2px solid #dc2626;
  box-shadow: 0 4px 14px rgba(220, 38, 38, 0.12);
  display: flex;
  align-items: center;
  justify-content: center;
}

.qr-image {
  width: 100%;
  height: 100%;
  display: block;
}

.qr-heading {
  font-size: 0.95rem;
  font-weight: 700;
  color: #0f172a;
  margin: 0 0 4px;
  display: flex;
  align-items: center;
  gap: 6px;
}

.qr-heading i {
  color: #dc2626;
}

.qr-subtext {
  font-size: 0.82rem;
  line-height: 1.45;
  color: #64748b;
  margin: 0;
}

/* Botones */
.promo-actions {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.btn-app-store {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 14px;
  background: linear-gradient(135deg, #0f172a, #1e293b);
  color: #ffffff;
  text-decoration: none;
  padding: 13px 22px;
  border-radius: 12px;
  box-shadow: 0 8px 22px rgba(15, 23, 42, 0.25);
  transition: transform 0.2s ease, box-shadow 0.2s ease, background 0.2s ease;
}

.btn-app-store:hover {
  transform: translateY(-2px);
  box-shadow: 0 12px 26px rgba(220, 38, 38, 0.32);
  background: linear-gradient(135deg, #b91c1c, #dc2626);
  color: #ffffff;
}

.apple-icon {
  font-size: 1.9rem;
  line-height: 1;
}

.btn-store-text {
  display: flex;
  flex-direction: column;
  text-align: left;
  line-height: 1.15;
}

.btn-store-text small {
  font-size: 0.72rem;
  font-weight: 400;
  opacity: 0.9;
}

.btn-store-text strong {
  font-size: 1.15rem;
  font-weight: 700;
}

.arrow-icon {
  margin-left: auto;
  font-size: 0.95rem;
  opacity: 0.85;
}

.btn-dismiss {
  background: transparent;
  border: none;
  color: #64748b;
  font-size: 0.86rem;
  font-weight: 500;
  font-family: inherit;
  padding: 6px;
  cursor: pointer;
  transition: color 0.2s;
}

.btn-dismiss:hover {
  color: #0f172a;
  text-decoration: underline;
}

/* Transición */
.promo-fade-enter-active,
.promo-fade-leave-active {
  transition: opacity 0.25s ease;
}

.promo-fade-enter-from,
.promo-fade-leave-to {
  opacity: 0;
}

/* Responsivo */
@media (max-width: 768px) {
  .app-promo-modal {
    grid-template-columns: 1fr;
    max-width: 440px;
    overflow-y: auto;
  }

  .promo-close-btn {
    background: rgba(15, 23, 42, 0.7);
    color: #ffffff;
  }

  .promo-visual {
    padding: 20px 18px 18px;
  }

  .promo-hero-img {
    max-width: 200px;
  }

  .promo-content {
    padding: 22px 20px 20px;
  }

  .promo-title {
    font-size: 1.38rem;
  }

  .qr-card {
    padding: 12px;
    gap: 12px;
  }

  .qr-frame {
    width: 92px;
    height: 92px;
  }
}
</style>
