# Finansal Hesaplama Kuralları

Bu doküman, uygulamanın en kritik katmanı olan `src/domain/` finansal motorunun kesin matematiksel kurallarını, ondalık hassasiyet politikasını, kronolojik sıralamayı, çoklu para birimi dönüşümlerini, TWR yöntemini ve elle doğrulanmış sayısal örnekleri tanımlar.

İlgili ADR'ler: [ADR-0003](adr/0003-ondalik-hassasiyet-decimal-js-ve-kronolojik-hesaplama.md), [ADR-0005](adr/0005-nakit-kontrol-politikasi-ve-para-birimi-kapsami.md), [ADR-0006](adr/0006-twr-ve-gunluk-snapshot-veri-yeterliligi.md).

---

## 1. Hassasiyet ve Yuvarlama Politikası

### 1.1. İç Hesaplama Hassasiyeti (`decimal.js`)

```ts
import Decimal from 'decimal.js';

export const FinanceDecimal = Decimal.clone({
  precision: 28,
  rounding: Decimal.ROUND_HALF_UP,
  toExpNeg: -18,
  toExpPos: 28,
});
```

- **Kural 1:** İç hesaplamalarda ara sonuçlar **asla yuvarlanmaz**. Yuvarlama yalnızca kullanıcı arayüzünde gösterim anında yapılır.
- **Kural 2:** `quantity`, `unitPrice`, `fee`, `amount`, `exchangeRate` değerleri DB'de ve domain sınırlarında `DecimalString` olarak taşınır.
- **Kural 3:** Sıfıra eşitlik / negatiflik kontrolleri `value.isZero()`, `value.isNegative()`, `value.lessThan(0)` ile yapılır.

### 1.2. UI Gösterim Yuvarlama Kuralları

| Değer Türü | Ondalık Hane | Örnek (`tr-TR` biçimi) |
|---|---|---|
| Parasal tutar (`TRY` / `USD`) | 2 hane (sabit) | `125.430,50 ₺`, `3.250,00 USD` |
| Kripto miktarı (`CRYPTO`) | En fazla 8 hane (sondaki sıfırlar atılır) | `0,05432100` → `0,054321` |
| Hisse / Altın / Döviz / Fon miktarı | En fazla 6 hane (tam sayıysa 0 hane) | `100`, `12,5045` |
| Birim fiyat (kripto küçük fiyatlar) | `>= 1` ise 2–4 hane, `< 1` ise en fazla 6 anlamlı hane | `0,000412` |
| Döviz kuru (`USD/TRY`) | 4 hane | `34,5000` |
| Yüzde / Getiri oranı | 2 hane | `%+12,45`, `%-3,20` |

> **Sıfır Gösterme Yasağı:** Eksik fiyat veya eksik kur nedeniyle hesaplanamayan değerler UI'da `0` veya `%0,00` olarak **gösterilmez**; `—` ve ilgili rozet (`Fiyat eksik` / `Kur eksik` / `Yetersiz veri`) gösterilir.

---

## 2. Deterministik Kronolojik Sıralama

Tüm `Transaction` ve `CashMovement` kayıtları tek bir birleşik olay akışında (ledger) aşağıdaki kesin sırayla işlenir:

1. `date ASC` (ISO `YYYY-MM-DD`, örn. `"2026-01-15"` < `"2026-01-16"`)
2. **Aynı gün içi işlem türü önceliği:**
   - `DEPOSIT` → `1`
   - `BUY` → `2`
   - `SELL` → `3`
   - `WITHDRAWAL` → `4`
3. `sequence ASC` (kullanıcı / import sıra numarası)
4. `createdAt ASC` (ISO timestamp)
5. `id ASC` (tam determinizm için UUID bağ kırıcı)

**Gerekçe:** Aynı gün yatırılan parayla alış yapılması veya aynı gün alınan varlığın satılması durumunda yapay negatif nakit/negatif varlık hatası oluşmaz.

---

## 3. Komisyon ve Çapraz Para Birimi Kuralları

Bir `Transaction` kaydının komisyonu (`fee`), işlem para biriminden (`currency`) farklı bir para biriminde (`feeCurrency`) ödenmiş olabilir (örneğin ABD hissesi alırken `TRY` komisyon ödenmesi).

- **Aynı para birimi (`feeCurrency === currency`):**
  $$\text{feeInTxCurrency} = \text{fee}$$
- **Farklı para birimi (`feeCurrency !== currency` ve `fee > 0`):**
  İşlem tarihindeki etkin `USD/TRY` kuru ($R_{\text{tx}}$, yani `1 USD = R TRY`) çözülür:
  - `USD → TRY`: $\text{feeInTxCurrency} = \text{fee} \times R_{\text{tx}}$
  - `TRY → USD`: $\text{feeInTxCurrency} = \text{fee} / R_{\text{tx}}$
  - Kur bulunamazsa: **`MISSING_EXCHANGE_RATE`** hatası döndürülür, tahmin üretilmez.

**Nakit Etkisi:** Komisyon, **gerçekten ödendiği para biriminin (`feeCurrency`)** nakit bakiyesinden düşülür:
- `BUY`: `cash[currency] -= quantity * unitPrice`, `cash[feeCurrency] -= fee`
- `SELL`: `cash[currency] += quantity * unitPrice`, `cash[feeCurrency] -= fee`

(Aynı para birimindeyse sonuç doğrudan `cash[currency] -= (quantity * unitPrice + fee)` veya `cash[currency] += (quantity * unitPrice - fee)` olur.)

---

## 4. Ağırlıklı Ortalama Maliyet (WAC) ve Kâr/Zarar Formülleri

Her `(personId, assetId)` çifti için bağımsız olarak takip edilen pozisyon durumu:
- `qty`: Elde tutulan miktar (başlangıç `0`)
- `totalCost`: Pozisyonun işlem para birimindeki (`quoteCurrency` / maliyet para birimi) toplam maliyeti (başlangıç `0`)
- `avgCost`: Ağırlıklı ortalama birim maliyet (`qty > 0` ise `totalCost / qty`, değilse `0`)
- `realizedPnlByCurrency`: Gerçekleşmiş kâr/zarar birikimi (`TRY` ve `USD` ayrı)

### 4.1. Alış (`BUY`)

$$\text{grossBuy} = q \times p$$
$$\text{buyCost} = \text{grossBuy} + \text{feeInTxCurrency}$$
$$\text{qty}_{\text{yeni}} = \text{qty}_{\text{eski}} + q$$
$$\text{totalCost}_{\text{yeni}} = \text{totalCost}_{\text{eski}} + \text{buyCost}$$
$$\text{avgCost}_{\text{yeni}} = \frac{\text{totalCost}_{\text{yeni}}}{\text{qty}_{\text{yeni}}}$$

### 4.2. Satış (`SELL`)

1. **Negatif Varlık Kontrolü (Her zaman Hard Block):**
   Eğer $q > \text{qty}_{\text{eski}}$ ise işlem reddedilir: **`NEGATIVE_HOLDING_ERROR`**.
2. **Satış Maliyeti ve Net Gelir:**
   $$\text{costOfSold} = q \times \text{avgCost}_{\text{eski}}$$
   $$\text{netProceeds} = (q \times p) - \text{feeInTxCurrency}$$
   $$\text{realizedPnl} = \text{netProceeds} - \text{costOfSold}$$
3. **Kalan Pozisyon:**
   $$\text{qty}_{\text{yeni}} = \text{qty}_{\text{eski}} - q$$
   - Eğer $\text{qty}_{\text{yeni}} = 0$ (tam satış):
     $$\text{totalCost}_{\text{yeni}} = 0, \quad \text{avgCost}_{\text{yeni}} = 0$$
     *(Sonraki yeni alışta ortalama maliyet sıfırdan başlar.)*
   - Eğer $\text{qty}_{\text{yeni}} > 0$ (kısmi satış):
     $$\text{totalCost}_{\text{yeni}} = \text{totalCost}_{\text{eski}} - \text{costOfSold}$$
     *(Ağırlıklı ortalama birim maliyet $\text{avgCost}$ kısmi satışta değişmez.)*

### 4.3. Gerçekleşmemiş Kâr/Zarar

Elde tutulan pozisyon ($\text{qty} > 0$) ve etkin güncel fiyat ($P_{\text{güncel}}$) varsa:

$$\text{marketValue} = \text{qty} \times P_{\text{güncel}}$$
$$\text{unrealizedPnl} = \text{marketValue} - \text{totalCost}$$
$$\text{unrealizedPnlPct} = \begin{cases} \frac{\text{unrealizedPnl}}{\text{totalCost}} \times 100 & \text{totalCost} > 0 \\ \text{null} & \text{aksi halde} \end{cases}$$

Etkin fiyat yoksa `marketValue`, `unrealizedPnl` ve `unrealizedPnlPct` **`null`** döner (`MISSING_PRICE`).

> **Farklı İşlem Para Birimi Notu:** Bir varlık ilk sürümde tek bir `quoteCurrency` (`TRY` veya `USD`) ile izlenir. Eğer aynı varlıkta tarihsel olarak farklı para biriminde işlem girilmişse maliyet dönüşümü ilgili işlem tarihinin `USD/TRY` kuru üzerinden `quoteCurrency` tabanına indirgenir; kur yoksa `MISSING_EXCHANGE_RATE` bildirilir.

---

## 5. Nakit Defteri ve Negatif Kontrol Kuralları

Her kişi için `cash['TRY']` ve `cash['USD']` ayrı defterlerdir:

| Olay | `cash[currency]` Etkisi | `cash[feeCurrency]` Etkisi | Dış Sermaye (`netCapital`) Etkisi |
|---|---|---|---|
| `DEPOSIT` | `+amount` | — | `+amount` |
| `WITHDRAWAL` | `-amount` | — | `-amount` |
| `BUY` | `-(quantity * unitPrice)` | `-fee` | `0` (iç dönüşüm) |
| `SELL` | `+(quantity * unitPrice)` | `-fee` | `0` (iç dönüşüm) |

### Negatif Bakiye Politikası

| Durum | `strictCashMode = false` (Varsayılan) | `strictCashMode = true` |
|---|---|---|
| Herhangi bir anda `holdingQty < 0` | **Engellenir** (`NEGATIVE_HOLDING_ERROR`) | **Engellenir** (`NEGATIVE_HOLDING_ERROR`) |
| Herhangi bir anda `cash[c] < 0` | **Uyarı verilir** (`NEGATIVE_CASH_WARNING`), işlem kaydedilebilir | **Engellenir** (`INSUFFICIENT_CASH_ERROR`) |

---

## 6. Fiyat Önceliği ve Bayatlık Kuralları

Bir yatırım aracının etkin fiyatı `resolveEffectivePrice(asset, override, marketPrice, now, staleMinutes)` fonksiyonu ile belirlenir:

1. **`PriceOverride` varsa:** Kaynak `'MANUAL'`, `isStale = false`, öncelik 1.
2. **`MarketPrice` varsa ve `(now - fetchedAt) <= stalePriceMinutes`:** Kaynak `marketPrice.source`, `isStale = false`, öncelik 2.
3. **`MarketPrice` varsa ve `(now - fetchedAt) > stalePriceMinutes`:** Kaynak `marketPrice.source`, `isStale = true` (**`STALE_PRICE`** uyarısı), öncelik 3.
4. **Hiçbiri yoksa:** `price = null` (**`MISSING_PRICE`**).

---

## 7. Çoklu Para Birimi Dönüşümü ve Portföy Toplamları

Gösterim para birimi (`displayCurrency`: `'TRY'` veya `'USD'`) seçildiğinde:

### 7.1. Kur Çözünürlüğü
- `USD/TRY` kuru her zaman **`1 USD = R TRY`** olarak tanımlanır.
- Dönüşüm fonksiyonu:
  - `TRY → USD`: $\text{tutar} / R$
  - `USD → TRY`: $\text{tutar} \times R$
- **Güncel portföy değeri** için güncel etkin `USD/TRY` kuru ($R_{\text{güncel}}$) kullanılır.
- **Geçmiş işlemler / dış sermaye hareketleri** için ilgili işlem tarihindeki etkin kur ($R_{\text{tx}}$: önce `record.exchangeRateAtTx`, yoksa `ExchangeRate[pair='USD/TRY', date]`, `MANUAL` öncelikli) kullanılır.
- Gerekli herhangi bir kur eksikse ilgili toplam **`null`** döner ve **`MISSING_EXCHANGE_RATE`** uyarısı listelenir.

### 7.2. Portföy Toplam Değeri
$$\text{Portföy Değeri}_D = \sum_{c \in \{\text{TRY}, \text{USD}\}} \text{convert}(\text{cash}_c, c \to D, R_{\text{güncel}}) + \sum_{a \in \text{heldAssets}} \text{convert}(\text{marketValue}_a, \text{quoteCurrency}_a \to D, R_{\text{güncel}})$$

Eğer elde tutulan herhangi bir varlığın fiyatı eksikse veya gerekli `R_güncel` yoksa:
- `isComplete = false`
- UI, mevcut kısmi değeri "eksik fiyatlı/kurlu" uyarısıyla işaretler ve tam portföy değerini kesin veri gibi sunmaz; `Toplam K/Z` bu durumda güvenilir olmayacağı için `null` / uyarı olarak işaretlenir.

### 7.3. Net Yatırılan Sermaye ve Toplam Kâr/Zarar
$$\text{Net Yatırılan Sermaye}_D = \sum_{m \in \text{CashMovements}} s(m) \cdot \text{convert}(m.\text{amount}, m.\text{currency} \to D, R_{m.\text{date}})$$
burada $s(\text{DEPOSIT}) = +1$, $s(\text{WITHDRAWAL}) = -1$.

$$\text{Toplam K/Z}_D = \text{Portföy Değeri}_D - \text{Net Yatırılan Sermaye}_D$$

> **Önemli Not:** Kur hareketlerinden kaynaklı farklar, gösterim para birimine göre Toplam K/Z içinde doğal olarak yer alır. Bu nedenle `USD` ve `TRY` bazındaki toplam K/Z yüzdeleri kur etkisi nedeniyle farklılaşabilir; bu finansal açıdan beklenen doğrudur.

---

## 8. Time-Weighted Return (TWR) ve Veri Yeterliliği

### 8.1. Günlük Nakit Akışı Konvansiyonu (End-of-Day Cash Flow)

Bir günde yapılan dış para hareketi (`DEPOSIT` veya `WITHDRAWAL`), gün sonu snapshot değerinin ($V_t$) içinde zaten yer aldığı varsayılır:
- $V_{t-1}$: Bir önceki günün gün sonu portföy değeri (gösterim para biriminde, `isComplete = true`)
- $V_t$: $t$ gününün gün sonu portföy değeri (`isComplete = true`)
- $CF_t$: $t$ günündeki net dış nakit akışı ($\sum \text{DEPOSIT}_t - \sum \text{WITHDRAWAL}_t$)

### 8.2. Alt Dönem Getirisi ve Kümülatif TWR

$$r_t = \frac{V_t - CF_t}{V_{t-1}} - 1$$

$$\text{TWR} = \left[\prod_{t=1}^{n} (1 + r_t)\right] - 1$$

Yüzde gösterimi: $\text{TWR}\% = \text{TWR} \times 100$.

**Özel Durum ($V_{t-1} = 0$):** Portföy ilk kez fonlandığı gün ($V_{t-1} = 0, CF_t > 0$) bölme hatası oluşmaması için o gün başlangıç noktası kabul edilir; TWR hesabı bir sonraki günden itibaren zincirlenir.

### 8.3. Veri Yeterliliği Kuralları (`INSUFFICIENT_SNAPSHOT_DATA`)

İlk sürümde geçmiş piyasa fiyatları otomatik indirilmediğinden:
1. Seçilen tarih aralığında (`1G`, `7G`, `1A`, `3A`, `1Y`, `Tümü`) en az **2 geçerli ve eksiksiz snapshot** (`isComplete = true`, $V_{t-1} > 0$) olmalıdır.
2. Snapshot serisinde eksik gün veya `isComplete = false` olan bir gün varsa:
   - Eksik aralıktan **tahmini getiri üretilmez**.
   - Dönem için `twrPct = null`, `status = 'INSUFFICIENT_SNAPSHOT_DATA'` ve `missingDates: IsoDate[]` döndürülür.
   - Kullanıcıya hangi günlerin eksik olduğu açıkça bildirilir.

### 8.4. Genel Bakış (`ALL`) Birleşik TWR

Genel Bakış sekmesinde **kişilerin TWR yüzdelerinin aritmetik ortalaması kesinlikle alınmaz**.
Bunun yerine her $t$ günü için yalnızca **aktif kişilerin (`isActive = true`)** değerleri ve dış nakit akışları toplanır:

$$V_{t,\text{ALL}} = \sum_{p \in \text{activePersons}} V_{t,p}, \qquad CF_{t,\text{ALL}} = \sum_{p \in \text{activePersons}} CF_{t,p}$$

Ardından aynı TWR formülü $V_{t,\text{ALL}}$ ve $CF_{t,\text{ALL}}$ serisine uygulanır.

---

## 9. Çözümlü Sayısal Örnekler (El Hesabı + Test Referansı)

### Örnek 1: Kısmi Satış ile WAC ve Gerçekleşmiş / Gerçekleşmemiş K/Z (`TRY`)

- Başlangıç: `100.000 TRY` `DEPOSIT`.
- Gün 1 (`BUY`): `10` adet `THYAO`, birim fiyat `200 TRY`, komisyon `20 TRY`.
  - Alış maliyeti = `(10 × 200) + 20 = 2.020 TRY`
  - Ortalama maliyet = `2.020 / 10 = 202,00 TRY`
  - Kalan nakit = `100.000 - 2.020 = 97.980 TRY`
- Gün 2 (`BUY`): `10` adet `THYAO`, birim fiyat `250 TRY`, komisyon `30 TRY`.
  - Alış maliyeti = `(10 × 250) + 30 = 2.530 TRY`
  - Toplam maliyet = `2.020 + 2.530 = 4.550 TRY`, toplam miktar = `20`
  - Yeni ortalama maliyet = `4.550 / 20 = 227,50 TRY`
  - Kalan nakit = `97.980 - 2.530 = 95.450 TRY`
- Gün 3 (`SELL`): `8` adet `THYAO`, birim fiyat `300 TRY`, komisyon `40 TRY`.
  - Satılan maliyet = `8 × 227,50 = 1.820 TRY`
  - Net satış geliri = `(8 × 300) - 40 = 2.360 TRY`
  - **Gerçekleşmiş K/Z** = `2.360 - 1.820 = +540,00 TRY`
  - Kalan miktar = `12`, kalan maliyet = `4.550 - 1.820 = 2.730 TRY`, ortalama maliyet = **`227,50 TRY`** (değişmedi)
  - Kalan nakit = `95.450 + 2.360 = 97.810 TRY`
- Güncel fiyat: `280 TRY`.
  - Güncel değer = `12 × 280 = 3.360 TRY`
  - **Gerçekleşmemiş K/Z** = `3.360 - 2.730 = +630,00 TRY` (`+630 / 2.730 = +%23,08`)
  - **Toplam Portföy Değeri** = `97.810 + 3.360 = 101.170 TRY`
  - **Toplam K/Z** = `101.170 - 100.000 = +1.170,00 TRY` (Kontrol: `540 + 630 = 1.170 TRY` ✓)

### Örnek 2: Tam Satış Sonrası Ortalama Maliyet Sıfırlanması (`TRY`)

- Örnek 1'in devamında kalan `12` adet `THYAO` `290 TRY`'den, `30 TRY` komisyonla satılır:
  - Satılan maliyet = `12 × 227,50 = 2.730 TRY`
  - Net satış geliri = `(12 × 290) - 30 = 3.450 TRY`
  - Gerçekleşmiş K/Z = `3.450 - 2.730 = +720,00 TRY`
  - Kalan miktar = `0`, kalan maliyet = `0`, ortalama maliyet = **`0`**
- Sonraki yeni alış: `5` adet `THYAO`, fiyat `320 TRY`, komisyon `10 TRY`.
  - Yeni toplam maliyet = `(5 × 320) + 10 = 1.610 TRY`
  - Yeni ortalama maliyet = `1.610 / 5 = 322,00 TRY` (eski `227,50` ile karışmaz ✓)

### Örnek 3: Farklı Para Biriminde Komisyon (`USD` İşlem, `TRY` Komisyon)

- İşlem: `BUY 4 AAPL`, birim fiyat `200 USD`, `currency = 'USD'`, `fee = 68 TRY`, `feeCurrency = 'TRY'`, tarihsel kur `USD/TRY = 34,0000`.
- Komisyonun işlem para birimindeki karşılığı = `68 / 34 = 2,00 USD`
- Alış maliyeti = `(4 × 200) + 2 = 802,00 USD`
- Ortalama maliyet = `802 / 4 = 200,50 USD`
- Nakit etkileri: `USD nakit -= 800,00 USD`, `TRY nakit -= 68,00 TRY`.

### Örnek 4: Çoklu Para Birimi Portföy Değerleme ve Net Sermaye (`TRY` Gösterim)

- Tarihsel `DEPOSIT` 1 (Gün 1, kur `30,00`): `1.000 USD` → Net sermaye katkısı = `30.000,00 TRY`
- Tarihsel `DEPOSIT` 2 (Gün 1): `20.000 TRY` → Net sermaye katkısı = `20.000,00 TRY`
- **Toplam Net Yatırılan Sermaye (`TRY`)** = `30.000 + 20.000 = 50.000,00 TRY`
- Bugün (güncel kur `35,00`): nakit `1.000 USD` + `20.000 TRY` (hiç işlem yapılmamış)
- **Güncel Portföy Değeri (`TRY`)** = `(1.000 × 35) + 20.000 = 55.000,00 TRY`
- **Toplam K/Z (`TRY`)** = `55.000 - 50.000 = +5.000,00 TRY` *(kur kaynaklı artış)*
- Aynı portföyün `USD` gösterimi:
  - Net sermaye (`USD`) = `1.000 + (20.000 / 30) = 1.666,666666... USD` (`1.666,67 USD`)
  - Güncel değer (`USD`) = `1.000 + (20.000 / 35) = 1.571,428571... USD` (`1.571,43 USD`)
  - Toplam K/Z (`USD`) = `-95,238095... USD` (`-95,24 USD`)

### Örnek 5: Dış Nakit Akışına Duyarsız TWR

- Gün 0 (kapanış): $V_0 = 100.000$
- Gün 1 (kapanış): Piyasa %10 yükselir ($110.000$) ve gün sonu `50.000` nakit eklenir ($CF_1 = 50.000$, $V_1 = 160.000$)
  - $r_1 = \frac{160.000 - 50.000}{100.000} - 1 = 1,10 - 1 = +0,10$ (`+%10,00`)
- Gün 2 (kapanış): Piyasa %5 düşer ($152.000$), nakit akışı yok ($CF_2 = 0$, $V_2 = 152.000$)
  - $r_2 = \frac{152.000 - 0}{160.000} - 1 = 0,95 - 1 = -0,05$ (`-%5,00`)
- **Kümülatif TWR:**
  - $\text{TWR} = (1 + 0,10) \times (1 - 0,05) - 1 = 1,045 - 1 = +0,045$ (**`+%4,50`**)
  - Not: Basit `Toplam K/Z / Net Sermaye` = `2.000 / 150.000 = +%1,33` olurdu; TWR dış nakit eklemesinden etkilenmemiştir ✓.

### Örnek 6: Genel Bakış Birleşik TWR (Aritmetik Ortalama Değil)

- Gün 0 → Gün 1 (nakit akışı yok):
  - **Ahmet:** $100.000 \to 120.000$ (`+%20,00`)
  - **Mehmet:** $900.000 \to 900.000$ (`%0,00`)
- Yanlış (aritmetik ortalama): $(20 + 0) / 2 = \%10,00$ ✗
- **Doğru (birleşik portföy):**
  - $V_{0,\text{ALL}} = 100.000 + 900.000 = 1.000.000$
  - $V_{1,\text{ALL}} = 120.000 + 900.000 = 1.020.000$
  - $\text{TWR}_{\text{ALL}} = \frac{1.020.000}{1.000.000} - 1 =$ **`+%2,00`** ✓
