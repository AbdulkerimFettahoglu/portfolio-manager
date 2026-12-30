# Görev Tanımları (Aşama 4–8 Backlog)

Bu doküman, Aşama 1–3 dokümantasyon setinin onaylanmasının ardından başlatılacak Aşama 4–8 MVP geliştirme görevlerini (`TASK-401`..`TASK-806`), bağımlılık sırasını, sorumlu rolleri ve tamamlanma kriterlerini (DoD) tanımlar.

---

## Aşama 4: Proje Altyapısı

| Görev ID | Başlık | Sorumlu | Bağımlılık | Etkilenen Modüller | Tamamlanma Kriteri (DoD) |
|---|---|---|---|---|---|
| `TASK-401` | Vite + React 19 + TypeScript kurulumu | `integration` | Aşama 1–3 onayı (G1) | `package.json`, `tsconfig.json`, `vite.config.ts`, `index.html` | `strict: true` & `noUncheckedIndexedAccess: true` aktif; `npm run dev`, `npm run typecheck`, `npm run build` yeşil |
| `TASK-402` | Tailwind CSS ve Koyu/Açık tema tokenları | `frontend` | `TASK-401` | `src/presentation/styles/*` | [06-ui-ux-tasarimi.md](06-ui-ux-tasarimi.md) tokenları tanımlı, Koyu varsayılan, `tabular-nums` yardımcı sınıfı hazır |
| `TASK-403` | Test altyapısı (`vitest`, `testing-library`, `fake-indexeddb`) | `qa` | `TASK-401` | `vitest.config.ts`, `tests/` | `npm test` çalışır; örnek domain ve fake-indexeddb smoke testi geçer |
| `TASK-404` | ESLint / katman izolasyonu kuralları ve CI doğrulama scriptleri | `architect` | `TASK-401` | `eslint.config.*`, `package.json` | `domain` katmanına yasak import eklenince lint hata verir |
| `TASK-405` | Dexie veritabanı şeması v1, repository uygulamaları ve idempotent seed | `integration` | `TASK-401`, `TASK-403` | `src/domain/model/*`, `src/domain/ports/*`, `src/infrastructure/persistence/*` | 9 tablo + indeksler aktif; Ahmet/Mehmet/Veli + hazır katalog seed edilir; `fake-indexeddb` testleri yeşil |

---

## Aşama 5: Finansal Çekirdek (`src/domain/` & `src/application/`)

| Görev ID | Başlık | Sorumlu | Bağımlılık | Etkilenen Modüller | Tamamlanma Kriteri (DoD) |
|---|---|---|---|---|---|
| `TASK-501` | `FinanceDecimal` yardımcıları, `Result<T, E>` ve hata/uyarı kodları | `domain` | `TASK-401` | `src/domain/math/*`, `src/domain/errors/*` | Precision 28, `ROUND_HALF_UP`, `format*` fonksiyonları ve tüm standart kodlar testli |
| `TASK-502` | Deterministik kronolojik sıralama motoru | `domain` | `TASK-501` | `src/domain/ledger/sortEvents.ts` | `date ASC` → `DEPOSIT/BUY/SELL/WITHDRAWAL` → `sequence` → `createdAt` → `id` testleri yeşil |
| `TASK-503` | Nakit defteri (`TRY`/`USD`) ve negatif kontrol politikası | `domain` | `TASK-502` | `src/domain/ledger/cashLedger.ts` | `strictCashMode` açık/kapalı davranışı ve `NEGATIVE_HOLDING_ERROR` testleri yeşil |
| `TASK-504` | Ağırlıklı ortalama maliyet (WAC), satış ve çapraz para birimli komisyon motoru | `domain` | `TASK-503` | `src/domain/ledger/positionLedger.ts`, `replayLedger.ts` | Kısmi/tam satış, sıfırlanma, çapraz komisyon, geçmiş değişiklik replay (`TS-001`..`TS-009`) yeşil |
| `TASK-505` | Fiyat önceliği, bayatlık tespiti ve döviz dönüşüm modülü | `domain` | `TASK-501` | `src/domain/valuation/priceResolver.ts`, `fxConverter.ts` | Manuel → güncel → bayat → eksik önceliği; eksik kurda `null` + kod (`TS-013`..`TS-015`) yeşil |
| `TASK-506` | Portföy değerleme, dağılım ve Net Sermaye / Toplam K/Z | `domain` | `TASK-504`, `TASK-505` | `src/domain/valuation/portfolioValuation.ts` | `TRY`/`USD` dönüşümü, eksik fiyat/kur bayrağı, kategori dağılım yüzdeleri testli |
| `TASK-507` | Günlük snapshot doğrulama ve TWR hesaplama motoru | `domain` | `TASK-506` | `src/domain/performance/twrCalculator.ts` | EOD nakit akışı konvansiyonu, eksik gün reddi, Genel Bakış birleşik TWR (`TS-010`..`TS-012`) yeşil |
| `TASK-508` | Application use-case servisleri (`Person`, `Asset`, `Trade`, `Cash`, `Portfolio`, `Overview`, `Settings`, `Snapshot`) | `integration` | `TASK-405`, `TASK-507` | `src/application/services/*`, `src/app/container.ts` | Tüm CRUD, soft delete, geçmiş işlem doğrulaması ve snapshot upsert servisleri entegrasyon testli |

---

## Aşama 6: Kullanıcı Arayüzü (`src/presentation/`)

| Görev ID | Başlık | Sorumlu | Bağımlılık | Etkilenen Modüller | Tamamlanma Kriteri (DoD) |
|---|---|---|---|---|---|
| `TASK-601` | Uygulama iskeleti: Sol menü, Üst bar, `TRY/USD` toggle, Tema anahtarı, Toast/ConfirmModal | `frontend` | `TASK-402`, `TASK-508` | `src/presentation/components/*`, `src/app/App.tsx` | 6 ekran arasında geçiş çalışır; koyu/açık tema ve `TRY/USD` seçimi kalıcıdır |
| `TASK-602` | Portföy & Genel Bakış: Dinamik kişi sekmeleri, 4 KPI kartı, nakit şeridi, kişi özet tablosu | `frontend` | `TASK-601` | `src/presentation/features/portfolio/*` | Pasif kişiler gizlenir; eksik fiyat/kur/negatif nakit rozetleri görünür |
| `TASK-603` | Yatırım Araçları Tablosu (arama, kategori filtresi, rozetler, manuel fiyat kısayolu) | `frontend` | `TASK-602` | `src/presentation/features/portfolio/HoldingsTable.tsx` | `tabular-nums`, `+`/`−` işaretleri, sıralama ve eksik fiyat uyarısı çalışır |
| `TASK-604` | TWR Performans Grafiği (Recharts) ve Varlık Dağılımı Grafiği | `frontend` | `TASK-602` | `src/presentation/features/portfolio/TwrChartCard.tsx`, `AllocationDonutCard.tsx` | `1G/7G/1A/3A/1Y/Tümü` butonları; eksik günde sahte çizgi yerine bilgi banner'ı |
| `TASK-605` | İşlem Ekleme / Düzenleme Modalı (4 tür, tarihsel kur, anlık doğrulama) | `frontend` | `TASK-601` | `src/presentation/features/transactions/TransactionModal.tsx` | Negatif varlıkta kayıt engeli; negatif nakitte uyarı/katı mod; düzenleme etki notu |
| `TASK-606` | İşlem Geçmişi Ekranı (5 filtre, düzenleme, etki kontrollü onaylı silme) | `frontend` | `TASK-605` | `src/presentation/features/transactions/TransactionHistoryPage.tsx` | 5 filtre kombine çalışır; tarih sırası doğru; silme onayı ve bütünlük kontrolü aktif |
| `TASK-607` | Kişi Yönetimi Ekranı (Aktif/Pasif, ekle, adlandır, soft delete, salt-okunur geçmiş, aktifleştir) | `frontend` | `TASK-601` | `src/presentation/features/people/*` | Pasif kişinin verileri korunur, yeniden aktifleştirince sekmelere ve Genel Bakış'a döner |
| `TASK-608` | Yatırım Aracı Yönetimi & Ayarlar Ekranları (manuel fiyat belirle/kaldır, `strictCashMode`, bayat eşiği) | `frontend` | `TASK-601` | `src/presentation/features/assets/*`, `src/presentation/features/settings/*` | Özel araç eklenebilir; manuel fiyat kaldırınca otomatik fiyata döner; ayarlar anında etkili |

---

## Aşama 7: Entegrasyonlar

| Görev ID | Başlık | Sorumlu | Bağımlılık | Etkilenen Modüller | Tamamlanma Kriteri (DoD) |
|---|---|---|---|---|---|
| `TASK-701` | Vite dev proxy (`/api/yahoo`, `/api/tefas`, `/api/tcmb`) ve ortak `httpClient` | `integration` | `TASK-401` | `vite.config.ts`, `src/infrastructure/pricing/httpClient.ts` | Timeout (`10s`), `AbortController`, hata kodları ve 30 sn debounce hazır |
| `TASK-702` | Doğrudan CORS API adaptörleri: CoinGecko (Kripto) ve Frankfurter (Güncel + Tarihsel Kur) | `integration` | `TASK-701`, `TASK-508` | `coinGeckoProvider.ts`, `frankfurterFxProvider.ts` | Mock HTTP testleri yeşil; ağ hatasında uygulama çökmez |
| `TASK-703` | Proxy adaptörleri: Yahoo Finance (BIST/ABD/Altın), TEFAS (Fon), TCMB (Kur yedeği) + `ProviderRouter` | `integration` | `TASK-701`, `TASK-702` | `yahooFinanceProvider.ts`, `tefasProvider.ts`, `tcmbFxProvider.ts`, `providerRouter.ts` | Kısmi başarı çalışır; başarısız semboller `errors` listesinde raporlanır; manuel fiyat ezilmez |
| `TASK-704` | JSON yedekleme (`export`) ve doğrulamalı/onaylı geri yükleme (`restore`) + UI | `integration` + `frontend` | `TASK-508`, `TASK-601` | `src/application/import-export/backupService.ts`, `data-management/*` | `BackupEnvelopeV1` + `zod` + referans kontrolü + atomik geri yükleme (`TS-020`..`TS-021`) yeşil |
| `TASK-705` | Excel / CSV 8 adımlı içe aktarma sihirbazı (`papaparse`, `xlsx`, `importHash` deduplication) | `integration` + `frontend` | `TASK-508`, `TASK-601` | `src/infrastructure/files/*`, `importService.ts`, `ImportWizard.tsx` | Önizleme, sütun eşleştirme, hata raporu, mükerrer engelleme (`TS-019`) yeşil |
| `TASK-706` | İsteğe bağlı "Demo Veri Yükle" ve çift onaylı "Tüm Verileri Sıfırla" | `integration` + `frontend` | `TASK-704` | `src/application/seed/demoData.ts`, `data-management/*` | 14 günlük örnek snapshot ve tüm kategoriler tek tıkla yüklenir; sıfırlama çift onay ister |

---

## Aşama 8: Test ve Doğrulama

| Görev ID | Başlık | Sorumlu | Bağımlılık | Etkilenen Modüller | Tamamlanma Kriteri (DoD) |
|---|---|---|---|---|---|
| `TASK-801` | `TS-001`..`TS-018` domain test paketinin tamamlanması | `qa` | `TASK-507` | `tests/domain/*` | Tüm sayısal finansal testler sıfır sapmayla yeşil |
| `TASK-802` | `TS-019`..`TS-022` entegrasyon ve veri bütünlüğü testleri | `qa` | `TASK-705` | `tests/integration/*` | CSV dedup, JSON round-trip, bozuk yedek reddi, pasif kişi izolasyonu yeşil |
| `TASK-803` | Fiyat/kur adaptör sözleşme ve hata toleransı testleri (mock HTTP) | `qa` | `TASK-703` | `tests/adapters/*` | Timeout, 429, bozuk JSON, kısmi başarı senaryoları yeşil |
| `TASK-804` | Kritik UI akış testleri (işlem ekle/düzenle/sil, sekme geçişi, tema, TRY/USD) | `qa` | `TASK-608`, `TASK-706` | `tests/ui/*` | Çekirdek kullanıcı akışları yeşil |
| `TASK-805` | Bağımsız kod ve mimari inceleme (katman ihlali, güvenlik, hassasiyet) | `architect` + `qa` | `TASK-801`..`TASK-804` | Tüm repo | [01-agent-organizasyonu.md](01-agent-organizasyonu.md) Bölüm 4 kontrol listesinde Kritik/Önemli bulgu kalmaz |
| `TASK-806` | Gerçek/örnek kullanıcı verisi ile UAT ve Proje Sahibi kabul onayı | Proje Sahibi + `coordinator` | `TASK-805` | `08-kabul-kriterleri.md` | Tüm `AC-*` kriterleri onaylanır; MVP sürümü kabul edilir |
