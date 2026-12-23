# DEGZ ShuBatt — Web Arayüzü v3.5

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

## v3.5 Değişiklikleri

- **Demo modu tamamen kaldırıldı:** Gerçek kart oturumu ve `IndexedDB` sayaçları izole ve temiz.
- **SoC ↔ OCV doğrulaması:** Ana ekranda BMS'in `rSOC_pct` değeri yanında hücre voltajlarından hesaplanan **OCV tahmini** gösterilir; `%15+` farkta uyarı çıkarır. LFP OCV eğrisi kayıtlıyken `≥3.80 V` NMC hücre okunursa kimya uyumsuzluğu uyarısı verir.
- **Yanıt eşleştirmeli FIFO BLE kuyruğu:** `?Meas` ve `btnRefreshNow` dahil tüm komutlar yanıt bekleyerek sıralanır; `=`/`!` komutları yanlışlıkla geciken `:85` cevabını yutmaz. Bozuk `#mLive` JSON'ları polling'i susturmaz.
- **Doğru durum ve akım gösterimi:** `rBmsState` etiketleri (`SADECE ŞARJ`, `SADECE DEŞ`, `NORMAL`, `KAPALI`, `UYKU`), SoC halkasında gerçek akım yönü (`ŞARJ OLUYOR`, `DÜŞÜK ŞARJ`, `DEŞARJ`, `BOŞTA`, `BAĞLANTI YOK`), gerçek MOSFET blokaj rozeti (`BLOKE`) ve deşarj renginde amber tutarlılığı.
- **Enerji & CSV kalıcılığı:** Kopup bağlanmada `stats.lastTs` sıfırlanır, kısmi `#mLive` paketlerinde son geçerli voltajla `dWh` hesaplanır, ortalama akım **zaman ağırlıklıdır**, `csvRows` (3600 satıra kadar) `IndexedDB`'ye kaydedilir ve CSV UTF-8 BOM (`\uFEFF`) ile indirilir.
- **Sihirbaz & doğrulama düzeltmeleri:** `bms-firmware` ile uyumlu LFP/LTO/NMC yedek OCV eğrileri, parametre tipine özel `diff` toleransı (voltajda `≤2 mV`), LTO yedek `sBalMinVoltage_V` ayarı, `expectedS`'in yalnızca başarılı yazma sonrası kaydı, `Aktif S Sayısını Kaydet` kısayolu, `dirty` alan silme onayı ve tüm hücreler `0 V` iken net kopuk soket uyarısı.
