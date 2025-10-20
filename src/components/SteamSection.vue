<template>
  <section id="steam" class="section section-alt">
    <div class="container">
      <div class="section-head">
        <h2>STEAM Felsefesi</h2>
        <p>
          Bilim, Teknoloji, Mühendislik, Sanat ve Matematiği entegre ederek 
          disiplinlerarası bir üretim kültürü kazandırıyoruz.
        </p>
      </div>
      <div class="grid cols-3">
        <article v-for="item in steamAreas" :key="item.title" class="card">
          <h3>{{ item.title }}</h3>
          <p class="muted">{{ item.description }}</p>
          <div class="tagrow">
            <span v-for="tag in item.tags" :key="tag" class="pill">{{ tag }}</span>
          </div>
        </article>
      </div>
    </div>
  </section>
</template>

<script setup>
const steamAreas = [
  {
    title: 'Bilim & Teknoloji',
    description: 'Sensörler, veri toplama, yapay zekâ ve otomasyon temelleri.',
    tags: ['Micro:bit', 'Raspberry Pi', 'Arduino']
  },
  {
    title: 'Mühendislik',
    description: 'Sistem tasarımı, prototipleme, test ve iterasyon döngüleri.',
    tags: ['Elektronik', 'Mekanik', '3D Baskı']
  },
  {
    title: 'Sanat & Matematik',
    description: 'Tasarım odaklı düşünme, görsel iletişim ve uygulamalı matematik.',
    tags: ['Tasarım', 'Geometri', 'Oyunlaştırma']
  }
]
</script>

<style scoped>
.section {
  padding: 68px 0;
}

.section-alt {
  background: var(--bg-2);
}

.section-head {
  margin-bottom: 28px;
}

.section-head h2 {
  font-size: 1.8rem;
  margin: 0 0 12px 0;
}

.section-head p {
  color: #cbd5e1;
  max-width: 70ch;
  font-size: 1.05rem;
  line-height: 1.7;
}

.grid {
  display: grid;
  gap: 18px;
}

.grid.cols-3 {
  grid-template-columns: repeat(3, 1fr);
}

.card {
  background: linear-gradient(180deg, #0b132a, #0a162c);
  border: 1px solid rgba(255,255,255,.06);
  border-radius: 18px;
  padding: 24px;
  box-shadow: var(--shadow);
  transition: transform 0.2s, box-shadow 0.2s;
}

.card:hover {
  transform: translateY(-4px);
  box-shadow: 0 15px 40px rgba(2, 6, 23, 0.45);
}

.card h3 {
  margin: 0 0 12px;
  font-size: 1.25rem;
  color: #fff;
}

.muted {
  color: #cbd5e1;
  line-height: 1.6;
  margin-bottom: 16px;
}

.tagrow {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 16px;
}

.pill {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 6px 12px;
  border-radius: 999px;
  border: 1px solid rgba(255,255,255,.12);
  color: #cbd5e1;
  font-size: 0.85rem;
  font-weight: 600;
  background: rgba(255,255,255,.03);
}

@media (max-width: 1024px) {
  .grid.cols-3 {
    grid-template-columns: 1fr 1fr;
  }
}

@media (max-width: 640px) {
  .grid.cols-3 {
    grid-template-columns: 1fr;
  }

  .section {
    padding: 48px 0;
  }

  .section-head h2 {
    font-size: 1.5rem;
  }

  .section-head p {
    font-size: 0.95rem;
  }
}
</style>
