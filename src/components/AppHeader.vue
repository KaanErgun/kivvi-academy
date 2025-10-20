<template>
  <header class="app-header">
    <div class="container nav">
      <a href="#" class="brand" aria-label="Kurumsal ana sayfa">
        <span class="logo" aria-hidden></span>
        <span>STEAM & Robotik Akademi</span>
      </a>
      <nav class="menu" :class="{ 'menu-open': mobileMenuOpen }" aria-label="Ana menü">
        <a href="#hakkimizda" @click="closeMobileMenu">Hakkımızda</a>
        <a href="#steam" @click="closeMobileMenu">STEAM</a>
        <a href="#programlar" @click="closeMobileMenu">Programlar</a>
        <a href="#etkinlikler" @click="closeMobileMenu">Etkinlikler</a>
        <a href="#basarilar" @click="closeMobileMenu">Başarılar</a>
        <a href="#iletisim" class="cta-btn" @click="closeMobileMenu">İletişim</a>
      </nav>
      <button class="mobile-menu-toggle" @click="toggleMobileMenu" aria-label="Menü">
        <svg v-if="!mobileMenuOpen" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <line x1="3" y1="12" x2="21" y2="12"></line>
          <line x1="3" y1="6" x2="21" y2="6"></line>
          <line x1="3" y1="18" x2="21" y2="18"></line>
        </svg>
        <svg v-else width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <line x1="18" y1="6" x2="6" y2="18"></line>
          <line x1="6" y1="6" x2="18" y2="18"></line>
        </svg>
      </button>
    </div>
  </header>
</template>

<script setup>
import { ref } from 'vue'

const mobileMenuOpen = ref(false)

const toggleMobileMenu = () => {
  mobileMenuOpen.value = !mobileMenuOpen.value
}

const closeMobileMenu = () => {
  mobileMenuOpen.value = false
}
</script>

<style scoped>
.app-header {
  position: sticky;
  top: 0;
  z-index: 50;
  backdrop-filter: saturate(1.2) blur(8px);
  background: linear-gradient(180deg, rgba(11,18,32,.8), rgba(11,18,32,.4));
  border-bottom: 1px solid rgba(255,255,255,.06);
}

.nav {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 72px;
}

.brand {
  display: flex;
  align-items: center;
  gap: 12px;
  font-weight: 800;
  letter-spacing: 0.3px;
  z-index: 51;
}

.brand .logo {
  width: 36px;
  height: 36px;
  border-radius: 10px;
  background: conic-gradient(from 210deg, var(--brand-1), var(--brand-2), var(--brand-3));
  box-shadow: 0 6px 16px rgba(37,99,235,.35);
}

.brand span {
  font-size: 1.05rem;
  color: #e5e7eb;
}

.menu {
  display: flex;
  gap: 22px;
  align-items: center;
}

.menu a {
  padding: 8px 12px;
  border-radius: 10px;
  color: #d1d5db;
  transition: all 0.2s;
}

.menu a:hover {
  background: rgba(255,255,255,.06);
  color: #fff;
}

.cta-btn {
  background: linear-gradient(135deg, var(--brand-1), #3b82f6);
  color: #fff;
  padding: 10px 16px;
  border: none;
  border-radius: 12px;
  font-weight: 700;
  box-shadow: 0 8px 20px rgba(59,130,246,.35);
  transition: transform 0.2s;
}

.cta-btn:hover {
  transform: translateY(-1px);
}

.mobile-menu-toggle {
  display: none;
  background: none;
  border: none;
  color: #fff;
  cursor: pointer;
  padding: 8px;
  z-index: 51;
}

@media (max-width: 768px) {
  .mobile-menu-toggle {
    display: block;
  }

  .menu {
    position: fixed;
    top: 0;
    right: -100%;
    height: 100vh;
    width: 250px;
    background: var(--bg-2);
    flex-direction: column;
    justify-content: center;
    gap: 24px;
    transition: right 0.3s ease-in-out;
    border-left: 1px solid rgba(255,255,255,.06);
  }

  .menu.menu-open {
    right: 0;
  }

  .menu a {
    width: 100%;
    text-align: center;
    padding: 12px 24px;
  }
}
</style>
