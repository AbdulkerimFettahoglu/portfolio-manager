# Teknik Mimari

Bu doküman, **Kişisel Yatırım Portföy Yönetim Sistemi**'nin katmanlı mimarisini, klasör yapısını, teknoloji yığınını, repository ve fiyat sağlayıcı arayüzlerini, Vite dev proxy tasarımını ve v2+ bulut senkronizasyonuna hazırlık ilkelerini tanımlar.

İlgili ADR'ler: [ADR-0001](adr/0001-katmanli-mimari-ve-domain-izolasyonu.md), [ADR-0002](adr/0002-indexeddb-dexie-ve-repository-pattern.md), [ADR-0004](adr/0004-piyasa-fiyatlari-adaptor-mimarisi-ve-vite-proxy.md).

---

## 1. Mimari Genel Bakış (4 Katmanlı Modüler Yapı)

```mermaid
flowchart LR
    Presentation["Presentation Layer\n(React Sayfalar, Bileşenler,\nFormlar, Grafikler, Tema)"] --> Application["Application Layer\n(Use-Case Servisleri,\nImport/Export, Snapshot,\nFiyat Senkronizasyonu)"]
    Application --> Domain["Domain Layer\n(Saf TypeScript: WAC, K/Z,\nNakit, TWR, FX, Validasyon)\nSıfır dış framework bağımlılığı"]
    Application --> Ports["Port Arayüzleri\n(Repository & Provider\nInterfaces)"]
    Infrastructure["Infrastructure Layer\n(Dexie/IndexedDB, Fiyat Adaptörleri,\nVite Proxy İstemcisi, Dosya I/O,\nSaat & UUID Üretici)"] -.->|implements| Ports
    Infrastructure --> Domain
```

### Katman Sorumlulukları ve İzin Verilen Bağımlılık Matrisi

| Kaynak Katman | `domain` | `application` | `infrastructure` | `presentation` | Tarayıcı / Ağ / DB API |
|---|---|---|---|---|---|
| **`domain`** | Evet | Hayır | Hayır | Hayır | Hayır (yalnızca `decimal.js` ve saf TS) |
| **`application`** | Evet | Evet | Hayır (yalnızca Port arayüzleri) | Hayır | Hayır |
| **`infrastructure`** | Evet (tipler/hatalar) | Hayır (yalnızca Port uygulamaları) | Evet | Hayır | Evet (`Dexie`, `fetch`, `File`) |
| **`presentation`** | Evet (salt-okunur tipler/formatlayıcı) | Evet (use-case çağrıları) | Hayır | Evet | Evet (yalnızca React/DOM) |

> **Composition Root:** Bağımlılıkların (Repository ve Provider örneklerinin Application servislerine enjeksiyonu) birleştirildiği tek yer `src/app/container.ts` dosyasıdır. `presentation` bileşenleri `Dexie` veya `fetch` çağırmaz.

---

## 2. Teknoloji Yığını (Aşama 4–8 İçin Sabitlenen)

| Alan | Seçilen Teknoloji | Gerekçe |
|---|---|---|
| Build Aracı | **Vite** | Hızlı HMR, TypeScript desteği ve geliştirme ortamında yerleşik proxy (`server.proxy`) |
| Arayüz | **React 19** | Modüler bileşen yapısı, geniş ekosistem |
| Dil | **TypeScript** (`strict: true`, `noUncheckedIndexedAccess: true`) | Finansal modellerde derleme zamanı tip güvenliği |
| Stil | **Tailwind CSS** + CSS Custom Properties | Koyu/Açık tema tokenları, CoinMarketCap benzeri yoğun veri arayüzü |
| İkonlar | **Lucide React** | Hafif, tutarlı SVG ikon seti |
| Finansal Matematik | **`decimal.js`** | Kayan nokta (IEEE 754) yuvarlama hatalarını önleme (precision 28, `ROUND_HALF_UP`) |
| Yerel Veritabanı | **IndexedDB** + **`dexie`** | Sürümlendirilebilir şema, bileşik indeksler, atomik transaction desteği |
| Şema Doğrulama | **`zod`** | Form, CSV/Excel satırı ve JSON yedek dosyası doğrulama |
| Grafikler | **`recharts`** | TWR çizgi/alan grafiği ve kategori dağılımı donut/bar grafiği |
| CSV Ayrıştırma | **`papaparse`** | Başlık algılama, ayraç desteği, akış/hata raporlama |
| Excel Okuma | **`xlsx`** (SheetJS) | Tarayıcı içinde `.xlsx`/`.xls` dosyalarını okuma |
| Test Altyapısı | **`vitest`** + **`@testing-library/react`** + **`fake-indexeddb`** | Hızlı birim testleri, IndexedDB entegrasyon testleri, bileşen testleri |

> **Güvenlik Notu:** `xlsx` paketi yalnızca kullanıcı tarafından yerel olarak seçilen dosyaları okumak için kullanılır; formül çalıştırılmaz ve çıktı HTML olarak enjekte edilmez.

---

## 3. Hedef Klasör Yapısı

```text
portfolio-manager/
├── docs/                           # Aşama 1–3 referans dokümanları
├── public/                         # Statik varlıklar (ikon, favicon)
├── src/
│   ├── app/
│   │   ├── App.tsx                 # Router/ekran yöneticisi, global provider'lar
│   │   ├── container.ts            # Composition Root (DI)
│   │   └── main.tsx                # Vite giriş noktası
│   ├── domain/                     # SAF İŞ KURALLARI (React/Dexie/DOM/fetch YASAK)
│   │   ├── model/                  # 9 varlık tipi, Category, Currency, DecimalString
│   │   ├── errors/                 # DomainError, Warning, kod sabitleri, Result<T, E>
│   │   ├── math/                   # Decimal yardımcıları, yuvarlama/biçimlendirme kuralları
│   │   ├── ledger/                 # Kronolojik sıralama, nakit defteri, WAC & satış motoru
│   │   ├── valuation/              # Fiyat önceliği, FX dönüşümü, portföy & dağılım değerleme
│   │   ├── performance/            # Günlük snapshot üretici, eksik gün tespiti, TWR motoru
│   │   ├── validation/             # İşlem/kişi/araç/yedek iş kuralı kontrolleri
│   │   └── ports/                  # Repository, Provider, Clock, IdGenerator arayüzleri
│   ├── application/                # USE-CASE ORKESTRASYONU
│   │   ├── services/               # Person, Asset, Trade, Cash, Portfolio, Overview, Settings
│   │   ├── pricing/                # Fiyat yenileme, manuel override, kur senkronizasyonu
│   │   ├── snapshots/              # Uygulama açıkken günlük snapshot kaydetme akışı
│   │   ├── import-export/          # CSV/Excel sihirbazı, deduplication, JSON yedek/geri yükleme
│   │   └── seed/                   # Ahmet/Mehmet/Veli, başlangıç kataloğu, opsiyonel demo veri
│   ├── infrastructure/             # DIŞ SİSTEM ADAPTÖRLERİ
│   │   ├── persistence/
│   │   │   ├── db.ts               # Dexie şema tanımı ve sürümlendirme
│   │   │   ├── seed.ts             # İlk açılış idempotent seed yardımcısı
│   │   │   └── repositories/       # Dexie*Repository ve DexieBackupStore
│   │   ├── pricing/
│   │   │   ├── httpClient.ts       # Timeout, AbortController, sınırlı retry
│   │   │   ├── coinGeckoProvider.ts
│   │   │   ├── yahooFinanceProvider.ts
│   │   │   ├── tefasProvider.ts
│   │   │   ├── frankfurterFxProvider.ts
│   │   │   ├── tcmbFxProvider.ts
│   │   │   └── providerRouter.ts   # Kategori → sağlayıcı eşleştirmesi + fallback
│   │   ├── files/
│   │   │   ├── csvParser.ts        # PapaParse adaptörü
│   │   │   ├── excelParser.ts      # SheetJS adaptörü
│   │   │   └── jsonFileIO.ts       # Tarayıcı download/read adaptörü
│   │   └── system/
│   │       ├── uuidGenerator.ts    # crypto.randomUUID()
│   │       └── systemClock.ts      # Gerçek saat (testlerde sahte saat)
│   └── presentation/               # REACT ARAYÜZÜ
│       ├── components/             # Layout, Sidebar, TopBar, KPI Card, Badge, Modal, Table
│       ├── features/
│       │   ├── portfolio/          # Portföy & Genel Bakış, TWR Grafik, Dağılım, Varlık Tablosu
│       │   ├── transactions/       # İşlem Modalı ve İşlem Geçmişi ekranı
│       │   ├── people/             # Kişi Yönetimi ekranı
│       │   ├── assets/             # Yatırım Aracı Yönetimi & Manuel Fiyat düzenleme
│       │   ├── data-management/    # Excel/CSV sihirbazı, JSON Yedek/Geri Yükle, Demo Veri
│       │   └── settings/           # Ayarlar ekranı
│       ├── hooks/                  # Application servislerini çağıran state hook'ları
│       ├── styles/                 # Tailwind giriş dosyası, koyu/açık tema tokenları
│       └── utils/                  # Sayı/tarih görüntüleme yardımcıları (hesaplama yok)
├── tests/
│   ├── domain/                     # Saf finansal birim testleri (TS-001..TS-018)
│   ├── integration/                # Dexie + fake-indexeddb testleri (TS-019..TS-022)
│   ├── adapters/                   # Mock HTTP ile fiyat/kur adaptör testleri
│   ├── ui/                         # Temel bileşen ve akış testleri
│   └── fixtures/                   # Örnek CSV/JSON ve sabit senaryo verileri
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts                  # /api/yahoo, /api/tefas, /api/tcmb dev proxy tanımları
└── vitest.config.ts
```

---

## 4. Repository ve Sistem Port Arayüzleri (`src/domain/ports/`)

Tüm veri erişimi aşağıdaki arayüzler üzerinden yapılır; `application` katmanı `Dexie` sınıfını tanımaz.

```ts
export interface IPersonRepository {
  getAll(): Promise<Person[]>;
  getActive(): Promise<Person[]>;
  getById(id: string): Promise<Person | undefined>;
  save(person: Person): Promise<void>;
  update(person: Person): Promise<void>;
}

export interface IAssetRepository {
  getAll(): Promise<Asset[]>;
  getById(id: string): Promise<Asset | undefined>;
  getByCategory(category: AssetCategory): Promise<Asset[]>;
  getBySymbol(symbol: string, category: AssetCategory): Promise<Asset | undefined>;
  save(asset: Asset): Promise<void>;
  saveMany(assets: Asset[]): Promise<void>;
  update(asset: Asset): Promise<void>;
}

export interface ITransactionRepository {
  getAll(): Promise<Transaction[]>;
  getById(id: string): Promise<Transaction | undefined>;
  getByPersonId(personId: string): Promise<Transaction[]>;
  getByAssetId(assetId: string): Promise<Transaction[]>;
  findByImportHashes(hashes: string[]): Promise<Transaction[]>;
  save(tx: Transaction): Promise<void>;
  saveMany(txs: Transaction[]): Promise<void>;
  update(tx: Transaction): Promise<void>;
  delete(id: string): Promise<void>;
}

export interface ICashMovementRepository {
  getAll(): Promise<CashMovement[]>;
  getById(id: string): Promise<CashMovement | undefined>;
  getByPersonId(personId: string): Promise<CashMovement[]>;
  findByImportHashes(hashes: string[]): Promise<CashMovement[]>;
  save(movement: CashMovement): Promise<void>;
  saveMany(movements: CashMovement[]): Promise<void>;
  update(movement: CashMovement): Promise<void>;
  delete(id: string): Promise<void>;
}

export interface IMarketPriceRepository {
  getAll(): Promise<MarketPrice[]>;
  getByAssetId(assetId: string): Promise<MarketPrice | undefined>;
  upsertMany(prices: MarketPrice[]): Promise<void>;
}

export interface IPriceOverrideRepository {
  getAll(): Promise<PriceOverride[]>;
  getByAssetId(assetId: string): Promise<PriceOverride | undefined>;
  upsert(override: PriceOverride): Promise<void>;
  deleteByAssetId(assetId: string): Promise<void>;
}

export interface IExchangeRateRepository {
  getLatest(pair: 'USD/TRY'): Promise<ExchangeRate | undefined>;
  getByDate(pair: 'USD/TRY', date: string): Promise<ExchangeRate | undefined>;
  getAll(): Promise<ExchangeRate[]>;
  upsert(rate: ExchangeRate): Promise<void>;
  upsertMany(rates: ExchangeRate[]): Promise<void>;
}

export interface IPortfolioSnapshotRepository {
  getByScope(scopeId: string): Promise<PortfolioSnapshot[]>; // personId veya 'ALL'
  getByScopeAndDateRange(
    scopeId: string,
    fromDate: string,
    toDate: string
  ): Promise<PortfolioSnapshot[]>;
  upsert(snapshot: PortfolioSnapshot): Promise<void>;
  upsertMany(snapshots: PortfolioSnapshot[]): Promise<void>;
  deleteByScopeFromDate(scopeId: string, fromDate: string): Promise<void>;
}

export interface ISettingsRepository {
  get(): Promise<AppSettings>;
  save(settings: AppSettings): Promise<void>;
}

export interface IBackupStore {
  exportAll(): Promise<BackupDataPayload>;
  replaceAllAtomic(payload: BackupDataPayload): Promise<void>;
  clearAll(): Promise<void>;
}

export interface IClock {
  nowIso(): string;
  todayDate(): string; // YYYY-MM-DD (yerel saat dilimi, Europe/Istanbul varsayılan)
}

export interface IIdGenerator {
  nextId(): string; // UUID v4
}
```

---

## 5. Piyasa Fiyatı Adaptör Mimarisi ve Vite Dev Proxy

### 5.1. Sağlayıcı Port Arayüzleri

```ts
export interface PriceQuote {
  assetId: string;
  price: DecimalString;
  currency: Currency;
  source: string;       // 'COINGECKO' | 'YAHOO' | 'TEFAS' | 'TCMB' | 'FRANKFURTER'
  fetchedAt: string;    // ISO timestamp
}

export interface ProviderBatchResult<T> {
  quotes: T[];
  errors: Array<{
    targetId: string;
    code: 'TIMEOUT' | 'HTTP_ERROR' | 'PARSE_ERROR' | 'UNSUPPORTED_SYMBOL' | 'RATE_LIMITED';
    message: string;
  }>;
}

export interface IMarketPriceProvider {
  readonly id: string;
  readonly supportedCategories: ReadonlyArray<AssetCategory>;
  fetchQuotes(assets: Asset[]): Promise<ProviderBatchResult<PriceQuote>>;
}

export interface IExchangeRateProvider {
  readonly id: string;
  fetchLatestUsdTry(): Promise<ExchangeRate>;
  fetchHistoricalUsdTry?(date: string): Promise<ExchangeRate | null>;
}
```

### 5.2. Kategori → Sağlayıcı Eşleştirmesi ve CORS Stratejisi

| Kategori / Veri | Birincil Sağlayıcı | İkincil / Fallback | Erişim Yöntemi | Sembol Örneği |
|---|---|---|---|---|
| `CRYPTO` | **CoinGecko** (`/simple/price`) | Manuel Fiyat | Doğrudan tarayıcı (CORS açık) | `bitcoin`, `ethereum`, `solana` |
| `BIST` | **Yahoo Finance** | Manuel Fiyat | Vite Dev Proxy: `/api/yahoo` | `THYAO.IS`, `ASELS.IS` |
| `US_STOCK` | **Yahoo Finance** | Manuel Fiyat | Vite Dev Proxy: `/api/yahoo` | `AAPL`, `MSFT`, `VOO` |
| `PRECIOUS_METAL` | **Yahoo Finance** (`GC=F`, `SI=F` / gram dönüşümü) veya yerel altın kontratı | Manuel Fiyat | Vite Dev Proxy: `/api/yahoo` | `XAU`, `XAG`, `GAUTRY` |
| `FX` (`USD/TRY` vb.) | **Frankfurter** (güncel + tarihsel) | **TCMB** (`/api/tcmb`) → Manuel Kur | Doğrudan (Frankfurter) + Proxy (TCMB) | `USD/TRY`, `EUR/TRY` |
| `FUND` | **TEFAS** | Manuel Fiyat | Vite Dev Proxy: `/api/tefas` | `MAC`, `TI2`, `AFA` |

### 5.3. Vite Dev Proxy Tasarımı (`vite.config.ts`)

Geliştirme ortamında CORS engelini aşmak için Vite sunucusu yalnızca tanımlı 3 yolu yönlendirir:

| Yerel Uç Nokta | Hedef Servis | Notlar |
|---|---|---|
| `/api/yahoo/*` | `https://query1.finance.yahoo.com` | `changeOrigin: true`, `rewrite` ile `/api/yahoo` önekini kaldırır |
| `/api/tefas/*` | `https://www.tefas.gov.tr` | `changeOrigin: true`, gerekli başlıklar (User-Agent/Referer) yalnızca proxy içinde |
| `/api/tcmb/*` | `https://www.tcmb.gov.tr` | `changeOrigin: true`, `today.xml` günlük döviz kuru yedeği |

> **Üretim / Statik Yayın Notu:** Vite `server.proxy` yalnızca yerel geliştirme (`npm run dev`) ve önizleme yapılandırmasında çalışır. Uygulama statik bir host'a dağıtıldığında proxy arkasındaki kaynaklar (Yahoo/TEFAS/TCMB) erişilemezse sistem çökmez; `MarketPrice` son kayıtlı değerini **bayat (`STALE_PRICE`)** olarak korur ve kullanıcı manuel fiyat girebilir. İleride v2+ kapsamında ayrı bir serverless proxy/backend eklenebilir (MVP dışıdır).

### 5.4. Hata Toleransı ve Bayat Veri Politikası

- **Zaman Aşımı (Timeout):** Her HTTP isteğinde `AbortController` ile varsayılan `10.000 ms` timeout uygulanır.
- **Kısmi Başarı:** Bir kategoride veya tek bir sembolde hata oluşursa diğer kategorilerin/varlıkların güncellenmesi engellenmez; hata listesi üst barda ve ilgili satırda özetlenir.
- **Rate Limit & Cache:** Ardışık manuel "Yenile" tıklamalarında minimum `30 sn` bekleme/debounce uygulanır.
- **Öncelik ve Bayatlık:** Fiyat önceliği her zaman `1. PriceOverride (Manuel) → 2. Güncel MarketPrice → 3. Son kayıtlı MarketPrice (STALE_PRICE)` şeklindedir. Bir fiyatın `now - fetchedAt > settings.stalePriceMinutes` olması durumunda `STALE_PRICE` uyarısı üretilir.
- **Altın / Gümüş Birim Notu:** Gram altın (`GAUTRY`) gibi birimlerde ons (`USD/oz`) fiyatından `31.1034768` gram dönüşümü ve güncel `USD/TRY` kuru domain katmanında açık formülle hesaplanır; kur yoksa eksik kur uyarısı (`MISSING_EXCHANGE_RATE`) verilir.

---

## 6. Günlük Portföy Snapshot Orkestrasyonu

- Uygulama her açıldığında ve fiyatlar başarıyla yenilendiğinde `SnapshotService`, aktif her kişi için ve birleşik `'ALL'` kapsamı için o günün (`todayDate`) `PortfolioSnapshot` kaydını oluşturur veya günceller (`upsert`).
- Aynı gün içinde birden fazla güncelleme yapılırsa o günün kaydı en güncel değerle güncellenir (tarih + kapsam başına tek kayıt).
- Fiyat veya kur eksikse snapshot `isComplete = false` olarak işaretlenir; bu gün TWR hesabında eksiksiz dönem sayılmaz ve kullanıcıya bildirilir.
- Geçmiş tarihli bir işlem veya dış nakit hareketi eklendiğinde/düzenlendiğinde/silindiğinde, o tarihten sonraki etkilenen snapshot'lar yeniden değerlendirme veya `isComplete` işareti için işaretlenir; ilk sürümde geçmiş piyasa fiyatları indirilmediğinden geçmiş günlerin eksik portföy değerleri tahmin edilmez.

---

## 7. Bulut Senkronizasyonuna Hazırlık (v2+ Genişleme Noktaları)

MVP'de bulut senkronizasyonu **geliştirilmeyecektir**; ancak aşağıdaki yapısal kararlar sıfır yeniden yazımla v2+ geçişine zemin hazırlar:

1. **Evrensel UUID Kimlikleri:** Tüm kayıtlar istemcide `crypto.randomUUID()` ile benzersiz kimlik alır (auto-increment PK kullanılmaz).
2. **Zaman Damgaları:** Her kayıtta ISO-8601 UTC `createdAt` ve `updatedAt` alanları tutulur.
3. **Şema Sürümü:** IndexedDB sürümü ve `BackupEnvelopeV1.schemaVersion` açıkça sürümlendirilir.
4. **Soyut Veri Erişimi:** `IBackupStore` ve `I*Repository` arayüzleri sayesinde ileride `RemoteSyncRepository` veya hibrit adaptör eklenebilir; `domain` ve `presentation` katmanları değişmez.
5. **Yumuşak Silme:** Kişiler `isActive: false` ile korunur; işlem/nakit senkronizasyonu için gerekirse v2'de tombstone/sync-log alanı eklenebilir.

---

## 8. Güvenlik ve Gizlilik İlkeleri

- Tüm finansal veriler kullanıcının tarayıcısında (IndexedDB) yerel olarak saklanır; harici sunuculara portföy tutarları veya kişi bilgileri gönderilmez.
- Piyasa fiyatı servislerine yalnızca anonim sembol listeleri (`THYAO.IS`, `bitcoin` vb.) gönderilir.
- JSON geri yükleme öncesinde şema sürümü, tip ve referans bütünlüğü doğrulanır; doğrulama başarısız olursa mevcut veritabanına dokunulmaz.
- HTML enjeksiyonunu önlemek için kullanıcı girdileri (isim, sembol, not) React'in varsayılan escape mekanizmasıyla render edilir.
