# Lily Point-Lines

Noktalardan ve çizgilerden oluşan, etkileşimli bir WebGL lilyum buketi.
Üç pembe-kırmızı lilyum, solmuş bir çiçek, bir tomurcuk, yapraklar ve saplar tamamen
kod ile üretilen yaklaşık 370.000 parçacıktan oluşur; görsel ya da harici kütüphane kullanılmaz.

*An interactive WebGL particle bouquet of lilies, generated entirely in code: no images, no libraries.*

## Kullanım

| Eylem | Masaüstü | Mobil / tablet |
|---|---|---|
| Bakış açısını değiştir | Fareyi hareket ettir | Ekrana dokunup sürükle |
| Animasyonu durdur / başlat | `Space` | Çift dokunma |

## Özellikler

- Saf WebGL 1, tek dosya (`index.html`); derleme adımı veya bağımlılık yok.
- Yavaş "nefes alan" hareket, yüzey dalgalanması, parçacık titreşimi ve hareketli tüyler.
- Cihaza göre parçacık bütçesi: mobilde %40–60 yoğunluk (şekiller aynı kalır, sadece yoğunluk değişir).
- Uyarlanabilir çözünürlük: ilk saniyelerde kare hızı düşükse piksel oranı otomatik düşer.
- Geometri GPU'ya yüklendikten sonra CPU tarafındaki diziler serbest bırakılır.
- WebGL yoksa anlaşılır bir hata mesajı; GPU bağlamı kaybolursa sayfa kendini yeniden yükler.
- Test için kaliteyi elle ayarlama: `index.html?q=0.5` (0.1 – 1).

## Yerelde çalıştırma

`index.html` dosyasını tarayıcıda açmak yeterli. Ya da basit bir sunucu ile:

```bash
python -m http.server 8000
# http://localhost:8000
```

## GitHub Pages ile yayınlama

1. GitHub'da yeni bir **public** repository oluştur (örn. `lily-point-lines`).
2. Bu klasördeki dosyaları repository'nin köküne yükle.
3. **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   Branch: `main`, klasör: `/ (root)` → **Save**.
4. 1–2 dakika sonra site şu adreste yayında olur:
   `https://<kullanici-adi>.github.io/lily-point-lines/`

## Dosya yapısı

```
lily-point-lines/
├── index.html       # sitenin tamamı (HTML + CSS + WebGL)
├── README.md
├── .gitattributes   # satır sonu ve dosya tipi ayarları
└── .nojekyll        # GitHub Pages'in Jekyll işlemesini kapatır
```
