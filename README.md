# zangord.github.io

Zangord uygulamalarının tanıtım sitesi: https://zangord.github.io/

`main` dalına giden her değişiklik birkaç dakika içinde yayına çıkar. Derleme adımı yoktur, site düz HTML'dir.

- `index.html`: ana sayfa, tüm uygulamalar
- `gorsel/`: ana sayfanın ikonları, ekran görüntüleri ve QR kodları
- `tezgahalti/`, `dosyo/`: davet ve gizlilik sayfaları
- `app-ads.txt`: AdMob doğrulaması. **Silme, taşıma, değiştirme.**

Gizlilik sayfalarının adresleri Google Play'de kayıtlıdır, dosya adlarını değiştirme.

## Yeni uygulama ekleme

1. Görselleri `gorsel/` içine koy: `ad-ikon.png` (192x192), `ad-1.jpg`, `ad-2.jpg`... (dikey 9:16) ve indirme linkinin QR kodu `qr-ad.png`.
2. `index.html` içindeki `<nav class="shelf">` bölümüne ekle:

```html
<a href="#ad"><img src="gorsel/ad-ikon.png" alt="" width="192" height="192"><b>Uygulama</b><small>Yeni çıktı</small></a>
```

3. `<main>` içinde `id="mines"` kartını kopyala. `id`, metinler, görseller, link ve `data-qr="ad"` değerlerini değiştir. Kapalı testteki uygulama için `id="dosyo"` kartını kopyala.

Yapay zekâya yaptırırken bu dosyayı ve `index.html` dosyasını ver, "README'deki kurallarla yeni uygulama ekle" de.
