# Dokümantasyon İndeksi ve İzlenebilirlik Matrisi

Bu klasör, **Kişisel Yatırım Portföy Yönetim Sistemi** için [Genel Proje Özeti v1.0](../README.md) doğrultusunda hazırlanan Aşama 1–3 (Proje Organizasyonu, Teknik Tasarım, UI/UX Tasarımı) ve Aşama 4–8 hazırlık dokümanlarını içerir.

> **Kapsam Notu:** Bu fazda yalnızca dokümantasyon seti üretilmiştir. Uygulama kaynak kodu (Vite/React/TypeScript kurulumu ve kodlama) bu dokümanların onaylanmasının ardından Aşama 4–8 kapsamında başlatılacaktır.

---

## 1. Doküman Listesi ve Önerilen Okuma Sırası

| Sıra | Doküman | Aşama | Hedef Kitle | Özet İçerik |
|---|---|---|---|---|
| 1 | [01-agent-organizasyonu.md](01-agent-organizasyonu.md) | Aşama 1 | Proje Sahibi, Tüm Agent'lar | İnsan/AI rolleri, 10 çalışma ilkesi, 6 adımlı iş akışı, kod inceleme ve onay kapıları |
| 2 | [02-teknik-mimari.md](02-teknik-mimari.md) | Aşama 2 | Yazılım Mimarı, Tüm Geliştiriciler | 4 katmanlı mimari, klasör ağacı, teknoloji yığını, Repository & Provider arayüzleri, Vite proxy, v2+ bulut hazırlığı |
| 3 | [03-veri-modeli.md](03-veri-modeli.md) | Aşama 2 | Finansal Domain, Veri Geliştirici | 9 varlık TypeScript şemaları, ER diyagramı, Dexie indeksleri, migration, `importHash`, JSON yedekleme, seed veri |
| 4 | [04-finansal-hesaplama-kurallari.md](04-finansal-hesaplama-kurallari.md) | Aşama 2 | Finansal Domain, Test Mühendisi | `decimal.js`, WAC, K/Z, komisyon, TRY/USD kur dönüşümü, nakit kontrolü, fiyat önceliği, TWR, 6 çözümlü örnek |
| 5 | [05-kodlama-standartlari.md](05-kodlama-standartlari.md) | Aşama 2 | Tüm Geliştiriciler, Kod İnceleyici | TypeScript `strict`, katman izolasyonu, finansal kod güvenliği, `Result<T, E>`, isimlendirme, commit/PR standartları |
| 6 | [adr/README.md](adr/README.md) | Aşama 2 | Yazılım Mimarı, Proje Sahibi | Mimari Karar Kayıtları (ADR-0001..ADR-0006) ve ADR şablonu |
| 7 | [06-ui-ux-tasarimi.md](06-ui-ux-tasarimi.md) | Aşama 3 | Frontend Geliştirici, Proje Sahibi | Koyu/Açık tema tokenları, global yerleşim, 7 ekran/modal wireframe'leri, bileşen ağacı ve durum matrisleri |
| 8 | [07-gorev-tanimlari.md](07-gorev-tanimlari.md) | Aşama 4–8 Hazırlık | Proje Koordinatörü, Tüm Agent'lar | `TASK-401`..`TASK-806` atomik görev kartları, bağımlılıklar, sorumlu roller ve DoD ölçütleri |
| 9 | [08-kabul-kriterleri.md](08-kabul-kriterleri.md) | Aşama 4–8 Hazırlık | Proje Sahibi, Test Mühendisi | Given/When/Then formatında `AC-FUNC-*`, `AC-FIN-*`, `AC-TECH-*` kabul kriterleri |
| 10 | [09-test-senaryolari.md](09-test-senaryolari.md) | Aşama 4–8 Hazırlık | Test Mühendisi, Tüm Geliştiriciler | Test piramidi ve sayısal olarak doğrulanmış 22 kritik test senaryosu (`TS-001`..`TS-022`) |

---

## 2. Kilitlenen Proje Kararları (Özet)

| Karar Alanı | Seçilen Yaklaşım | İlgili ADR |
|---|---|---|
| Geliştirme Aşamalandırması | Önce Aşama 1–3 dokümantasyon seti (`docs/`); onay sonrası Aşama 4–8 kodlama | [01-agent-organizasyonu.md](01-agent-organizasyonu.md) |
| Canlı Piyasa Fiyatları & CORS | Yerel Vite dev proxy (`/api/yahoo`, `/api/tefas`, `/api/tcmb`) + doğrudan CORS destekli API'ler (`CoinGecko`, `Frankfurter`); erişilemeyenlerde manuel fiyat | [ADR-0004](adr/0004-piyasa-fiyatlari-adaptor-mimarisi-ve-vite-proxy.md) |
| İşlem / Nakit Para Birimleri | İlk sürümde `TRY` ve `USD` | [ADR-0005](adr/0005-nakit-kontrol-politikasi-ve-para-birimi-kapsami.md) |
| Negatif Varlık ve Nakit Politikası | Negatif varlık kesin engellenir (`NEGATIVE_HOLDING_ERROR`); negatif nakit varsayılan olarak uyarır (`NEGATIVE_CASH_WARNING`), `strictCashMode` açıldığında engellenir (`INSUFFICIENT_CASH_ERROR`) | [ADR-0005](adr/0005-nakit-kontrol-politikasi-ve-para-birimi-kapsami.md) |
| Tema ve İlk Açılış Verisi | CoinMarketCap Portfolio referanslı Koyu/Açık tema (varsayılan Koyu); Ahmet, Mehmet, Veli boş portföylerle hazır + isteğe bağlı "Demo Veri Yükle" | [06-ui-ux-tasarimi.md](06-ui-ux-tasarimi.md) |

---

## 3. Ana `README.md` İzlenebilirlik Matrisi

| `README.md` Bölümü | Konu | Karşılık Gelen Doküman(lar) |
|---|---|---|
| Bölüm 1 | Proje amacı, kapsamı, 6 yatırım kategorisi | [02-teknik-mimari.md](02-teknik-mimari.md), [03-veri-modeli.md](03-veri-modeli.md), [06-ui-ux-tasarimi.md](06-ui-ux-tasarimi.md) |
| Bölüm 2 | Ekranlar, portföy kartları, performans grafiği, dağılım, Genel Bakış | [06-ui-ux-tasarimi.md](06-ui-ux-tasarimi.md), [04-finansal-hesaplama-kurallari.md](04-finansal-hesaplama-kurallari.md) |
| Bölüm 3 | Dinamik kişi yönetimi, soft delete, portföy bağımsızlığı | [03-veri-modeli.md](03-veri-modeli.md), [06-ui-ux-tasarimi.md](06-ui-ux-tasarimi.md), [08-kabul-kriterleri.md](08-kabul-kriterleri.md) |
| Bölüm 4 | İşlem türleri, geçmiş tarihli işlemler, filtreleme, düzenleme/silme | [03-veri-modeli.md](03-veri-modeli.md), [04-finansal-hesaplama-kurallari.md](04-finansal-hesaplama-kurallari.md), [06-ui-ux-tasarimi.md](06-ui-ux-tasarimi.md) |
| Bölüm 5 | TRY/USD nakit yönetimi, sermaye vs kazanç ayrımı | [04-finansal-hesaplama-kurallari.md](04-finansal-hesaplama-kurallari.md), [ADR-0005](adr/0005-nakit-kontrol-politikasi-ve-para-birimi-kapsami.md) |
| Bölüm 6 | Finansal hesaplama kuralları (WAC, K/Z, TWR, FX, hassasiyet) | [04-finansal-hesaplama-kurallari.md](04-finansal-hesaplama-kurallari.md), [ADR-0003](adr/0003-ondalik-hassasiyet-decimal-js-ve-kronolojik-hesaplama.md), [ADR-0006](adr/0006-twr-ve-gunluk-snapshot-veri-yeterliligi.md) |
| Bölüm 7 | Güncel fiyatlar, manuel fiyat önceliği, bayat veri işaretleme | [02-teknik-mimari.md](02-teknik-mimari.md), [04-finansal-hesaplama-kurallari.md](04-finansal-hesaplama-kurallari.md), [ADR-0004](adr/0004-piyasa-fiyatlari-adaptor-mimarisi-ve-vite-proxy.md) |
| Bölüm 8 | IndexedDB, Excel/CSV içe aktarma, JSON yedekleme/geri yükleme, snapshot | [03-veri-modeli.md](03-veri-modeli.md), [06-ui-ux-tasarimi.md](06-ui-ux-tasarimi.md), [ADR-0002](adr/0002-indexeddb-dexie-ve-repository-pattern.md) |
| Bölüm 9 | 9 temel veri varlığı, veri modeli kuralları, veri bütünlüğü | [03-veri-modeli.md](03-veri-modeli.md) |
| Bölüm 10 | Teknoloji yığını, 4 katmanlı mimari, bulut senkronizasyonuna hazırlık | [02-teknik-mimari.md](02-teknik-mimari.md), [ADR-0001](adr/0001-katmanli-mimari-ve-domain-izolasyonu.md) |
| Bölüm 11.1–11.4 | AI-First geliştirme stratejisi ve 10 çalışma ilkesi | [01-agent-organizasyonu.md](01-agent-organizasyonu.md) |
| Bölüm 11.5 | AI geliştirme için 10 referans doküman | Bu klasördeki tüm dokümanlar (aşağıdaki tablo) |
| Bölüm 12 | Geliştirme aşamaları (Aşama 1–8) | [07-gorev-tanimlari.md](07-gorev-tanimlari.md) |
| Bölüm 13–14 | MVP kapsamı ve sonraki sürümler | [02-teknik-mimari.md](02-teknik-mimari.md), [07-gorev-tanimlari.md](07-gorev-tanimlari.md) |
| Bölüm 15 | Kalite ve kabul kriterleri | [08-kabul-kriterleri.md](08-kabul-kriterleri.md), [09-test-senaryolari.md](09-test-senaryolari.md) |
| Bölüm 16 | Önce gereksinim, sonra tasarım, kontrollü geliştirme ve doğrulama | [01-agent-organizasyonu.md](01-agent-organizasyonu.md), [05-kodlama-standartlari.md](05-kodlama-standartlari.md) |

### Bölüm 11.5'teki 10 Referans Doküman Eşleşmesi

| Bölüm 11.5 Başlığı | Dosya |
|---|---|
| Genel Proje Özeti | [../README.md](../README.md) |
| Teknik Mimari | [02-teknik-mimari.md](02-teknik-mimari.md) |
| Veri Modeli | [03-veri-modeli.md](03-veri-modeli.md) |
| Finansal Hesaplama Kuralları | [04-finansal-hesaplama-kurallari.md](04-finansal-hesaplama-kurallari.md) |
| Agent Organizasyonu | [01-agent-organizasyonu.md](01-agent-organizasyonu.md) |
| Kodlama Standartları | [05-kodlama-standartlari.md](05-kodlama-standartlari.md) |
| Görev Tanımları | [07-gorev-tanimlari.md](07-gorev-tanimlari.md) |
| Kabul Kriterleri | [08-kabul-kriterleri.md](08-kabul-kriterleri.md) |
| Test Senaryoları | [09-test-senaryolari.md](09-test-senaryolari.md) |
| Mimari Karar Kayıtları | [adr/README.md](adr/README.md) ve `adr/0001..0006` |

---

## 4. Aşama 4–8 (Kodlama) Geçiş Kontrol Listesi

Aşama 4 (`TASK-401`: Vite + React + TypeScript kurulumu) başlatılmadan önce aşağıdaki maddelerin tamamı onaylanmış olmalıdır:

- [ ] [01-agent-organizasyonu.md](01-agent-organizasyonu.md) onaylandı
- [ ] [02-teknik-mimari.md](02-teknik-mimari.md) ve tüm ADR'ler ([adr/README.md](adr/README.md)) onaylandı
- [ ] [03-veri-modeli.md](03-veri-modeli.md) ve Dexie şema/indeks tasarımı onaylandı
- [ ] [04-finansal-hesaplama-kurallari.md](04-finansal-hesaplama-kurallari.md) formülleri ve çözümlü örnekleri doğrulandı
- [ ] [05-kodlama-standartlari.md](05-kodlama-standartlari.md) ve mimari sınır kuralları onaylandı
- [ ] [06-ui-ux-tasarimi.md](06-ui-ux-tasarimi.md) ekran tasarımları ve tema tokenları onaylandı
- [ ] [07-gorev-tanimlari.md](07-gorev-tanimlari.md) önceliklendirme sırası onaylandı
- [ ] [08-kabul-kriterleri.md](08-kabul-kriterleri.md) ve [09-test-senaryolari.md](09-test-senaryolari.md) kabul edildi
