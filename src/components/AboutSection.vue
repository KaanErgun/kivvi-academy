<template>
  <section id="hakkimizda" class="section">
    <div class="container">
      <div class="section-head">
        <h2>Hakkımızda & Yaklaşım</h2>
        <p>
          Deneyim temelli, proje odaklı ve oyunlaştırılmış derslerle öğrencilerimizin 
          merakını canlı tutuyor; takım çalışması, eleştirel düşünme ve yaratıcı üretimi 
          merkeze alıyoruz.
        </p>
      </div>
      <div class="grid cols-3">
        <article v-for="item in items" :key="item.title" class="card">
          <span class="pill">{{ item.badge }}</span>
          <h3>{{ item.title }}</h3>
          <p class="muted">{{ item.description }}</p>
        </article>
      </div>
    </div>
  </section>
</template>

<script setup>
const items = [
  {
    badge: 'Vizyon',
    title: '21. Yüzyıl Becerileri',
    description: 'Problem çözme, iş birliği, iletişim ve dijital üretim becerilerini günlük pratiklerle pekiştiriyoruz.'
  },
  {
    badge: 'Eğitmen',
    title: 'Mühendis + Mentör',
    description: 'Alan uzmanı eğitmenler, öğrencileri hem teknik hem de proje yönetimi açısından yönlendirir.'
  },
  {
    badge: 'Yöntem',
    title: 'Proje Tabanlı Öğrenme',
    description: 'Gerçek dünya problemlerinden yola çıkan modüller ile ölçülebilir çıktılar üretiyoruz.'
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
