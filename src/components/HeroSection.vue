<template>
  <section class="hero">
    <div class="container hero-grid">
      <div class="hero-content">
        <div class="eyebrow">
          <span class="dot"></span> 
          Geleceğin Mucitleri Burada Yetişiyor
        </div>
        <h1>Hayal et, <span class="accent">tasarla</span>, kodla, üret.</h1>
        <p class="subtitle">
          6–17 yaş arası öğrenciler için proje tabanlı, uygulamalı ve eğlenceli 
          <strong>robotik kodlama</strong> ve <strong>STEAM</strong> atölyeleri. 
          Gerçek dünya problemlerine gerçek çözümler.
        </p>
        <div class="hero-actions">
          <a class="cta-btn" href="#programlar">Programları İncele</a>
          <a class="btn" href="#etkinlikler">Atölyelere Katıl</a>
          <a class="btn mobile-hide" href="#tanitim">Tanıtım Sunumunu İndir</a>
        </div>
      </div>
      <div class="hero-art" aria-label="Vitrin görseli">
        <div class="chipwall" aria-hidden>
          <div v-for="i in 36" :key="i" class="chip"></div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
</script>

<style scoped>
.hero {
  padding: 80px 0 40px;
}

.hero-grid {
  display: grid;
  grid-template-columns: 1.2fr 0.8fr;
  gap: 40px;
  align-items: center;
}

.hero-content {
  animation: fadeInUp 0.6s ease-out;
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.eyebrow {
  display: inline-flex;
  gap: 8px;
  align-items: center;
  padding: 6px 12px;
  border: 1px solid rgba(255,255,255,.1);
  border-radius: 999px;
  color: #cbd5e1;
  font-size: 0.85rem;
  margin-bottom: 14px;
}

.eyebrow .dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--brand-2);
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0%, 100% {
    opacity: 1;
  }
  50% {
    opacity: 0.5;
  }
}

h1 {
  font-size: clamp(2rem, 1.2rem + 3.2vw, 3.2rem);
  line-height: 1.1;
  margin: 14px 0;
}

.accent {
  color: var(--brand-2);
}

.subtitle {
  font-size: 1.125rem;
  color: #cbd5e1;
  max-width: 52ch;
  line-height: 1.6;
}

.hero-actions {
  display: flex;
  gap: 14px;
  margin-top: 22px;
  flex-wrap: wrap;
}

.cta-btn {
  display: inline-flex;
  gap: 10px;
  align-items: center;
  font-weight: 700;
  border-radius: 12px;
  padding: 12px 20px;
  background: linear-gradient(135deg, var(--brand-1), #3b82f6);
  color: #fff;
  box-shadow: 0 8px 20px rgba(59,130,246,.35);
  transition: transform 0.2s;
}

.cta-btn:hover {
  transform: translateY(-2px);
}

.btn {
  display: inline-flex;
  gap: 10px;
  align-items: center;
  font-weight: 700;
  border-radius: 12px;
  padding: 12px 16px;
  border: 1px solid rgba(255,255,255,.12);
  color: #e5e7eb;
  background: rgba(255,255,255,.02);
  transition: all 0.2s;
}

.btn:hover {
  background: rgba(255,255,255,.06);
}

.hero-art {
  position: relative;
  padding: 24px;
  background: linear-gradient(180deg, rgba(37,99,235,.08), rgba(255,255,255,.02));
  border: 1px solid rgba(255,255,255,.06);
  border-radius: var(--radius-xl);
  box-shadow: var(--shadow);
  animation: fadeIn 0.8s ease-out 0.2s both;
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

.chipwall {
  display: grid;
  grid-template-columns: repeat(6, 1fr);
  gap: 8px;
}

.chip {
  height: 56px;
  border-radius: 14px;
  background: linear-gradient(180deg, #0e1a34, #0b132a);
  border: 1px solid rgba(255,255,255,.06);
  position: relative;
}

.chip:before {
  content: "";
  position: absolute;
  inset: 0;
  border-radius: inherit;
  background: radial-gradient(200px 80px at 30% -10%, rgba(37,99,235,.35), transparent),
              radial-gradient(200px 80px at 80% 130%, rgba(16,185,129,.35), transparent);
}

@media (max-width: 1024px) {
  .hero-grid {
    grid-template-columns: 1fr;
  }

  .hero {
    padding: 60px 0 40px;
  }

  .hero-art {
    max-width: 500px;
    margin: 0 auto;
  }
}

@media (max-width: 640px) {
  .hero {
    padding: 40px 0 30px;
  }

  .chipwall {
    grid-template-columns: repeat(4, 1fr);
  }

  .chip {
    height: 48px;
  }

  .mobile-hide {
    display: none;
  }

  .subtitle {
    font-size: 1rem;
  }
}
</style>
