# 🤖 Kivvi Academy - STEAM & Robotik Kodlama

Modern bir Vue.js 3 ile geliştirilmiş, STEAM tabanlı robotik kodlama eğitim kurumu tanıtım web sitesi.

![Vue.js](https://img.shields.io/badge/Vue.js-3.5-4FC08D?logo=vue.js)
![Vite](https://img.shields.io/badge/Vite-7.1-646CFF?logo=vite)
![License](https://img.shields.io/badge/license-MIT-blue.svg)

## ✨ Özellikler

- ⚡️ **Vue 3 Composition API** - Modern ve performanslı Vue.js yapısı
- 🚀 **Vite** - Hızlı geliştirme ve build süreçleri (rolldown-vite)
- 📱 **Mobile-First Tasarım** - Tüm cihazlarda mükemmel görünüm
- 🎨 **Responsive Layout** - Mobil, tablet ve desktop uyumlu
- 🧩 **Component Tabanlı Mimari** - Yeniden kullanılabilir ve bakımı kolay yapı
- ✨ **Smooth Animations** - Hover efektleri ve sayfa geçişleri
- 🎯 **SEO Optimized** - Arama motorları için optimize edilmiş
- 💾 **Lightweight** - Minified: JS 27KB, CSS 3KB (gzip)

## 🚀 Hızlı Başlangıç

```bash
# Bağımlılıkları yükle
npm install

# Development server'ı başlat (http://localhost:5173)
npm run dev

# Production build oluştur
npm run build

# Production preview
npm run preview
```

## 📁 Proje Yapısı

```
kivvi-academy/
├── src/
│   ├── components/
│   │   ├── AppHeader.vue          # Sticky navigasyon + mobil menü
│   │   ├── HeroSection.vue        # Ana hero bölümü
│   │   ├── AboutSection.vue       # Hakkımızda kartları
│   │   ├── SteamSection.vue       # STEAM felsefesi
│   │   ├── ProgramsSection.vue    # Robotik programları
│   │   ├── EventsSection.vue      # Etkinlikler timeline
│   │   ├── AchievementsSection.vue # Başarılar
│   │   ├── ContactSection.vue     # İletişim ve CTA
│   │   └── AppFooter.vue          # Footer
│   ├── App.vue                    # Ana uygulama komponenti
│   ├── main.js                    # Uygulama giriş noktası
│   └── style.css                  # Global stiller ve CSS variables
├── public/                        # Statik dosyalar
├── dist/                          # Build çıktısı (production)
├── index.html                     # HTML şablonu
├── package.json                   # Proje bağımlılıkları
├── DEPLOYMENT.md                  # Deployment rehberi
└── README.md                      # Bu dosya
```

## 🎨 Özelleştirme

### Renk Teması Değiştirme

`src/style.css` dosyasındaki CSS değişkenlerini düzenleyin:

```css
:root {
  --brand-1: #2563eb;  /* Ana mavi */
  --brand-2: #f97316;  /* Turuncu vurgu */
  --brand-3: #10b981;  /* Yeşil vurgu */
  --bg-1: #0b1220;     /* Arka plan */
  /* ... diğer değişkenler */
}
```

### İçerik Güncelleme

Her bölüm kendi Vue component'inde yönetiliyor:

| Bölüm | Dosya | Açıklama |
|-------|-------|----------|
| **Header** | `AppHeader.vue` | Logo, menü, mobil hamburger |
| **Hero** | `HeroSection.vue` | Ana başlık, CTA butonları |
| **Hakkımızda** | `AboutSection.vue` | Vizyon, eğitmen, yöntem kartları |
| **STEAM** | `SteamSection.vue` | STEAM alanları ve etiketler |
| **Programlar** | `ProgramsSection.vue` | Yaş gruplarına göre programlar |
| **Etkinlikler** | `EventsSection.vue` | Timeline ve maker günleri |
| **Başarılar** | `AchievementsSection.vue` | Ödüller ve iş birlikleri |
| **İletişim** | `ContactSection.vue` | CTA, email, telefon, QR kod |
| **Footer** | `AppFooter.vue` | Copyright ve logo |

### Yeni Bölüm Eklemek

1. `src/components/` klasöründe yeni component oluştur
2. `src/App.vue` dosyasına import et ve ekle

```vue
<!-- YeniSection.vue -->
<template>
  <section id="yeni-bolum" class="section">
    <div class="container">
      <!-- İçerik -->
    </div>
  </section>
</template>
```

```javascript
// App.vue içinde
import YeniSection from './components/YeniSection.vue'
```

## 📱 Responsive Breakpoints

```css
/* Mobile */
@media (max-width: 640px) { ... }

/* Tablet */
@media (max-width: 1024px) { ... }

/* Desktop */
@media (min-width: 1025px) { ... }
```

## 🛠️ Kullanılan Teknolojiler

- [Vue 3](https://vuejs.org/) - Progressive JavaScript Framework
- [Vite](https://vitejs.dev/) - Next Generation Frontend Tooling
- [Vue Router](https://router.vuejs.org/) - Routing (gelecek özellik için hazır)
- [Pinia](https://pinia.vuejs.org/) - State Management (gelecek özellik için hazır)

## 🎯 Özellikler ve Animasyonlar

### Header
- ✅ Sticky navigation
- ✅ Mobilde hamburger menü
- ✅ Smooth scroll to section
- ✅ Backdrop blur efekti

### Hero
- ✅ Gradient background
- ✅ Animasyonlu chip wall
- ✅ Responsive typography (clamp)
- ✅ Pulse animasyonu

### Cards
- ✅ Hover lift efekti
- ✅ Gradient borders
- ✅ Shadow transitions
- ✅ Responsive grid

### Mobile Optimizations
- ✅ Touch-friendly buttons
- ✅ Hamburger menü animasyonu
- ✅ Tek sütun layout
- ✅ Optimize font boyutları

## 📊 Build Çıktısı

```
dist/
├── index.html                     0.60 kB (gzip: 0.39 kB)
├── assets/
│   ├── index-*.css               16.14 kB (gzip: 3.16 kB)
│   └── index-*.js                70.03 kB (gzip: 27.42 kB)
└── vite.svg
```

**Toplam boyut:** ~30KB (gzip) ⚡️

## 🚀 Deployment

Detaylı deployment rehberi için [DEPLOYMENT.md](./DEPLOYMENT.md) dosyasına bakın.

**Hızlı Deployment (Vercel):**

```bash
npm i -g vercel
vercel --prod
```

**Desteklenen Platformlar:**
- ✅ Vercel (Önerilen)
- ✅ Netlify
- ✅ GitHub Pages
- ✅ Firebase Hosting
- ✅ Cloudflare Pages
- ✅ Geleneksel Hosting (cPanel/Plesk)

## 📝 Geliştirme Notları

### Component Yapısı
Tüm componentler **Composition API** kullanır ve **scoped styles** ile izole edilmiştir.

### State Management
Şu an için basit prop/emit kullanılıyor. Gelecekte Pinia eklenebilir.

### Router
Single-page olduğu için routing yok. Çok sayfalı site için Vue Router eklenebilir.

### Performance
- Lazy loading hazır (gelecek için)
- Optimize görseller
- Minimal bundle size
- CSS variables (dynamic theming)

## 🐛 Bilinen Sorunlar

Şu anda bilinen bir sorun yok. Sorun bulursanız issue açın!

## 🤝 Katkıda Bulunma

1. Fork yapın
2. Feature branch oluşturun (`git checkout -b feature/yeni-ozellik`)
3. Değişikliklerinizi commit edin (`git commit -m 'feat: Yeni özellik eklendi'`)
4. Branch'inizi push edin (`git push origin feature/yeni-ozellik`)
5. Pull Request açın

### Commit Conventions

```
feat: Yeni özellik
fix: Bug düzeltme
docs: Dokümantasyon
style: Stil değişiklikleri
refactor: Kod yeniden yapılandırma
perf: Performance iyileştirmesi
test: Test ekleme
chore: Genel bakım
```

## 📄 Lisans

Bu proje MIT lisansı altında lisanslanmıştır.

## 🙏 Teşekkürler

- [Vue.js](https://vuejs.org/) ekibine
- [Vite](https://vitejs.dev/) ekibine
- [Inter Font](https://rsms.me/inter/) için Rasmus Andersson'a

---

**Geliştirme Durumu:** ✅ Production Ready

**Son Güncelleme:** 20 Ekim 2025

---

<div align="center">

**Geliştirildi ❤️ ile Vue.js**

[Demo](http://localhost:5173) · [Sorun Bildir](../../issues) · [Özellik İste](../../issues)

</div>
