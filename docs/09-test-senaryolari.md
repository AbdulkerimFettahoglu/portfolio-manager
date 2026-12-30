# Test Stratejisi ve Senaryoları

Bu doküman, Aşama 4–8 kodlama ve doğrulama süreçlerinde kullanılacak test piramidini ve sayısal olarak doğrulanmış 22 kritik test senaryosunu (`TS-001`..`TS-022`) içerir.

---

## 1. Test Piramidi ve Araçlar

| Katman | Araç | Hedef Kapsam | Hız / Ortam |
|---|---|---|---|
| **Birim Testleri (Domain)** | `vitest` | `src/domain/` (WAC, K/Z, nakit, FX, fiyat önceliği, TWR, validasyon) — **en yüksek yoğunluk** | Çok hızlı, saf Node |
| **Entegrasyon Testleri** | `vitest` + `fake-indexeddb` | `src/application/` + `Dexie*Repository` + seed + JSON yedek/geri yükleme + CSV dedup | Hızlı, bellek içi IndexedDB |
| **Adaptör / Sözleşme Testleri** | `vitest` + `vi.fn()` mock `fetch` | `CoinGecko`, `Frankfurter`, `Yahoo`, `TEFAS`, `TCMB` adaptörleri ve `ProviderRouter` | Hızlı, ağsız |
| **UI / Akış Testleri** | `vitest` + `@testing-library/react` | Kritik kullanıcı etkileşimleri (sekme geçişi, modal doğrulama, `TRY/USD`, tema, filtreleme) | Orta, `jsdom` |

**Minimum Kalite Kapısı:**
- `src/domain/` için hedef kapsama: **≥ %95 satır / dal kapsaması**.
- `npm run typecheck`, `npm test` ve `npm run build` yeşil olmadan hiçbir görev kapanmaz.

---

## 2. Kritik Sayısal ve Fonksiyonel Test Senaryoları (`TS-001`..`TS-022`)

### 2.1. Maliyet, Kâr/Zarar ve Nakit Defteri (`tests/domain/`)

| ID | Senaryo | Girdi Verisi | Beklenen Çıktı | İlgili AC |
|---|---|---|---|---|
| `TS-001` | Tek alış + komisyon | `DEPOSIT 100.000 TRY`; `BUY 10 THYAO @ 200 TRY, fee 20 TRY` | `qty = 10`, `totalCost = 2.020`, `avgCost = 202,00`, `cash.TRY = 97.980` | `AC-FIN-01`, `AC-FIN-05` |
| `TS-002` | Çoklu alış + kısmi satış (WAC) | `TS-001` + `BUY 10 @ 250, fee 30` + `SELL 8 @ 300, fee 40`, güncel fiyat `280` | `avgCost = 227,50`, `realizedPnl = +540,00`, `qty = 12`, `remainingCost = 2.730`, `unrealizedPnl = +630,00`, `cash.TRY = 97.810`, `totalValue = 101.170`, `totalPnl = +1.170,00` | `AC-FIN-01`..`AC-FIN-04` |
| `TS-003` | Tam satış ve yeniden alış | `TS-002` + `SELL 12 @ 290, fee 30` + `BUY 5 @ 320, fee 10` | Satış sonrası `qty = 0, totalCost = 0, avgCost = 0, cumRealizedPnl = +1.260,00`; yeni alış sonrası `avgCost = 322,00`, `totalCost = 1.610` | `AC-FIN-02`, `AC-FIN-03` |
| `TS-004` | Farklı para biriminde komisyon | `BUY 4 AAPL @ 200 USD`, `fee 68 TRY`, `exchangeRateAtTx = 34` | `feeInTxCurrency = 2,00 USD`, `totalCost = 802,00 USD`, `avgCost = 200,50 USD`, `cash.USD -= 800`, `cash.TRY -= 68` | `AC-FIN-05`, `AC-FIN-07` |
| `TS-005` | Kripto ondalık hassasiyeti (`0.1 + 0.2`) | `BUY 0.1 BTC @ 60.000 USD` + `BUY 0.2 BTC @ 60.000 USD` (fee `0`) | `qty = "0.3"` (asla `"0.30000000000000004"` değil), `totalCost = "18000"`, `avgCost = "60000"` | `AC-TECH-04` |
| `TS-006` | Aynı gün deterministik sıra | Aynı tarih (`2026-05-10`) kayıt sırası: önce `SELL 5`, sonra `BUY 5`, sonra `DEPOSIT 10.000` girilir | Sıralayıcı `DEPOSIT → BUY → SELL` yürütür; sahte negatif varlık/nakit hatası oluşmaz | `AC-FUNC-08`, `AC-FIN-11` |
| `TS-007` | Geçmiş tarihli işlem ekleme/düzenleme replay | Gün 1: `BUY 10 @ 100`; Gün 3: `SELL 5 @ 150`. Sonradan Gün 2'ye `BUY 10 @ 120` eklenir (fee `0`) | Replay sonrası Gün 2'de `avgCost = 110`; Gün 3 `realizedPnl = (750 - 550) = +200` (eski `+250` yerine), kalan `qty = 15, totalCost = 1.650` | `AC-FUNC-08`, `AC-FUNC-10` |
| `TS-008` | Negatif varlık engeli (hard block) | Elde `5` adet `THYAO` varken `SELL 6` denenir (veya geçmiş `BUY 10` silinmek istenir) | `ok: false`, `code: 'NEGATIVE_HOLDING_ERROR'`; kayıt reddedilir, DB değişmez | `AC-FIN-11` |
| `TS-009` | Negatif nakit: uyarı vs katı mod | `cash.TRY = 500`, `BUY 1 THYAO @ 1.000 TRY` (fee `0`) | `strictCashMode = false`: `ok: true`, `warnings: [NEGATIVE_CASH_WARNING]`, `cash.TRY = -500`. `strictCashMode = true`: `ok: false`, `code: 'INSUFFICIENT_CASH_ERROR'` | `AC-FIN-11` |

### 2.2. TWR, Fiyat Önceliği ve Döviz Dönüşümü (`tests/domain/`)

| ID | Senaryo | Girdi Verisi | Beklenen Çıktı | İlgili AC |
|---|---|---|---|---|
| `TS-010` | Nakit akışına duyarsız TWR | Gün 0: `V=100.000`; Gün 1: `CF=+50.000, V=160.000`; Gün 2: `CF=0, V=152.000` | `r1 = +10%`, `r2 = -5%`, **kümülatif `TWR = +4,50%`** | `AC-FIN-06`, `AC-FIN-09` |
| `TS-011` | Eksik gün / incomplete snapshot | Gün 0 (`complete`), Gün 2 (`complete`); Gün 1 yok (veya `isComplete = false`) | `status = 'INSUFFICIENT_SNAPSHOT_DATA'`, `twrPct = null`, `missingDates = ['Gün 1']` | `AC-FIN-09` |
| `TS-012` | Genel Bakış birleşik TWR | Gün 0→1 (`CF=0`): Ahmet `100.000→120.000` (+%20), Mehmet `900.000→900.000` (%0), Veli pasif `500.000→1.000.000` | Veli hariç tutulur; birleşik `1.000.000→1.020.000` → **`TWR_ALL = +2,00%`** (%10 aritmetik ortalama değil) | `AC-FIN-10`, `AC-FUNC-03` |
| `TS-013` | Fiyat önceliği | Araçta `MarketPrice = 200` (güncel) ve `PriceOverride = 250` var | Etkin fiyat `250`, kaynak `'MANUAL'`, `isStale = false`; override silinince etkin fiyat `200` olur | `AC-FUNC-13` |
| `TS-014` | Bayat fiyat (`STALE_PRICE`) | `stalePriceMinutes = 60`, `MarketPrice.fetchedAt` 90 dk önce, override yok | Etkin fiyat son kayıtlı değer, `isStale = true`, `STALE_PRICE` uyarısı üretilir | `AC-FIN-08` |
| `TS-015` | Eksik fiyat (`MISSING_PRICE`) | Elde `10` adet araç var, ne `MarketPrice` ne `PriceOverride` var | Araç değeri `null`, `unrealizedPnl = null`, `MISSING_PRICE` uyarısı; portföy `isComplete = false` (sıfır değil) | `AC-FIN-08` |
| `TS-016` | Çoklu para birimi değerleme | Gün 1 (`kur 30`): `DEPOSIT 1.000 USD` + `20.000 TRY`; güncel kur `35` | `TRY` görünüm: Net Sermaye `50.000,00`, Değer `55.000,00`, K/Z `+5.000,00`. `USD` görünüm: Net Sermaye `1.666,67`, Değer `1.571,43`, K/Z `-95,24` | `AC-FIN-07`, `AC-FUNC-12` |
| `TS-017` | Eksik tarihsel kur reddi | `BUY 1 AAPL @ 200 USD, fee 50 TRY`, kur bilgisi ne işlemde ne `ExchangeRate`'de var | `ok: false`, `code: 'MISSING_EXCHANGE_RATE'`; tahmini kur üretilmez | `AC-FIN-08` |
| `TS-018` | Para yatırma/çekme sermaye ayrımı | `DEPOSIT 100.000 TRY`, `DEPOSIT 50.000 TRY`, `WITHDRAWAL 20.000 TRY`, güncel portföy `150.000 TRY` | `Net Yatırılan Sermaye = 130.000,00 TRY`, `Toplam K/Z = +20.000,00 TRY` | `AC-FIN-06` |

### 2.3. Entegrasyon, Veri Bütünlüğü ve Yedekleme (`tests/integration/`)

| ID | Senaryo | Girdi / Akış | Beklenen Çıktı | İlgili AC |
|---|---|---|---|---|
| `TS-019` | CSV/Excel içe aktarma ve mükerrer engeli | 5 satırlık CSV (3 geçerli yeni, 1 DB'de zaten olan mükerrer, 1 negatif miktarlı hatalı) | Önizlemede 3 geçerli, 1 `DUPLICATE_IMPORT_RECORD`, 1 `VALIDATION_ERROR`; onay sonrası yalnızca 3 yeni satır DB'ye yazılır | `AC-FUNC-11` |
| `TS-020` | JSON yedekleme & geri yükleme round-trip | 3 kişi (1 pasif), 6 kategori araç, işlem, nakit, override, kur, snapshot içeren DB | Export → DB temizle → Restore sonrası tüm 9 varlık grubunun sayısı, UUID'leri ve toplam portföy değerleri birebir eşleşir | `AC-FUNC-14`, `AC-TECH-02` |
| `TS-021` | Bozuk / uyumsuz JSON yedeği reddi | `schemaVersion: 99` veya olmayan `personId`'ye işaret eden bozuk yedek | `INVALID_SCHEMA_VERSION` / doğrulama hatası döner; mevcut IndexedDB kayıtları dokunulmadan korunur | `AC-TECH-03` |
| `TS-022` | Pasif kişi izolasyonu ve geri yükleme | `"Veli"` pasife alınır → Genel Bakış ve aktif sekmeler sorgulanır → `"Veli"` yeniden aktifleştirilir | Pasifken Genel Bakış ve aktif sekmelerde yok, geçmişi salt-okunur erişilebilir; aktifleştirince aynı UUID ve işlemlerle geri döner | `AC-FUNC-03`, `AC-FUNC-04`, `AC-FUNC-05` |

---

## 3. Adaptör ve UI Test Kontrol Listesi

### Adaptör Testleri (`tests/adapters/`)
- **CoinGecko:** Geçerli fiyat eşlemesi, `429 RATE_LIMITED`, `10s TIMEOUT`.
- **Frankfurter:** Güncel ve tarihsel `USD/TRY` çekimi, eksik tarih cevabı (`null`).
- **Yahoo / TEFAS / TCMB:** Proxy URL biçimlendirme, kısmi sembol hatası (`errors` dizisi), bozuk XML/JSON parse koruması.
- **ProviderRouter:** Bir sağlayıcı çöktüğünde diğer kategorilerin güncellenmeye devam etmesi; `PriceOverride` kaydının otomatik güncellemede ezilmemesi.

### UI Akış Testleri (`tests/ui/`)
- İlk açılışta `Ahmet`, `Mehmet`, `Veli` sekmelerinin ve `Koyu` temanın gelmesi.
- `+ İşlem Ekle` modalında 4 sekme geçişi ve anlık `NEGATIVE_HOLDING_ERROR` / `NEGATIVE_CASH_WARNING` gösterimi.
- İşlem Geçmişi'nde 5 filtrenin birlikte çalışması ve onaylı silme.
- Üst barda `TRY` ↔ `USD` geçişi ve Koyu ↔ Açık tema geçişinin sayfa yenileme sonrası korunması.
