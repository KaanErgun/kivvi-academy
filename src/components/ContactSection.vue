<template>
  <section id="iletisim" class="section section-alt">
    <div class="container">
      <div class="section-head">
        <h2>Veliler İçin</h2>
        <p>
          Çocuğunuz teknolojiyi sadece tüketmesin; üreterek öğrensin. 
          Odak: merak, sabır, takım ruhu ve sonuç odaklılık.
        </p>
      </div>
      <div class="cta">
        <div class="cta-content">
          <h3>Sorularınız mı var? Deneme dersi planlayın.</h3>
          <p class="muted">
            Eğitim danışmanımızla 15 dakikalık çevrim içi görüşme ayarlayın. 
            Programlar, yaş grupları ve takvim hakkında bilgi alın.
          </p>
          <div class="hero-actions">
            <a class="cta-btn" href="#" aria-label="Deneme dersi planla">
              Deneme Dersi Planla
            </a>
            <a class="btn" href="mailto:info@steam-robotik.example" aria-label="E-posta ile iletişim">
              📧 E-posta
            </a>
            <a class="btn" href="tel:+90-000-000-00-00" aria-label="Telefonla iletişim">
              📞 Telefon
            </a>
          </div>
        </div>
        <div class="qr-wrapper">
          <div class="qr" aria-label="QR kod placeholder">
            <svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg" aria-hidden>
              <rect x="0" y="0" width="100" height="100" fill="none" stroke="currentColor" stroke-width="4"/>
              <rect x="8" y="8" width="24" height="24" fill="currentColor"/>
              <rect x="68" y="8" width="24" height="24" fill="currentColor"/>
              <rect x="8" y="68" width="24" height="24" fill="currentColor"/>
              <rect x="36" y="36" width="8" height="8" fill="currentColor"/>
              <rect x="52" y="36" width="8" height="8" fill="currentColor"/>
              <rect x="36" y="52" width="8" height="8" fill="currentColor"/>
              <rect x="52" y="52" width="8" height="8" fill="currentColor"/>
            </svg>
          </div>
          <div class="qr-text muted">
            <small>
              QR kodu kurumunuzun WhatsApp hattına, başvuru formuna veya 
              YouTube tanıtım videosuna yönlendirebilirsiniz.
            </small>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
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

.cta {
  display: grid;
  grid-template-columns: 1.2fr 0.8fr;
  gap: 24px;
  align-items: center;
  background: linear-gradient(180deg, rgba(59,130,246,.1), rgba(16,185,129,.08));
  border: 1px solid rgba(255,255,255,.08);
  padding: 32px;
  border-radius: var(--radius-xl);
  box-shadow: var(--shadow);
}

.cta-content h3 {
  margin: 0 0 12px;
  font-size: 1.5rem;
  color: #fff;
}

.muted {
  color: #cbd5e1;
  line-height: 1.6;
}

.hero-actions {
  display: flex;
  gap: 12px;
  margin-top: 20px;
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

.qr-wrapper {
  display: flex;
  gap: 16px;
  align-items: center;
  justify-content: center;
  flex-direction: column;
}

.qr {
  width: 160px;
  height: 160px;
  border-radius: 16px;
  background: linear-gradient(45deg, rgba(255,255,255,.08), rgba(255,255,255,.02));
  border: 1px solid rgba(255,255,255,.12);
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: var(--shadow);
  flex-shrink: 0;
}

.qr svg {
  width: 120px;
  height: 120px;
  opacity: 0.9;
}

.qr-text {
  max-width: 30ch;
  text-align: center;
}

@media (max-width: 1024px) {
  .cta {
    grid-template-columns: 1fr;
  }

  .qr-wrapper {
    flex-direction: row;
    justify-content: flex-start;
  }

  .qr-text {
    text-align: left;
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

  .cta {
    padding: 24px;
  }

  .cta-content h3 {
    font-size: 1.25rem;
  }

  .qr-wrapper {
    flex-direction: column;
  }

  .qr {
    width: 140px;
    height: 140px;
  }

  .qr svg {
    width: 100px;
    height: 100px;
  }

  .qr-text {
    text-align: center;
  }
}
</style>
