<template>
  <section id="programlar" class="section">
    <div class="container">
      <div class="section-head">
        <h2>Robotik Kodlama Programları</h2>
        <p>
          Yaş ve seviyeye uygun, modüler içerikler: Scratch'ten Python'a; 
          LEGO'dan gerçek donanıma geçiş.
        </p>
      </div>
      <div class="grid cols-3">
        <article v-for="program in programs" :key="program.title" class="card">
          <span class="pill">{{ program.age }}</span>
          <h3>{{ program.title }}</h3>
          <p class="muted">{{ program.description }}</p>
          <div class="divider"></div>
          <ul class="muted">
            <li v-for="item in program.highlights" :key="item">{{ item }}</li>
          </ul>
        </article>
      </div>
    </div>
  </section>
</template>

<script setup>
const programs = [
  {
    age: '7–10 Yaş',
    title: 'Scratch & LEGO Education',
    description: 'Blok tabanlı kodlama ile sensörleri ve motorları tanıtan giriş seviyesi atölyeler.',
    highlights: [
      'Çizgi izleyen mini robot',
      'Işık & ses ile etkileşim'
    ]
  },
  {
    age: '10–13 Yaş',
    title: 'Arduino & Python',
    description: 'Temel elektronik, devre okuryazarlığı ve sensör verilerinin işlenmesi.',
    highlights: [
      'Engelden kaçan araç',
      'Akıllı sera sistemi'
    ]
  },
  {
    age: '13–17 Yaş',
    title: 'Raspberry Pi & Yapay Zekâ',
    description: 'Python ile görüntü işleme, IoT ve proje yönetimi.',
    highlights: [
      'Oyun kodlama atölyesi',
      'Edge AI mini projeler'
    ]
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
  background: rgba(37,99,235,.15);
}

.card h3 {
  margin: 16px 0 8px;
  font-size: 1.25rem;
  color: #fff;
}

.muted {
  color: #cbd5e1;
  line-height: 1.6;
}

.divider {
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(255,255,255,.12), transparent);
  margin: 16px 0;
}

ul {
  margin: 0;
  padding-left: 20px;
}

ul li {
  margin: 8px 0;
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
