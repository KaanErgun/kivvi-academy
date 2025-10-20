<template>
  <section id="etkinlikler" class="section section-alt">
    <div class="container">
      <div class="section-head">
        <h2>Atölye ve Etkinlikler</h2>
        <p>
          Haftalık kulüpler, yoğunlaştırılmış kamplar ve turnuva hazırlıkları ile 
          sürekli öğrenme kültürü.
        </p>
      </div>
      <div class="grid cols-2">
        <div class="card timeline">
          <div v-for="event in timelineEvents" :key="event.title" class="titem">
            <span class="tbadge">{{ event.schedule }}</span>
            <h3>{{ event.title }}</h3>
            <p class="muted">{{ event.description }}</p>
          </div>
        </div>
        <div class="card">
          <h3>Maker Günleri & 3D Tasarım</h3>
          <p class="muted">
            3D baskı, lazer kesim ve hızlı prototipleme ile ürünleştirme deneyimi.
          </p>
          <div class="tagrow">
            <span v-for="tool in makerTools" :key="tool" class="pill">{{ tool }}</span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const timelineEvents = [
  {
    schedule: 'Her Cumartesi',
    title: 'Robotik Kulübü',
    description: 'Düzenli buluşmalarla proje geliştirme, sunum ve geri bildirim.'
  },
  {
    schedule: 'Yaz Dönemi',
    title: 'Yoğun Yaz Kampı',
    description: '2 haftalık sprint ile başlangıçtan prototipe.'
  },
  {
    schedule: 'Sezonluk',
    title: 'Turnuva Hazırlıkları',
    description: 'FIRST LEGO League, Teknofest ve Robofest için mentörlük.'
  }
]

const makerTools = ['Fusion 360', 'Tinkercad', 'FDM', 'PLA/ABS']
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

.grid.cols-2 {
  grid-template-columns: repeat(2, 1fr);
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

.timeline {
  border-left: 2px dashed rgba(255,255,255,.12);
  padding-left: 18px;
}

.titem {
  margin: 0 0 24px 0;
}

.titem:last-child {
  margin-bottom: 0;
}

.tbadge {
  display: inline-block;
  background: rgba(37,99,235,.15);
  border: 1px solid rgba(37,99,235,.35);
  padding: 4px 10px;
  border-radius: 8px;
  color: #cbd5e1;
  font-size: 0.8rem;
  font-weight: 600;
  margin-bottom: 8px;
}

.titem h3 {
  margin: 8px 0 6px;
  font-size: 1.2rem;
  color: #fff;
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
  .grid.cols-2 {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 640px) {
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
