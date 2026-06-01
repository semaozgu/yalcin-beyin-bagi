# Bağ & Bereket — Doğal & Taze Ürünler

Üzüm, asma yaprağı ve pekmez gibi doğal/taze ürünleri sergileyen, sade ve doğal
temalı **statik vitrin sitesi**. Saf HTML/CSS/JS ile yazılmıştır — build adımı yoktur.

## Çalıştırma

En basiti: `index.html` dosyasını çift tıklayıp tarayıcıda açın.

Yerel sunucu ile (önerilir, fontlar/yollar için daha sağlıklı):

```bash
# Python varsa
python -m http.server 8000
# Ardından: http://localhost:8000
```

## Dosya yapısı

```
websitem/
├── index.html          # Tek sayfa: Hero, Ürünler, Hikayemiz, İletişim
├── css/style.css       # Sade/doğal tema, responsive
├── js/main.js          # Mobil menü, yumuşak kaydırma, ürün filtresi
├── assets/img/         # Ürün görselleri (kendi fotoğraflarınızı buraya koyun)
└── README.md
```

## Özelleştirme

- **Marka adı:** `index.html` içinde "Bağ & Bereket" yazan yerleri değiştirin.
- **İletişim bilgileri:** İletişim bölümündeki telefon, WhatsApp (`wa.me/90...`),
  e-posta ve adresi gerçek bilgilerinizle güncelleyin.
- **Renkler:** `css/style.css` en üstteki `:root` değişkenlerinden ayarlanır.
- **Ürün görselleri:** Şimdilik renkli yer tutucular ve emoji kullanılıyor.
  Gerçek fotoğrafları `assets/img/` içine koyup `.card-media` alanlarını
  `<img>` ile değiştirebilirsiniz.

## İleride eklenebilir

- Her ürüne "WhatsApp ile sipariş ver" butonu
- Çoklu dil (TR/EN)
- Netlify / GitHub Pages ile ücretsiz yayınlama
