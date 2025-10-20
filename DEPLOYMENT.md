# 🚀 Deployment Rehberi

Bu doküman, Kivvi Academy projesini farklı platformlarda nasıl yayınlayabileceğinizi anlatır.

## 📦 Build Süreci

Öncelikle production build oluşturun:

```bash
npm run build
```

Bu komut `dist/` klasöründe optimize edilmiş dosyalar oluşturur:
- ✅ Minified JavaScript (70.03 kB → 27.42 kB gzip)
- ✅ Minified CSS (16.14 kB → 3.16 kB gzip)
- ✅ Optimize edilmiş HTML

## 🌐 Deployment Seçenekleri

### 1. Vercel (Önerilen) ⭐

En kolay ve hızlı deployment yöntemi:

```bash
# Vercel CLI'yi global olarak yükle
npm install -g vercel

# Vercel'e deploy et
vercel
```

veya GitHub repo'nuzu Vercel'e bağlayarak otomatik deployment:
1. https://vercel.com adresine git
2. GitHub hesabınla giriş yap
3. "New Project" → Repository'yi seç
4. Otomatik build ayarları algılanır
5. Deploy!

**Avantajları:**
- ✅ Otomatik HTTPS
- ✅ CDN ile global hızlı erişim
- ✅ Git push ile otomatik deployment
- ✅ Ücretsiz subdomain (.vercel.app)

---

### 2. Netlify

```bash
# Netlify CLI'yi yükle
npm install -g netlify-cli

# Login ol
netlify login

# Deploy et
netlify deploy --prod
```

veya drag & drop yöntemi:
1. https://app.netlify.com/drop adresine git
2. `dist/` klasörünü sürükle bırak
3. Anında yayında!

**Avantajları:**
- ✅ Form işleme desteği
- ✅ Serverless functions
- ✅ Split testing
- ✅ Ücretsiz subdomain (.netlify.app)

---

### 3. GitHub Pages

`package.json` dosyasına ekle:

```json
{
  "scripts": {
    "deploy": "npm run build && gh-pages -d dist"
  }
}
```

```bash
# gh-pages paketini yükle
npm install -D gh-pages

# Deploy et
npm run deploy
```

**Not:** `vite.config.js` dosyasına base path eklemen gerekebilir:

```javascript
export default {
  base: '/repo-adi/',
  // ...
}
```

---

### 4. Firebase Hosting

```bash
# Firebase CLI'yi yükle
npm install -g firebase-tools

# Firebase'e login ol
firebase login

# Firebase projesini başlat
firebase init hosting

# Deploy et
firebase deploy
```

Firebase init sırasında:
- Public directory: `dist`
- Single-page app: `Yes`
- Automatic builds: İsteğe bağlı

---

### 5. Cloudflare Pages

1. https://pages.cloudflare.com adresine git
2. GitHub repo'nu bağla
3. Build ayarları:
   - **Build command:** `npm run build`
   - **Build output directory:** `dist`
4. Deploy!

**Avantajları:**
- ✅ Çok hızlı CDN
- ✅ Sınırsız bant genişliği
- ✅ Workers desteği

---

### 6. Geleneksel Web Hosting (cPanel, Plesk vb.)

FTP veya File Manager ile:

1. Build oluştur: `npm run build`
2. `dist/` klasöründeki **tüm dosyaları** al
3. Web hosting'inin `public_html/` veya `www/` klasörüne yükle
4. Tamamdır!

**Önemli:** `.htaccess` dosyası eklemen gerekebilir (SPA routing için):

```apache
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteBase /
  RewriteRule ^index\.html$ - [L]
  RewriteCond %{REQUEST_FILENAME} !-f
  RewriteCond %{REQUEST_FILENAME} !-d
  RewriteRule . /index.html [L]
</IfModule>
```

---

### 7. DigitalOcean App Platform

```bash
# doctl CLI'yi yükle (opsiyonel)
brew install doctl

# Web üzerinden:
# 1. GitHub repo'yu bağla
# 2. Build settings:
#    - Build Command: npm run build
#    - Output Directory: dist
# 3. Deploy!
```

---

## 🔧 Build Optimizasyonları

### Custom Domain Eklemek

Tüm platformlar custom domain destekler:
1. Platform ayarlarından "Custom Domain" bölümüne git
2. Domain'ini ekle (örn: `www.kivviacademy.com`)
3. DNS kayıtlarını güncelle (A record veya CNAME)
4. SSL otomatik aktif olur

### Environment Variables

Eğer API key'leri vs. kullanıyorsanız:

`.env.production` dosyası oluştur:
```
VITE_API_URL=https://api.example.com
VITE_CONTACT_EMAIL=info@kivviacademy.com
```

Deployment platformunda bu değişkenleri ekle.

---

## 📊 Build Analizi

Build boyutunu analiz etmek için:

```bash
npm install -D rollup-plugin-visualizer

# vite.config.js'e ekle:
import { visualizer } from 'rollup-plugin-visualizer'

export default {
  plugins: [
    vue(),
    visualizer({ open: true })
  ]
}
```

---

## ✅ Deployment Checklist

Yayına almadan önce kontrol et:

- [ ] `npm run build` hatasız çalışıyor mu?
- [ ] `npm run preview` ile test ettiniz mi?
- [ ] SEO meta tag'leri doğru mu? (title, description)
- [ ] Favicon eklenmiş mi?
- [ ] İletişim bilgileri (email, telefon) güncel mi?
- [ ] Analytics kodu eklenmiş mi? (Google Analytics vb.)
- [ ] Sosyal medya linkleri doğru mu?
- [ ] Mobile'da test edildi mi?
- [ ] Tüm linkler çalışıyor mu?

---

## 🎯 Önerilen: Vercel ile 1 Dakikada Deploy

```bash
# 1. Vercel CLI'yi yükle
npm i -g vercel

# 2. Deploy et
vercel

# 3. Production'a al
vercel --prod
```

İşte bu kadar! Projeniz artık canlıda 🚀

---

## 📱 Preview Linkleri

- **Development:** http://localhost:5173
- **Production Preview:** http://localhost:4173
- **Build Folder:** `/dist`

---

## 🆘 Sorun Giderme

### Build hatası alıyorum
```bash
# node_modules ve cache'i temizle
rm -rf node_modules dist
npm install
npm run build
```

### Sayfalar 404 veriyor
- SPA routing için `.htaccess` veya platform ayarlarını kontrol et
- Vercel/Netlify otomatik halleder, geleneksel hostinglerde manuel ayar gerekir

### CSS/JS dosyaları yüklenmiyor
- `vite.config.js`'de `base` path'i kontrol et
- Dosya yollarının doğru olduğundan emin ol

---

**Son Güncelleme:** 20 Ekim 2025
