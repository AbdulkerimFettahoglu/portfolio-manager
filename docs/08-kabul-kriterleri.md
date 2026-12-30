# Kabul Kriterleri

Bu doküman, [Genel Proje Özeti v1.0](../README.md) Bölüm 15'teki tüm fonksiyonel, finansal ve teknik kriterleri ölçülebilir **Given / When / Then** formatına dönüştürür.

---

## 1. Fonksiyonel Kabul Kriterleri (`AC-FUNC-*`)

| ID | Kriter | Given (Başlangıç Durumu) | When (Eylem) | Then (Beklenen Sonuç) |
|---|---|---|---|---|
| `AC-FUNC-01` | Kişi ekleme | Kullanıcı Kişi Yönetimi ekranında | Benzersiz `"Zeynep"` adını girip eklediğinde | `"Zeynep"` aktif listede ve Portföy sekmelerinde boş portföyle görünür |
| `AC-FUNC-02` | Kişi adı değiştirme | `"Ahmet"` aktif veya pasif listede | Adı `"Ahmet Yılmaz"` olarak güncellendiğinde | Yeni ad tüm sekmelerde, işlem geçmişinde ve Genel Bakış'ta yansır; UUID değişmez |
| `AC-FUNC-03` | Soft delete (pasife alma) | `"Veli"` aktif ve işlemleri mevcut | `"Veli"` pasife alındığında | Aktif sekmelerden ve Genel Bakış toplamından çıkar; pasif listede tüm verileriyle görünür |
| `AC-FUNC-04` | Pasif kişi verisi koruma & aktifleştirme | `"Veli"` pasif | `"Geçmişi Gör"` tıklandığında ve sonra yeniden aktifleştirildiğinde | Tüm işlem/nakit/snapshot geçmişi eksiksiz görünür; aktifleştirme sonrası sekmelere ve Genel Bakış'a döner |
| `AC-FUNC-05` | Portföy bağımsızlığı | `"Ahmet"` ve `"Mehmet"` ayrı nakit ve varlıklara sahip | `"Ahmet"` için işlem eklendiğinde/düzenlendiğinde | `"Mehmet"`'in nakit bakiyesi, varlıkları, ortalama maliyeti ve K/Z değerleri değişmez |
| `AC-FUNC-06` | Alış/satış ve komisyon/not kaydı | Aktif kişi ve araç mevcut | Komisyon ve not içeren alış veya satış kaydedildiğinde | İşlem DB'de saklanır, İşlem Geçmişi'nde görünür, portföy ve nakit güncellenir |
| `AC-FUNC-07` | Para yatırma/çekme takibi | Aktif kişi mevcut | `TRY` veya `USD` para yatırma/çekme girildiğinde | İlgili para biriminin nakit bakiyesi ve Net Yatırılan Sermaye güncellenir |
| `AC-FUNC-08` | Geçmiş tarihli işlem | Bugün `2026-12-30` | `2026-06-15` tarihli işlem kaydedildiğinde | Hesaplamalar kayıt oluşturma zamanına değil `2026-06-15` finansal tarihine göre yeniden yürütülür |
| `AC-FUNC-09` | İşlem filtreleme | Farklı kişi, tür, kategori ve tarihlerde işlemler var | 5 filtre kombine uygulandığında | Yalnızca tüm filtrelere uyan kayıtlar tarih sırasıyla listelenir |
| `AC-FUNC-10` | İşlem düzenleme ve silme | Var olan işlem mevcut | İşlem düzenlendiğinde veya onaylanarak silindiğinde | İlgili tüm nakit, maliyet, K/Z ve portföy değerleri yeniden hesaplanır; geçersiz değişiklik engellenir |
| `AC-FUNC-11` | Excel/CSV içe aktarma | Geçerli ve mükerrer/hatalı satırlar içeren dosya seçili | 8 adımlı içe aktarma sihirbazı çalıştırıldığında | Hatalar ve `DUPLICATE_IMPORT_RECORD` satırları önizlemede ayrıştırılır; yalnızca onaylananlar kaydedilir |
| `AC-FUNC-12` | TL / USD gösterim geçişi | `TRY` ve `USD` varlıklar ile geçerli kurlar mevcut | Üst barda `TRY` ↔ `USD` değiştirildiğinde | Tüm KPI kartları, nakit şeridi, varlık tablosu ve grafik seçilen para birimine dönüştürülür |
| `AC-FUNC-13` | Manuel fiyat belirleme/kaldırma | Bir aracın otomatik fiyatı mevcut | Manuel fiyat girildiğinde, sonra kaldırıldığında | Girilince `Manuel` rozetiyle manuel fiyat kullanılır; kaldırılınca otomatik fiyata dönülür |
| `AC-FUNC-14` | JSON yedekleme ve geri yükleme | Dolu veritabanı mevcut | JSON yedek indirilip başka/boş oturumda doğrulamayla geri yüklendiğinde | 9 varlık grubunun tamamı birebir aynı kayıtlarla atomik olarak geri yüklenir |

---

## 2. Finansal Kabul Kriterleri (`AC-FIN-*`)

| ID | Kriter | Given | When | Then |
|---|---|---|---|---|
| `AC-FIN-01` | Ağırlıklı ortalama maliyet (WAC) | Aynı araçta farklı fiyat ve komisyonlarla birden fazla alış | Toplam maliyet ve ortalama maliyet hesaplandığında | `avgCost = (Σ(qty × price + feeInTxCurrency)) / Σ(qty)` kesin ondalık hassasiyetle eşleşir |
| `AC-FIN-02` | Kısmi ve tam satış maliyeti | Elde pozisyon mevcut | Kısmi satış ve ardından tam satış yapıldığında | Kısmi satışta `avgCost` değişmez, kalan maliyet orantılı düşer; tam satışta `qty = 0, totalCost = 0, avgCost = 0` olur |
| `AC-FIN-03` | Gerçekleşmiş K/Z | Satış işlemi mevcut | Satış sonrası realized K/Z hesaplandığında | `Net Satış Geliri − Satılan Miktarın Maliyeti` tam doğrulukla üretilir |
| `AC-FIN-04` | Gerçekleşmemiş K/Z | Elde pozisyon ve etkin güncel fiyat mevcut | Değerleme çalıştırıldığında | `Güncel Değer − Kalan Maliyet` ve yüzde getiri tam doğrulukla üretilir |
| `AC-FIN-05` | Komisyon yansıtma | Aynı ve farklı para biriminde komisyonlu işlemler | `replayLedger()` çalıştırıldığında | Komisyon işlem maliyetine / net satış gelirine eklenir ve `feeCurrency` nakit bakiyesinden düşülür |
| `AC-FIN-06` | Sermaye ve kazanç ayrımı | Sadece `DEPOSIT` ve `WITHDRAWAL` işlemleri var | Portföy özet kartları hesaplandığında | Net Sermaye değişir; Toplam K/Z (kur farkı hariç) `0` kalır; dış nakit TWR'yi etkilemez |
| `AC-FIN-07` | Döviz dönüşümü | `TRY` ve `USD` nakit/işlem ve hem tarihsel hem güncel kur mevcut | Gösterim `TRY` veya `USD` yapıldığında | Güncel değerlemede güncel kur, tarihsel sermayede/işlemde tarihsel kur kullanılır |
| `AC-FIN-08` | Eksik fiyat ve kur bildirimi | Bir varlığın fiyatı veya gerekli kur eksik | Portföy hesaplandığında | Eksik değerler `null` (`—`) olur, asla `0` gösterilmez ve açık uyarı rozeti görünür |
| `AC-FIN-09` | TWR veri yeterliliği | Seçili aralıkta `< 2` geçerli snapshot veya ara günde eksik/incomplete snapshot var | TWR hesaplandığında | Sonuç `null` (`INSUFFICIENT_SNAPSHOT_DATA`) döner; eksik tarihler bildirilir, tahmini çizgi çizilmez |
| `AC-FIN-10` | Genel Bakış birleşik TWR | Aktif kişilerin farklı büyüklüklerde portföyleri ve geçerli günlük snapshotları var | Genel Bakış TWR hesaplandığında | Aktif kişilerin birleşik değer/nakit akışı üzerinden TWR hesaplanır; aritmetik ortalama kullanılmaz |
| `AC-FIN-11` | Negatif varlık engeli ve nakit politikası | Yetersiz varlık veya yetersiz nakit durumu | İşlem kaydedilmeye çalışıldığında | Negatif varlık her koşulda engellenir; negatif nakit varsayılan uyarır, `strictCashMode = true` ise engeller |

---

## 3. Teknik Kabul Kriterleri (`AC-TECH-*`)

| ID | Kriter | Given | When | Then |
|---|---|---|---|---|
| `AC-TECH-01` | Tarayıcıda yerel çalışma | Vite uygulaması başlatıldığında | Ağ/fiyat servisleri kapalı olsa dahi | Uygulama açılır, tüm yerel CRUD ve hesaplamalar çalışır |
| `AC-TECH-02` | IndexedDB kalıcılığı | İşlem/kişi/ayar kaydedildi | Tarayıcı yenilendiğinde | Tüm veriler `PortfolioManagerDB` üzerinden eksiksiz geri yüklenir |
| `AC-TECH-03` | Şema sürümlendirme | Dexie v1 ve `BackupEnvelopeV1` aktif | Yedek dışa aktarıldığında veya bozuk/yanlış sürümlü yedek yüklendiğinde | `schemaVersion` kontrol edilir; uyumsuz yedek DB'ye dokunmadan `INVALID_SCHEMA_VERSION` verir |
| `AC-TECH-04` | Ondalık hassasiyet güvenliği | Kripto/küsuratlı finansal test verileri | `src/domain/` hesaplamaları çalıştırıldığında | `0.1 + 0.2` türü IEEE 754 hatası oluşmaz; tüm sonuçlar `decimal.js` hassasiyetindedir |
| `AC-TECH-05` | Domain katmanı izolasyonu | ESLint/mimari kontrol çalıştırıldığında | `src/domain/` tarandığında | React, Dexie, DOM, `fetch` veya `infrastructure` importu yoktur |
| `AC-TECH-06` | Repository soyutlaması | `src/application/` incelendiğinde | Veri erişim çağrıları tarandığında | Doğrudan `Dexie` kullanımı yoktur; tüm erişim `I*Repository` arayüzleri üzerinden yapılır |
| `AC-TECH-07` | Fiyat sağlayıcı değiştirilebilirliği | Mock `IMarketPriceProvider` enjekte edildiğinde | Fiyat yenileme servisi çalıştırıldığında | Domain ve UI değişmeden yeni sağlayıcıdan fiyat alınabilir |
| `AC-TECH-08` | Otomatik test kapsamı | `npm test`, `npm run typecheck`, `npm run build` çalıştırıldığında | Tüm suite tamamlandığında | `TS-001`..`TS-022` dahil tüm testler sıfır hatayla geçer |
| `AC-TECH-09` | Bulut senkronizasyonu hazırlığı | Veri modeli incelendiğinde | Tüm varlıklar kontrol edildiğinde | Her kayıtta UUID `id`, `createdAt`/`updatedAt`, `schemaVersion` mevcuttur ve gereksiz bulut kodu yoktur |
