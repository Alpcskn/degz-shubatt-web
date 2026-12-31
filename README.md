# DEGZ ShuBatt — Web Arayüzü v4.4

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

## v4.4 Yenilikleri (Gerçek Akım Kademeleri & Hassas Yazılım Akım Limiti)

- **Gerçek `BQ76952` Donanım Kademesi Seçicileri:** `Ayarlar → Gelişmiş → Kapasite & Akım Limitleri` altında `OCC`, `OCD1` ve `SCD` artık serbest kutu değil, `300 µΩ` şönt için çipin gerçekten uyguladığı kademelerden (`13.3..100.0 A` ve `33.3..583.3 A`) oluşan açılır liste; `snapBqOccOcd` (`min 4 mV = 13.3 A`) ve `snapBqScd` (aşağı yuvarlama) firmware ile birebir hizalandı.
- **Hassas Yazılım Akım Limiti (`0.1 A` adımlı):** Yeni `DEGZ ShuBatt` firmware'iyle `sSoftChgLimit_A`, `sSoftDisLimit_A` (`0 = kapalı`, `0–100 A`) ve `sSoftOcDelay_ms` (`500–10000 ms`) doğrudan ayarlanır; donanım `OCC`/`OCD1`/`SCD` hızlı güvenlik ağı olarak her zaman açık kalır.

## v4.3 Yenilikleri (Firmware Senkronu & Güvenlik Güncellemeleri)

- **Doğrudan Firmware Senkronu (`DEGZ ShuBatt`):** `sBatNtcEnable`, `sMosfetMaxTemp_degC` (vars. `70 °C`), `sShuntMaxTemp_degC` (vars. `60 °C`) ve `sIcMaxTemp_degC` (vars. `75 °C`) ayarları artık kartın flash belleğine (NVS) yazılır ve `?Conf` ile geri senkronize olur; BLE kapalıyken de koruma kesmesi çalışır (eski firmware'lerle geriye dönük uyumlu).
- **Şönt Donanım Hata Bayrağı (`BIT(15)`):** `BMS_ERR_SHUNT_OVERTEMP` algılandığında tam ekran ısı alarmı ve koruma rozeti anında tetiklenir.
- **SoC Sıfırlama (`xSocReset`) & Düzeltilmiş Shutdown (`!Device/xShutdown`):** Emniyet kilidi altında tek tıkla OCV'den SoC sıfırlama eklendi; `xShutdown` uç noktası `!Device/xShutdown` olarak düzeltildi.
- **Yetenek Rozetleri:** Yeni firmware nesneleri (`sBatNtcEnable`, `sMosfetMaxTemp_degC`, `sShuntMaxTemp_degC`, `sIcMaxTemp_degC`, `xSocReset`) cihaz yetenek şeridinde listelenir.

## v4.2 Yenilikleri (Sade 3 Sekmeli Mimari, Paravan Ayarlar & NTC Isı Korumaları)

- **Kısa & Ferah Ana Ekran (`Özet`):** Yalnızca büyük dairesel SoC göstergesi, vektör kilitli **Şarj / Deşarj MOSFET** anahtarları ve 4 temel kart (`Voltaj`, `Anlık Akım`, `Sıcaklık`, `Durum`) + tek dokunuşla `Detay →` geçişi.
- **3 Ana Sekmeli Alt Menü:** Mobilde ferah **`Özet` • `Detay` • `Ayarlar`**.
- **Alt Sekmeli `Detay`:** `Hücreler` (pil kartları + yayılım), `Sıcaklık & Koruma` (5 NTC sensörü + koruma listesi) ve `Grafik & Enerji` (canlı `A/V/W` trendi + `Wh/Ah` + mini trendler).
- **Paravan (Akordeon) `Ayarlar`:** `Temel`, `Paket Sihirbazı` ve `Gelişmiş` alt sekmeleri; tüm teknik ayarlar kapalı başlayan paravan başlıkları altında toplanır.
- **Kapatılamaz Kart İçi Isı Kesmesi (`BLE bağlıyken`):** `MOSFET (RT1)` (vars. `80 °C`), `Şönt (RT2)` (vars. `70 °C`) ve `BMS Çip (U4)` (vars. `85 °C`) eşikleri düzenlenebilir ama iptal edilemez; 2 ardışık ölçümde aşılırsa acil `wChgEnable`/`wDisEnable = false` gönderir ve soğuyunca kendiliğinden geri açmaz.
- **Pil NTC Var / Yok (Dirençli) Seçeneği:** Pil NTC yerine sabit direnç takılıysa `Ayarlar → Temel → Sıcaklık & Pil NTC Modu`'ndan kapatılabilir (kart içi sensörler ve v0.4 `RT2 → OTC/OTD` sızıntısı devrede kalır).
- **Tam Ekran Kesme Uyarıları:** Aşırı ısı, aşırı soğuk, aşırı akım (`OCD`/`OCC`), kısa devre (`SCD`), aşırı/düşük voltaj ve kopuk kablo hatalarında tam ekran uyarı paneli (titreşimli) + kalıcı üst kırmızı şerit.

## v4.1 Yenilikleri (Saha & Mobil Tasarım İyileştirmeleri)

- **Ana Ekranda Doğrudan MOSFET Kontrolü:** Emniyet kilidi (vektörel kilit simgeli `Kilitli` / `Açık`), Şarj (`wChgEnable`) ve Deşarj (`wDisEnable`) anahtarları doğrudan ana sayfada; `Ayarlar` sekmesiyle anlık senkronize çalışır.
- **Telefon Odaklı Ferah Yerleşim:** Mobilde SoC göstergesi hemen altında tam genişlik MOSFET anahtarları gelir; üst çubuk dar ekranlarda taşmaz/çift satıra kırılmaz, form alanları (`Sihirbaz` / `Ayarlar`), cihaz bilgi tablosu ve konsol seçenekleri dar telefonlarda tek kolona düzenli hizalanır, doğrulama tabloları yatay kaydırılabilir.

## v4.0 Yenilikleri (Canlı Donanım Testleri Sonrası)

- **Hassas Paket Voltajı (`Σ Hücreler`):** `BQ76952` hücre ADC toplamı ana değer olarak gösterilir; alt satırda `STACK` ve `PACK` okumaları ayrıca listelenir (cihaz bilgisi kartında `STACK/PACK` sapması da görünür).
- **Belirgin Şarj / Deşarj Göstergesi:** SoC halkasında animasyonlu `⚡ ŞARJ OLUYOR` / `DEŞARJ` halkası, güç akış şeridi (`Şarj → Pil → Yük`), üst çubukta canlı akım yönü rozeti (`⚡ +X.XX A` / `↓ -X.XX A`) ve mobil alt başlıkta anlık akım bilgisi.
- **Ayarlanabilir Akım Ölü Bölgesi (Deadband):** Varsayılan `0.15 A` (`0.05–0.50 A` seçilebilir) — `300 µΩ` şönt üzerindeki `±15–30 µV` termal EMF gürültüsünde yanlış `ŞARJ/DEŞARJ` uyarısı üretmez.
- **Açılış `0.000 V` Yumuşatma (`6 sn`):** Bağlandıktan sonraki ilk 6 saniye `BQ76952` I2C uyanma süresinde kırmızı soket alarmı yerine bilgi mesajı gösterilir; sorun sürerse kırmızı uyarıya geçer.
- **Uçuk Sıçrama (`±250 A` Glitch) Koruması:** `SC`/`OC` hata bayrağı yokken gelen `|I| > 250 A` tekil I2C sıçramaları enerji sayaçlarını, tepe değerlerini ve grafik eksenini bozmadan günlüğe kaydedilip sayılır.
