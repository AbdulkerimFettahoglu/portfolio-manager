# Kodlama Standartları

Bu doküman, Aşama 4–8 kodlama fazında tüm geliştiriciler ve AI agent'ları için zorunlu TypeScript, katman izolasyonu, finansal kod güvenliği, hata yönetimi, isimlendirme ve commit/PR standartlarını tanımlar.

---

## 1. TypeScript Yapılandırma Standartları

`tsconfig.json` içinde aşağıdaki bayraklar zorunludur:

```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "exactOptionalPropertyTypes": false,
    "noFallthroughCasesInSwitch": true,
    "isolatedModules": true,
    "noEmit": true
  }
}
```

- `any` kullanımı **yasaktır**; bilinmeyen dış veriler (API cevabı, JSON yedek, CSV satırı) `unknown` olarak alınır ve `zod` ile daraltılır.
- Type assertion (`as Type`) yalnızca test fixture'larında veya `zod` doğrulaması sonrası istisnai durumlarda gerekçesiyle kullanılır.
- `src/domain/` ve `src/application/` içindeki tüm dışa aktarılan (exported) fonksiyonların parametre ve dönüş tipleri açıkça yazılır.

---

## 2. Katman İzolasyonu Kuralları

Mimari sınırlar [02-teknik-mimari.md](02-teknik-mimari.md) uyarınca ESLint `no-restricted-imports` (veya eşdeğer kural) ile zorlanır:

- **`src/domain/**`**:
  - İzin verilen dış paket: **yalnızca `decimal.js`**.
  - Yasak: `react`, `dexie`, `zod` (dış I/O için `application`/`infrastructure` katmanında kalır), `recharts`, `papaparse`, `xlsx`, `window`, `document`, `fetch`, `localStorage`, `crypto.randomUUID()` (ID ve saat `IIdGenerator` / `IClock` portlarıyla alınır).
- **`src/application/**`**:
  - `src/domain/**` ve `src/domain/ports/**` import edebilir.
  - `src/infrastructure/**` ve `src/presentation/**` import **edemez**.
- **`src/infrastructure/**`**:
  - Port arayüzlerini uygular; `src/presentation/**` import **edemez**.
- **`src/presentation/**`**:
  - `src/application/**` servislerini hook'lar aracılığıyla çağırır.
  - Doğrudan `dexie`, `fetch` veya `src/infrastructure/**` import **edemez**.
  - React bileşeni içinde WAC, K/Z, TWR veya kur dönüşüm formülü yazılmaz.

---

## 3. Finansal Kod Güvenliği Kuralları

1. **JS `number` ile para matematiği yasaktır:** `+`, `-`, `*`, `/` operatörleri parasal tutar, miktar, fiyat, komisyon veya döviz kuru üzerinde kullanılmaz. Yalnızca `FinanceDecimal` (`decimal.js`) metotları (`plus`, `minus`, `times`, `div`) kullanılır.
2. **Sıfıra bölme koruması:** Her `div(...)` çağrısından önce bölenin sıfır olmadığı açıkça kontrol edilir (`!denom.isZero()`).
3. **Saf ve deterministik domain fonksiyonları:** `src/domain/` fonksiyonları giriş parametrelerini mutate etmez (`ReadonlyArray`, yeni nesne/dizi dönüşü), aynı girdiyle her zaman aynı çıktıyı üretir.
4. **Eksik veri asla sıfıra çevrilmez:** `price ?? "0"` veya `rate ?? 1` gibi sessiz varsayılanlar **kesinlikle yasaktır**. Eksik veri `null` + açık kod (`MISSING_PRICE`, `MISSING_EXCHANGE_RATE`, `INSUFFICIENT_SNAPSHOT_DATA`) olarak döndürülür.
5. **Saat ve kimlik enjeksiyonu:** `new Date()` veya `Date.now()` domain ve application servislerinde doğrudan çağrılmaz; `IClock` portundan alınır.

---

## 4. Hata Modelleme ve Standart Kodlar

Beklenen iş kuralı hataları ve uyarılar `throw` etmek yerine `Result<T, DomainError>` tipiyle döndürülür:

```ts
export type DomainErrorCode =
  | 'NEGATIVE_HOLDING_ERROR'
  | 'INSUFFICIENT_CASH_ERROR'
  | 'MISSING_PRICE'
  | 'MISSING_EXCHANGE_RATE'
  | 'INSUFFICIENT_SNAPSHOT_DATA'
  | 'INVALID_SCHEMA_VERSION'
  | 'VALIDATION_ERROR';

export type DomainWarningCode =
  | 'NEGATIVE_CASH_WARNING'
  | 'STALE_PRICE'
  | 'MISSING_PRICE'
  | 'MISSING_EXCHANGE_RATE'
  | 'DUPLICATE_IMPORT_RECORD'
  | 'INSUFFICIENT_SNAPSHOT_DATA';

export interface DomainIssue<C extends string = string> {
  code: C;
  message: string;           // Türkçe kullanıcıya gösterilebilir özet mesaj
  context?: Record<string, string | number | boolean>;
}

export type Result<T, E = DomainIssue<DomainErrorCode>> =
  | { ok: true; value: T; warnings: DomainIssue<DomainWarningCode>[] }
  | { ok: false; error: E };
```

- Beklenmeyen teknik hatalar (IndexedDB kota hatası, ağ kesintisi) `infrastructure` katmanında yakalanır ve anlaşılır Türkçe mesajlarla üst katmana iletilir.

---

## 5. İsimlendirme ve Dil Kuralları

- **Kod tanımlayıcıları (İngilizce):** Değişken, fonksiyon, tip, dosya ve hata kodları İngilizce yazılır (`calculateWeightedAverageCost`, `strictCashMode`, `PortfolioSnapshot`).
- **UI metinleri ve dokümantasyon (Türkçe):** Kullanıcıya görünen tüm etiketler, butonlar, hata/uyarı mesajları ve `docs/` dosyaları sade, tutarlı Türkçe ile yazılır.
- **Dosya isimlendirme:**
  - Domain/Application/Infrastructure modülleri: `camelCase.ts` (`ledgerReplay.ts`, `coinGeckoProvider.ts`)
  - React bileşenleri: `PascalCase.tsx` (`PortfolioTable.tsx`, `TransactionModal.tsx`)
  - Test dosyaları: `*.test.ts` / `*.test.tsx` (`ledgerReplay.test.ts`)
  - Port arayüzleri: `I` önekiyle (`ITransactionRepository`, `IMarketPriceProvider`)
- **Sabitler:** `UPPER_SNAKE_CASE` (`DEFAULT_STALE_PRICE_MINUTES`, `GRAMS_PER_TROY_OUNCE`).

---

## 6. React ve UI Kod Standartları

- Finansal sayı içeren tüm tablo hücreleri ve KPI değerlerinde `tabular-nums` (`font-variant-numeric: tabular-nums`) sınıfı zorunludur.
- Pozitif ve negatif değerlerde yalnızca renk değil, işaret (`+` / `−`) de gösterilir (renk körlüğü erişilebilirliği).
- Yıkıcı işlemler (işlem silme, kişi pasife alma, JSON geri yükleme, veritabanı sıfırlama) her zaman onay penceresi (`ConfirmModal`) ister.
- `dangerouslySetInnerHTML` kullanımı yasaktır.
- Modal ve formlarda klavye erişilebilirliği (`Escape` ile kapanma, `label`–`input` bağlantısı, `aria-*` nitelikleri) sağlanır.

---

## 7. Commit ve PR Standartları

### Commit Formatı (Conventional Commits)
- `feat(domain): ağırlıklı ortalama maliyet hesaplayıcısı eklendi`
- `fix(pricing): CoinGecko timeout sonrası manuel fiyat korundu`
- `test(ledger): kısmi satış ve tam satış senaryoları doğrulandı`
- `docs(adr): ADR-0004 Vite proxy kararı eklendi`
- `refactor(ui): KPI kartları ortak bileşene taşındı`

### Görev / PR Kapanış Standardı
Her görev/PR tesliminde şunlar yer alır:
1. İlgili `TASK-*` ve `AC-*` referansları
2. Değişen dosyaların kısa özeti
3. Çalıştırılan doğrulama komutları ve sonuçları (`npm run typecheck`, `npm test`, `npm run build`)
4. Varsa bilinen sınırlamalar veya sonraki adıma bırakılan noktalar
