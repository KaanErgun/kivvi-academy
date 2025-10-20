<template>
  <section id="basarilar" class="section">
    <div class="container">
      <div class="section-head">
        <h2>Başarılar & Referanslar</h2>
        <p>
          Yarışma dereceleri, iş birlikleri ve öğrenci projeleri ile somut başarı hikâyeleri.
        </p>
      </div>
      <div class="grid cols-3">
        <article v-for="achievement in achievements" :key="achievement.title" class="card">
          <h3>{{ achievement.title }}</h3>
          <p class="muted">{{ achievement.description }}</p>
        </article>
      </div>
    </div>
  </section>
</template>

<script setup>
const achievements = [
  {
    title: 'Yarışma Dereceleri',
    description: 'Bölgesel ve ulusal turnuvalarda alınan ödüller.'
  },
  {
    title: 'İş Birlikleri',
    description: 'Okullar, belediyeler ve teknoloji şirketleri ile ortak projeler.'
  },
  {
    title: 'Öğrenci Portföyleri',
    description: 'GitHub ve sunum dosyaları ile dokümante edilen çalışmalar.'
  }
]
</script>

<style scoped>
.section {
  padding: 68px 0;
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
