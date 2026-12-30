# Veri Modeli ve Veritabanı Tasarımı

Bu doküman, [Genel Proje Özeti v1.0](../README.md) Bölüm 8 ve Bölüm 9 doğrultusunda 9 temel veri varlığının şemalarını, ilişkilerini, IndexedDB (Dexie) indeks ve migration stratejisini, tekrar içe aktarma kontrolünü, JSON yedekleme formatını ve başlangıç verilerini tanımlar.

İlgili ADR'ler: [ADR-0002](adr/0002-indexeddb-dexie-ve-repository-pattern.md), [ADR-0003](adr/0003-ondalik-hassasiyet-decimal-js-ve-kronolojik-hesaplama.md), [ADR-0005](adr/0005-nakit-kontrol-politikasi-ve-para-birimi-kapsami.md).

---

## 1. Ortak Temel Tipler

```ts
/** UUID v4 benzersiz kimlik */
export type EntityId = string;

/** Decimal.js ile işlenen kesin ondalık sayı gösterimi (örn: "12540.75", "0.00452100") */
export type DecimalString = string;

/** ISO-8601 UTC zaman damgası (örn: "2026-12-30T19:16:43.000Z") */
export type IsoTimestamp = string;

/** ISO-8601 takvim tarihi (örn: "2026-12-30") */
export type IsoDate = string;

/** İlk sürümde desteklenen işlem ve nakit para birimleri */
export type Currency = 'TRY' | 'USD';

/** İlk sürümde desteklenen 6 yatırım aracı kategorisi */
export type AssetCategory =
  | 'CRYPTO'
  | 'BIST'
  | 'US_STOCK'
  | 'PRECIOUS_METAL'
  | 'FX'
  | 'FUND';

/** Dağılım grafiğinde nakdi de göstermek için genişletilmiş kategori */
export type AllocationCategory = AssetCategory | 'CASH';

export type TransactionType = 'BUY' | 'SELL';
export type CashMovementType = 'DEPOSIT' | 'WITHDRAWAL';
export type ThemeMode = 'dark' | 'light';
export type FxPair = 'USD/TRY';
```

> **Ondalık Kuralı:** Finansal tutar, miktar, fiyat, komisyon ve döviz kurları IndexedDB'de ve JSON yedeklerinde JS `number` olarak değil **`DecimalString`** olarak saklanır. Tüm matematiksel işlemler `src/domain/math/` üzerinden `decimal.js` ile yapılır.

---

## 2. Varlık İlişki Diyagramı (ER Diagram)

```mermaid
erDiagram
    PERSON ||--o{ TRANSACTION : "yapar"
    PERSON ||--o{ CASH_MOVEMENT : "gerceklestirir"
    PERSON ||--o{ PORTFOLIO_SNAPSHOT : "sahiptir"
    ASSET ||--o{ TRANSACTION : "konu olur"
    ASSET ||--o| MARKET_PRICE : "guncel fiyat"
    ASSET ||--o| PRICE_OVERRIDE : "manuel fiyat"
    EXCHANGE_RATE ||--o{ TRANSACTION : "tarihsel kur referansi"
    EXCHANGE_RATE ||--o{ CASH_MOVEMENT : "tarihsel kur referansi"

    PERSON {
        string id PK
        string name
        boolean isActive
        string createdAt
        string updatedAt
    }

    ASSET {
        string id PK
        string symbol
        string name
        string category
        string quoteCurrency
        boolean isBuiltIn
        boolean isActive
        string createdAt
        string updatedAt
    }

    TRANSACTION {
        string id PK
        string personId FK
        string assetId FK
        string type
        string date
        number sequence
        string quantity
        string unitPrice
        string currency
        string fee
        string feeCurrency
        string exchangeRateAtTx
        string importHash
    }

    CASH_MOVEMENT {
        string id PK
        string personId FK
        string type
        string date
        number sequence
        string amount
        string currency
        string exchangeRateAtTx
        string importHash
    }

    MARKET_PRICE {
        string id PK
        string assetId FK
        string price
        string currency
        string source
        string fetchedAt
    }

    PRICE_OVERRIDE {
        string id PK
        string assetId FK
        string price
        string currency
        string note
    }

    EXCHANGE_RATE {
        string id PK
        string pair
        string date
        string rate
        string source
        boolean isHistorical
    }

    PORTFOLIO_SNAPSHOT {
        string id PK
        string scopeId
        string date
        string totalValueTry
        string totalValueUsd
        string fxRateUsed
        boolean isComplete
    }

    APP_SETTINGS {
        string id PK
        string displayCurrency
        string theme
        boolean strictCashMode
        number stalePriceMinutes
        number schemaVersion
    }
```

---

## 3. Dokuz Temel Varlığın Şemaları

### 3.1. `Person` (Portföy Sahibi)

```ts
export interface Person {
  id: EntityId;
  name: string;           // Trim edilmiş, boş olamaz, 1–60 karakter, aktifler içinde benzersiz
  isActive: boolean;      // Soft delete bayrağı (false = pasif)
  createdAt: IsoTimestamp;
  updatedAt: IsoTimestamp;
}
```

- **Soft Delete Kuralı:** Kişi fiziksel olarak silinmez. `isActive = false` yapıldığında aktif portföy sekmelerinden ve Genel Bakış toplamlarından çıkarılır; tüm `Transaction`, `CashMovement` ve `PortfolioSnapshot` kayıtları korunur.
- **Yeniden Aktifleştirme:** `isActive = true` yapıldığında tüm geçmiş verileriyle sekmelere ve Genel Bakış'a geri döner.

### 3.2. `Asset` (Yatırım Aracı)

```ts
export interface ProviderSymbolMap {
  coingecko?: string;     // örn: "bitcoin"
  yahoo?: string;         // örn: "THYAO.IS", "AAPL", "GC=F"
  tefas?: string;         // örn: "MAC"
  frankfurter?: string;   // örn: "EUR"
  tcmb?: string;          // örn: "EUR"
}

export interface Asset {
  id: EntityId;
  symbol: string;         // Büyük harf, örn: "BTC", "THYAO", "AAPL", "GAUTRY", "EUR", "MAC"
  name: string;           // Görünen ad, örn: "Bitcoin", "Türk Hava Yolları"
  category: AssetCategory;
  quoteCurrency: Currency; // Fiyatın kote edildiği para birimi ('TRY' | 'USD')
  unitLabel?: string;     // örn: "adet", "gram", "pay", "BTC"
  isBuiltIn: boolean;     // Başlangıç kataloğu mu yoksa kullanıcı tanımlı mı
  providerSymbolMap: ProviderSymbolMap;
  isActive: boolean;      // Pasif araç yeni işlem seçicisinde gizlenir, geçmişi korunur
  createdAt: IsoTimestamp;
  updatedAt: IsoTimestamp;
}
```

- **Benzersizlik Kuralı:** `(category, symbol)` çifti büyük/küçük harf duyarsız olarak benzersizdir.

### 3.3. `Transaction` (Alış / Satış İşlemleri)

```ts
export interface Transaction {
  id: EntityId;
  personId: EntityId;
  assetId: EntityId;
  type: TransactionType;          // 'BUY' | 'SELL'
  date: IsoDate;                  // Finansal işlem tarihi (YYYY-MM-DD)
  sequence: number;               // Aynı gün/tür içi sıralama tam sayısı (>= 0)
  quantity: DecimalString;        // > 0
  unitPrice: DecimalString;       // > 0
  currency: Currency;             // İşlem para birimi ('TRY' | 'USD')
  fee: DecimalString;             // >= 0 (yoksa "0")
  feeCurrency: Currency;          // Komisyon para birimi ('TRY' | 'USD')
  exchangeRateAtTx?: DecimalString; // İşlem tarihindeki USD/TRY kuru (1 USD = X TRY)
  note: string;                   // İsteğe bağlı not (boş string olabilir)
  importHash?: string;            // Excel/CSV tekrar aktarım engelleme hash'i
  createdAt: IsoTimestamp;
  updatedAt: IsoTimestamp;
}
```

- **Kur Zorunluluğu:** `feeCurrency !== currency` ve `fee > 0` ise `exchangeRateAtTx` (veya aynı tarihli `ExchangeRate` kaydı) zorunludur. Gösterim para birimi dönüşümünde de tarihsel kur yoksa `MISSING_EXCHANGE_RATE` bildirilir.

### 3.4. `CashMovement` (Para Yatırma / Çekme)

```ts
export interface CashMovement {
  id: EntityId;
  personId: EntityId;
  type: CashMovementType;         // 'DEPOSIT' | 'WITHDRAWAL'
  date: IsoDate;                  // Finansal hareket tarihi (YYYY-MM-DD)
  sequence: number;               // Aynı gün/tür içi sıralama tam sayısı (>= 0)
  amount: DecimalString;          // > 0
  currency: Currency;             // 'TRY' | 'USD'
  exchangeRateAtTx?: DecimalString; // İşlem tarihindeki USD/TRY kuru (1 USD = X TRY)
  note: string;
  importHash?: string;
  createdAt: IsoTimestamp;
  updatedAt: IsoTimestamp;
}
```

### 3.5. `MarketPrice` (Otomatik Piyasa Fiyatları)

```ts
export interface MarketPrice {
  id: EntityId;
  assetId: EntityId;              // Asset başına en fazla 1 güncel/son kayıt
  price: DecimalString;           // > 0
  currency: Currency;
  source: string;                 // 'COINGECKO' | 'YAHOO' | 'TEFAS' | 'TCMB' | 'FRANKFURTER'
  fetchedAt: IsoTimestamp;        // Sağlayıcıdan alındığı an
  updatedAt: IsoTimestamp;
}
```

### 3.6. `PriceOverride` (Manuel Fiyatlar)

```ts
export interface PriceOverride {
  id: EntityId;
  assetId: EntityId;              // Asset başına en fazla 1 aktif manuel fiyat
  price: DecimalString;           // > 0
  currency: Currency;
  note?: string;                  // Neden manuel girildiğine dair kısa açıklama
  createdAt: IsoTimestamp;
  updatedAt: IsoTimestamp;
}
```

- **Öncelik Kuralı:** `PriceOverride` kaydı varsa otomatik fiyatın önüne geçer. Silindiğinde sistem otomatik olarak `MarketPrice` kaydına döner.

### 3.7. `ExchangeRate` (Döviz Kurları)

```ts
export interface ExchangeRate {
  id: EntityId;
  pair: FxPair;                   // İlk sürümde 'USD/TRY' (1 USD = rate TRY)
  date: IsoDate;                  // YYYY-MM-DD
  rate: DecimalString;            // > 0
  source: 'AUTO' | 'MANUAL';
  providerName?: string;          // 'FRANKFURTER' | 'TCMB' | 'YAHOO' | 'USER'
  isHistorical: boolean;          // Geçmiş tarihli kayıt mı
  fetchedAt: IsoTimestamp;
  updatedAt: IsoTimestamp;
}
```

- **Tekillik:** `(pair, date, source)` veya etkin kur çözünürlüğünde aynı gün için `MANUAL` kayıt `AUTO` kaydın önüne geçer.

### 3.8. `PortfolioSnapshot` (Günlük Portföy Kayıtları)

```ts
export interface PriceFreshnessSummary {
  totalHeldAssets: number;
  freshCount: number;
  staleCount: number;
  manualCount: number;
  missingCount: number;
  missingFxCount: number;
}

export interface PortfolioSnapshot {
  id: EntityId;
  scopeId: EntityId | 'ALL';      // Kişi UUID'si veya birleşik Genel Bakış ('ALL')
  date: IsoDate;                  // YYYY-MM-DD
  totalValueTry: DecimalString | null;
  totalValueUsd: DecimalString | null;
  cashTry: DecimalString;
  cashUsd: DecimalString;
  netExternalCashFlowTry: DecimalString | null; // O günkü dış (DEPOSIT - WITHDRAWAL) TRY karşılığı
  netExternalCashFlowUsd: DecimalString | null; // O günkü dış (DEPOSIT - WITHDRAWAL) USD karşılığı
  fxRateUsed: DecimalString | null;             // Snapshot anındaki USD/TRY kuru
  priceFreshnessSummary: PriceFreshnessSummary;
  isComplete: boolean;            // missingCount === 0 && missingFxCount === 0 && fxRateUsed !== null
  includedPersonIds: EntityId[];  // Özellikle 'ALL' için o gün dahil edilen aktif kişiler
  createdAt: IsoTimestamp;
  updatedAt: IsoTimestamp;
}
```

### 3.9. `AppSettings` (Uygulama Ayarları)

```ts
export interface AppSettings {
  id: 'default';                  // Tekil ayar kaydı
  displayCurrency: Currency;      // Varsayılan: 'TRY'
  theme: ThemeMode;               // Varsayılan: 'dark'
  strictCashMode: boolean;        // Varsayılan: false (true = negatif nakit engellenir)
  stalePriceMinutes: number;      // Varsayılan: 60 (1–10080 arası)
  schemaVersion: number;          // Güncel: 1
  updatedAt: IsoTimestamp;
}
```

---

## 4. IndexedDB (Dexie) Şeması ve İndeks Stratejisi

Veritabanı adı: `PortfolioManagerDB`

```ts
// src/infrastructure/persistence/db.ts — Hedef Dexie v1 şema tanımı
db.version(1).stores({
  persons: 'id, isActive, name',
  assets: 'id, category, symbol, &[category+symbol], isActive',
  transactions: 'id, personId, assetId, type, date, [personId+date], [assetId+date], importHash',
  cashMovements: 'id, personId, type, date, [personId+date], importHash',
  marketPrices: 'id, &assetId, fetchedAt',
  priceOverrides: 'id, &assetId',
  exchangeRates: 'id, pair, date, [pair+date], source',
  portfolioSnapshots: 'id, scopeId, date, &[scopeId+date]',
  settings: 'id',
});
```

### İndeks Seçim Gerekçeleri

- `&[category+symbol]`: Aynı kategoride aynı sembolün mükerrer açılmasını veritabanı seviyesinde engeller.
- `[personId+date]`: Kişi bazlı kronolojik hesaplama ve tarih aralığı filtrelerini hızlandırır.
- `[assetId+date]`: Bir yatırım aracının geçmiş hareketlerini ve silme/değişiklik etkisini hızlı sorgular.
- `importHash`: Excel/CSV içe aktarmada mükerrer kayıt kontrolünü tek sorguda (`anyOf`) yapar.
- `&assetId` (`marketPrices`, `priceOverrides`): Araç başına tek güncel otomatik ve tek aktif manuel fiyat kuralını garanti eder.
- `&[scopeId+date]` (`portfolioSnapshots`): Kişi (veya `'ALL'`) ve gün başına tek snapshot kuralını zorlar.

### Migration Politikası

1. Şema değişikliklerinde `db.version(N)` asla silinmez; yeni `db.version(N + 1).stores(...).upgrade(tx => ...)` eklenir.
2. Her şema artışı aynı zamanda `AppSettings.schemaVersion` ve `BackupEnvelope.schemaVersion` ile senkronize edilir.
3. Geri yükleme (`restore`) sırasında eski sürüm yedek dosyaları varsa tanımlı migration dönüştürücüsünden geçirilir; bilinmeyen/daha yeni sürüm yedekler `INVALID_SCHEMA_VERSION` ile reddedilir.
4. Şema değişiklikleri [01-agent-organizasyonu.md](01-agent-organizasyonu.md) **G2** insan onay kapısına tabidir.

---

## 5. Tekrar İçe Aktarma Önleme (`importHash`)

Excel/CSV içe aktarma sırasında aynı satırın iki kez kaydedilmesini önlemek için deterministik bir hash üretilir (Web Crypto API veya saf SHA-256 yardımcı fonksiyonu):

```text
Transaction importHash:
  sha256(normalize([
    personId,
    assetId,
    type,
    date,
    decimalNormalize(quantity),
    decimalNormalize(unitPrice),
    currency,
    decimalNormalize(fee),
    feeCurrency,
    note.trim().toLowerCase()
  ].join('|')))

CashMovement importHash:
  sha256(normalize([
    personId,
    type,
    date,
    decimalNormalize(amount),
    currency,
    note.trim().toLowerCase()
  ].join('|')))
```

- `decimalNormalize`: `"100.50"` ve `"100.5"` aynı kanonik biçime (`"100.5"`) indirgenir.
- Aynı CSV dosyası içinde birebir aynı iki gerçek işlem varsa kullanıcı önizleme ekranında `DUPLICATE_IMPORT_RECORD` uyarısını görür; varsayılan olarak atlanır ancak dosya-içi mükerrerler (veritabanında henüz olmayanlar) kullanıcı isterse açık onay ile dahil edilebilir.

---

## 6. Veri Bütünlüğü ve Yeniden Hesaplama Modeli

Veritabanında **türetilmiş bakiye/maliyet tablosu tutulmaz**. Varlık miktarları, ağırlıklı ortalama maliyet, nakit bakiyeleri, gerçekleşmiş ve gerçekleşmemiş K/Z değerleri her zaman kronolojik `Transaction` + `CashMovement` geçmişinden yeniden hesaplanır.

Bir işlem eklendiğinde, düzenlendiğinde veya silindiğinde:
1. Aday yeni işlem seti bellekte kronolojik sıraya dizilir (`04-finansal-hesaplama-kurallari.md`).
2. `replayLedger()` simülasyonu çalıştırılır.
3. Herhangi bir noktada varlık miktarı `< 0` olursa işlem **reddedilir** (`NEGATIVE_HOLDING_ERROR`) ve DB'ye yazılmaz.
4. `strictCashMode === true` iken nakit `< 0` olursa işlem **reddedilir** (`INSUFFICIENT_CASH_ERROR`).
5. `strictCashMode === false` iken nakit `< 0` olursa kullanıcıya `NEGATIVE_CASH_WARNING` döndürülür; işlem onaylanarak kaydedilebilir.
6. Yazma işlemi Dexie `transaction('rw', ...)` ile atomik olarak gerçekleştirilir.

---

## 7. JSON Yedekleme Şeması (`BackupEnvelopeV1`)

```ts
export interface BackupDataPayload {
  persons: Person[];
  assets: Asset[];
  transactions: Transaction[];
  cashMovements: CashMovement[];
  marketPrices: MarketPrice[];
  priceOverrides: PriceOverride[];
  exchangeRates: ExchangeRate[];
  portfolioSnapshots: PortfolioSnapshot[];
  settings: AppSettings;
}

export interface BackupEnvelopeV1 {
  format: 'portfolio-manager-backup';
  schemaVersion: 1;
  appVersion: string;             // örn: "1.0.0"
  exportedAt: IsoTimestamp;
  counts: {
    persons: number;
    assets: number;
    transactions: number;
    cashMovements: number;
    marketPrices: number;
    priceOverrides: number;
    exchangeRates: number;
    portfolioSnapshots: number;
  };
  data: BackupDataPayload;
}
```

### Geri Yükleme Doğrulama Adımları
1. JSON sözdizimi ve `format === 'portfolio-manager-backup'` kontrolü.
2. `schemaVersion` uyumluluk kontrolü (uyumsuzsa `INVALID_SCHEMA_VERSION`).
3. Tüm varlık dizilerinin `zod` şema doğrulaması (UUID, tarih, pozitif `DecimalString`, geçerli `Currency`/`AssetCategory`).
4. Referans bütünlüğü kontrolü: her `transaction.personId` / `cashMovement.personId` `persons` içinde, her `transaction.assetId` / `marketPrice.assetId` / `priceOverride.assetId` `assets` içinde mevcut olmalıdır.
5. Mevcut DB kayıt sayıları ile yedekteki kayıt sayılarının karşılaştırmalı önizlemesinin kullanıcıya gösterilmesi ve açık onay alınması.
6. `IBackupStore.replaceAllAtomic(payload)` ile tek atomik transaction içinde değiştirme.

---

## 8. Başlangıç (Seed) Verisi ve Opsiyonel Demo Veri

### 8.1. İlk Açılış Otomatik Seed (Idempotent)

Veritabanı boşken uygulama ilk açıldığında yalnızca aşağıdaki kayıtlar oluşturulur:

- **Kişiler (boş portföylerle):** `Ahmet`, `Mehmet`, `Veli` (`isActive: true`).
- **Ayarlar:** `displayCurrency: 'TRY'`, `theme: 'dark'`, `strictCashMode: false`, `stalePriceMinutes: 60`, `schemaVersion: 1`.
- **Hazır Yatırım Aracı Kataloğu (6 kategori):**

| Kategori | Örnek Başlangıç Araçları | `quoteCurrency` | Sağlayıcı Eşleşmesi |
|---|---|---|---|
| `CRYPTO` | `BTC` (Bitcoin), `ETH` (Ethereum), `SOL` (Solana) | `USD` | `coingecko: 'bitcoin'`, `'ethereum'`, `'solana'` |
| `BIST` | `THYAO`, `ASELS`, `TUPRS`, `BIMAS` | `TRY` | `yahoo: 'THYAO.IS'` vb. |
| `US_STOCK` | `AAPL`, `MSFT`, `NVDA`, `VOO` | `USD` | `yahoo: 'AAPL'` vb. |
| `PRECIOUS_METAL` | `GAUTRY` (Gram Altın TRY), `XAU` (Ons Altın USD), `XAG` (Ons Gümüş USD) | `TRY` / `USD` | `yahoo: 'GC=F'`, `'SI=F'` |
| `FX` | `EUR` (Euro) | `TRY` | `frankfurter: 'EUR'`, `tcmb: 'EUR'` |
| `FUND` | `MAC` (Marmara Capital Hisse), `TI2` (İş Portföy Para Piyasası), `AFA` (Ak Portföy Amerika Yabancı Hisse) | `TRY` | `tefas: 'MAC'` vb. |

> **Not:** `USD` ve `TRY` nakit bakiyeleri `CashMovement` ve `Transaction` üzerinden takip edildiği için ayrıca yatırım aracı (`Asset`) olarak nakit eklenmez; yalnızca `EUR` gibi elde tutulan yabancı döviz varlıkları `FX` kategorisinde yer alabilir.

### 8.2. İsteğe Bağlı "Demo Veri Yükle" Paketi

Veri Yönetimi ekranında yer alan **"Demo Veri Yükle"** butonu (mevcut veriler boş değilse kullanıcı onayıyla) Ahmet, Mehmet ve Veli için:
- Geçmiş tarihli `DEPOSIT`, `BUY`, `SELL`, `WITHDRAWAL` kayıtları
- Farklı para birimlerinde (`TRY` ve `USD`) örnek işlemler ve komisyonlar
- Örnek `MarketPrice`, `PriceOverride`, `ExchangeRate` kayıtları
- TWR grafiğinin hemen incelenebilmesi için ardışık 14 günlük örnek `PortfolioSnapshot` serisi

yükler.
