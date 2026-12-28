# DEGZ ShuBatt — Web Arayüzü v4.1

Libre Solar **BMS-C1** (`BQ76952` + `ESP32-C3` + ThingSet BLE) tabanlı **DEGZ ShuBatt** kartı için sıfır bağımlılıklı, çevrimdışı kurulabilir (PWA) izleme ve yapılandırma arayüzü.

Canlı uygulama (HTTPS / Web Bluetooth / PWA): https://alpcskn.github.io/degz-shubatt-web/

## Dosyalar

- `index.html` — Tek dosya ana uygulama (HTML + CSS + JS; harici CDN yok)
- `manifest.webmanifest` — PWA kurulum manifesti (`file://` dışı ortamlarda otomatik bağlanır)
- `sw.js` — Çevrimdışı önbellek (Service Worker)
- `icon.svg` — Uygulama simgesi

## Yerelde Çalıştırma

Web Bluetooth ve PWA için `localhost` veya `HTTPS` gerekir:

```powershell
python -m http.server 8080
```

Ardından Chrome veya Edge ile `http://localhost:8080` adresini aç. Güncelleme sonrası eski önbellek takılırsa `Ctrl + Shift + R` yap.

## v4.1 Yenilikleri (Saha & Mobil Tasarım İyileştirmeleri)

- **Ana Ekranda Doğrudan MOSFET Kontrolü:** Emniyet kilidi (`🔒 Kilitli` / `🔓 Açık`), Şarj (`wChgEnable`) ve Deşarj (`wDisEnable`) anahtarları doğrudan ana sayfada; `Ayarlar` sekmesiyle anlık senkronize çalışır.
- **Telefon Odaklı Ferah Yerleşim:** Mobilde SoC göstergesi hemen altında tam genişlik MOSFET anahtarları gelir; üst çubuk dar ekranlarda taşmaz/çift satıra kırılmaz, form alanları (`Sihirbaz` / `Ayarlar`), cihaz bilgi tablosu ve konsol seçenekleri dar telefonlarda tek kolona düzenli hizalanır, doğrulama tabloları yatay kaydırılabilir.

## v4.0 Yenilikleri (Canlı Donanım Testleri Sonrası)

- **Hassas Paket Voltajı (`Σ Hücreler`):** `BQ76952` hücre ADC toplamı ana değer olarak gösterilir; alt satırda `STACK` ve `PACK` okumaları ayrıca listelenir (cihaz bilgisi kartında `STACK/PACK` sapması da görünür).
- **Belirgin Şarj / Deşarj Göstergesi:** SoC halkasında animasyonlu `⚡ ŞARJ OLUYOR` / `DEŞARJ` halkası, güç akış şeridi (`Şarj → Pil → Yük`), üst çubukta canlı akım yönü rozeti (`⚡ +X.XX A` / `↓ -X.XX A`) ve mobil alt başlıkta anlık akım bilgisi.
- **Ayarlanabilir Akım Ölü Bölgesi (Deadband):** Varsayılan `0.15 A` (`0.05–0.50 A` seçilebilir) — `300 µΩ` şönt üzerindeki `±15–30 µV` termal EMF gürültüsünde yanlış `ŞARJ/DEŞARJ` uyarısı üretmez.
- **Açılış `0.000 V` Yumuşatma (`6 sn`):** Bağlandıktan sonraki ilk 6 saniye `BQ76952` I2C uyanma süresinde kırmızı soket alarmı yerine bilgi mesajı gösterilir; sorun sürerse kırmızı uyarıya geçer.
- **Uçuk Sıçrama (`±250 A` Glitch) Koruması:** `SC`/`OC` hata bayrağı yokken gelen `|I| > 250 A` tekil I2C sıçramaları enerji sayaçlarını, tepe değerlerini ve grafik eksenini bozmadan günlüğe kaydedilip sayılır.
