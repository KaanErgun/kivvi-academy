<template>
  <footer class="app-footer">
    <div class="container footer-content">
      <div class="brand">
        <span class="logo"></span>
        <span>STEAM & Robotik Akademi</span>
      </div>
      <div class="muted">
        © {{ currentYear }} Tüm hakları saklıdır.
      </div>
    </div>
  </footer>
</template>

<script setup>
import { computed } from 'vue'

const currentYear = computed(() => new Date().getFullYear())
</script>

<style scoped>
.app-footer {
  padding: 34px 0;
  color: #cbd5e1;
  border-top: 1px solid rgba(255,255,255,.06);
  background: rgba(0,0,0,.2);
}

.footer-content {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  flex-wrap: wrap;
}

.brand {
  display: flex;
  align-items: center;
  gap: 12px;
  font-weight: 800;
  letter-spacing: 0.3px;
}

.brand .logo {
  width: 32px;
  height: 32px;
  border-radius: 8px;
  background: conic-gradient(from 210deg, var(--brand-1), var(--brand-2), var(--brand-3));
  box-shadow: 0 4px 12px rgba(37,99,235,.25);
}

.brand span {
  font-size: 1rem;
  color: #e5e7eb;
}

.muted {
  color: #cbd5e1;
}

@media (max-width: 640px) {
  .footer-content {
    flex-direction: column;
    text-align: center;
  }
}
</style>
