# UI/UX Tasarımı

Bu doküman, **Kişisel Yatırım Portföy Yönetim Sistemi**'nin CoinMarketCap Portfolio referanslı tasarım sistemini, Koyu (varsayılan) ve Açık tema tokenlarını, global yerleşimini ve 7 ekran/modal için wireframe, bileşen ağacı ve durum matrislerini tanımlar.

---

## 1. Tasarım İlkeleri

1. **Veri Odaklı ve Sade:** Öncelik süsleme değil, güncel değer, maliyet, K/Z ve veri güncelliğinin tek bakışta okunmasıdır.
2. **Görsel Tutarlılık:** Kâr/zarar değerlerinde hem renk hem işaret (`+` / `−`) kullanılır; tüm sayılar `tabular-nums` ile dikey hizalanır.
3. **Güven Veren Şeffaflık:** Manuel fiyatlar, bayat fiyatlar, eksik fiyat/kurlar ve yetersiz TWR verisi hiçbir zaman gizlenmez veya sıfır gibi gösterilmez.
4. **Düşük Tıklama Sayısı:** İşlem ekleme/düzenleme ayrı sayfaya gitmeden her yerden açılabilen tek bir modal üzerinden yapılır.

---

## 2. Tasarım Sistemi ve Tema Tokenları

Varsayılan tema **Koyu (`dark`)** olarak açılır; kullanıcı üst bardan veya Ayarlar'dan **Açık (`light`)** temaya geçebilir.

### 2.1. Renk Paleti (CSS Custom Properties)

| Token | Koyu Tema (Varsayılan) | Açık Tema | Kullanım Alanı |
|---|---|---|---|
| `--bg-canvas` | `#0B0E11` | `#F8FAFD` | Ana uygulama arka planı |
| `--bg-surface` | `#161A1E` | `#FFFFFF` | Kartlar, tablo arka planı, modal |
| `--bg-surface-hover` | `#1E2329` | `#EFF2F5` | Tablo satır hover, aktif olmayan sekme hover |
| `--bg-elevated` | `#222531` | `#F0F2F5` | İkincil butonlar, rozet zemini, dropdown |
| `--border-subtle` | `#2B3139` | `#E4E8EF` | Kart/tablo kenarlıkları, ayraçlar |
| `--text-primary` | `#EAECEF` | `#171924` | Başlıklar, ana rakamlar, aktif metin |
| `--text-secondary` | `#848E9C` | `#58667E` | Etiketler, sütun başlıkları, yardımcı açıklama |
| `--accent-primary` | `#3861FB` | `#3861FB` | Birincil aksiyon (`+ İşlem Ekle`), aktif sekme |
| `--accent-hover` | `#2C51DA` | `#2C51DA` | Birincil buton hover |
| `--semantic-profit` | `#16C784` | `#11A86E` | Pozitif K/Z, artış, `DEPOSIT`, güncel fiyat |
| `--semantic-loss` | `#EA3943` | `#D92B35` | Negatif K/Z, düşüş, engelleyici hata |
| `--semantic-warning` | `#F5B942` | `#C78A0A` | Bayat fiyat, negatif nakit uyarısı, eksik veri |
| `--semantic-info` | `#60A5FA` | `#2563EB` | Manuel fiyat rozeti, bilgi banner'ı |

### 2.2. Tipografi ve Boşluk Sistemi

- **Yazı Tipi:** `Inter`, sistem fallback (`-apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif`).
- **Sayısal Hizalama:** Tüm fiyat, miktar, tutar, kur ve yüzde alanlarında `font-variant-numeric: tabular-nums`.
- **Boyut Ölçeği:**
  - KPI Ana Değer: `24px / 700`
  - Ekran Başlığı: `20px / 600`
  - Bölüm / Kart Başlığı: `15px / 600`
  - Tablo ve Form Metni: `13px–14px / 400–500`
  - Rozet / Yardımcı Bilgi: `11px–12px / 500`
- **Boşluk & Köşe:** `4px` taban grid; kart köşe yarıçapı `12px`, buton/input `8px`, rozet `6px`.

### 2.3. Standart Durum Rozetleri

| Rozet | Renk | Anlam |
|---|---|---|
| `Manuel` | Mavi (`--semantic-info`) | `PriceOverride` aktif; otomatik fiyatın yerine geçiyor |
| `Bayat` | Amber (`--semantic-warning`) | Fiyat `stalePriceMinutes` eşiğinden eski (`STALE_PRICE`) |
| `Fiyat Eksik` | Kırmızı/Amber | Ne manuel ne otomatik fiyat var (`MISSING_PRICE`) |
| `Kur Eksik` | Kırmızı/Amber | Tarihsel veya güncel `USD/TRY` kuru bulunamadı (`MISSING_EXCHANGE_RATE`) |
| `Negatif Nakit` | Amber | `strictCashMode = false` iken nakit bakiyesi eksiye düştü |
| `Pasif` | Gri (`--text-secondary`) | Soft delete yapılmış kişi veya araç |

---

## 3. Global Yerleşim İskeleti

```text
+---------------------------------------------------------------------------------+
| SOL MENÜ (220px) | ÜST BAR (56px)                                               |
|                  | Sayfa Başlığı        [TRY|USD] [↻ Yenile 14:32] [☾] [+ İşlem]|
| * Portföy        +--------------------------------------------------------------+
| * İşlem Geçmişi  |                                                              |
| * Kişiler        |                 AKTİF EKRAN İÇERİĞİ                          |
| * Yatırım Aracı  |                 (max-width: 1440px)                          |
| * Veri Yönetimi  |                                                              |
| * Ayarlar        |                                                              |
|                  |                                                              |
+------------------+--------------------------------------------------------------+
```

- **Üst Bar Sabit Öğeleri:**
  - `TRY / USD` segmented toggle (tüm portföy, grafik ve tabloları anında yeniden dönüştürür).
  - `↻ Fiyatları Yenile` butonu + son güncelleme saati (kısmi hata varsa amber nokta + tooltip).
  - Koyu/Açık tema anahtarı (`☾ / ☀`).
  - `+ İşlem Ekle` birincil mavi butonu (her ekrandan erişilebilir).
- **Duyarlılık:**
  - `>= 1280px`: Sol menü açık, 4'lü KPI grid, grafik + dağılım yan yana (`8/4` kolon).
  - `768px–1279px`: Daraltılabilir sol menü, 2×2 KPI grid, grafikler alt alta.
  - `< 768px`: Mobil çekmece menü, tek kolon KPI, tablolarda yatay kaydırma.

---

## 4. Ekran Tasarımları ve Durum Matrisleri

### 4.1. Portföy ve Genel Bakış (Ana Ekran)

```text
[Genel Bakış] [Ahmet] [Mehmet] [Veli]

+-------------------+ +-------------------+ +-------------------+ +-------------------+
| Güncel Değer      | | Net Sermaye       | | Toplam K/Z        | | Getiri (TWR)      |
| 1.245.680,50 ₺    | | 1.100.000,00 ₺    | | +145.680,50 ₺     | | +13,24%           |
| 2 varlık bayat ⚠  | |                   | |                   | | 30 günlük dönem   |
+-------------------+ +-------------------+ +-------------------+ +-------------------+

Nakit Bakiyeleri:   TRY Nakit: 45.200,00 ₺   |   USD Nakit: 1.500,00 USD (51.750,00 ₺)

+-----------------------------------------------+ +-----------------------------+
| Performans Grafiği (TWR)                      | | Varlık Dağılımı             |
| [1G] [7G] [1A] [3A] [1Y] [Tümü]               | |      ( Donut Grafik )       |
|   /‾‾\__/‾‾‾‾\___/‾‾‾                         | |  Kripto  %30  BIST    %25   |
| (Eksik gün varsa bilgi banner'ı)              | |  ABD     %20  Altın   %15   |
+-----------------------------------------------+ |  Nakit   %10                |
                                                  +-----------------------------+

(Yalnızca "Genel Bakış" sekmesinde: Aktif Kişi Bazlı Portföy Özeti Tablosu)
Kişi   | Güncel Değer | Net Sermaye | Toplam K/Z | Nakit | Durum

Yatırım Araçları Tablosu   [Ara...] [Kategori Tümü v]
Araç   | Kategori | Miktar | Ort. Maliyet | Güncel Fiyat | Değer | K/Z | K/Z %
THYAO  | BIST     | 120    | 227,50 ₺     | 280,00 ₺     | ...   | ... | +23,08%
BTC    | Kripto   | 0,25   | 62.000 USD   | 68.500 ✎     | ...   | ... | +10,48%
```

**Bileşen Ağacı:** `PortfolioPage` → `PersonTabBar`, `KpiCardGrid`, `CashBalanceStrip`, `TwrChartCard`, `AllocationDonutCard`, `OverviewPeopleTable` (sadece `ALL`), `HoldingsTable` (`PriceSourceBadge`, satır içi manuel fiyat kısayolu).

**Durum Matrisi:**
| Durum | Gösterim |
|---|---|
| Boş portföy (0 işlem) | Özet kartlar `0,00`, tabloda boş durum + `+ İlk İşlemi Ekle` ve `Veri Yönetimi'nden İçe Aktar` kısayolları |
| Eksik fiyat (`MISSING_PRICE`) | Satırda `—` ve `Fiyat Eksik` rozeti; üstte uyarı banner'ı ve `Manuel Fiyat Gir` aksiyonu; portföy toplamında kısmi/eksik uyarısı |
| Bayat fiyat (`STALE_PRICE`) | Fiyat yanında amber saat ikonu + tooltip'te son güncelleme zamanı |
| Eksik kur (`MISSING_EXCHANGE_RATE`) | Dönüştürülemeyen değerlerde `—` + `Kur Eksik` rozeti + `Kur Gir` kısayolu |
| Yetersiz TWR verisi (`INSUFFICIENT_SNAPSHOT_DATA`) | Grafik alanında sahte/tahmini çizgi çizilmez; kaç geçerli gün olduğu ve eksik tarihler listelenir |
| Negatif nakit | Nakit şeridinde ilgili para birimi amber vurgulu + `Negatif Nakit` uyarısı |

---

### 4.2. İşlem Ekleme / Düzenleme Modalı

Tek bir modal bileşeni, seçilen işlem türü sekmesine göre alanları dinamik değiştirir.

- **Sekmeler:** `Alış` | `Satış` | `Para Yatırma` | `Para Çekme`
- **`Alış` / `Satış` Alanları:**
  - Portföy Sahibi (varsayılan: aktif seçili sekmedeki kişi; pasif kişiler listelenmez)
  - Yatırım Aracı (aranabilir combobox, kategoriye göre gruplu)
  - İşlem Tarihi (`YYYY-MM-DD`, gelecek tarih engellenir)
  - Miktar (`DecimalString`, `> 0`)
  - Birim Fiyat (`DecimalString`, `> 0`) + İşlem Para Birimi (`TRY` / `USD`)
  - Komisyon (`>= 0`, varsayılan `0`) + Komisyon Para Birimi (`TRY` / `USD`)
  - İşlem Tarihi `USD/TRY` Kuru (geçmiş tarih seçildiğinde veya çapraz para birimli komisyon girildiğinde görünür; otomatik kur varsa doldurulur, yoksa manuel giriş istenir)
  - Not (isteğe bağlı)
- **`Para Yatırma` / `Para Çekme` Alanları:**
  - Portföy Sahibi, Tarih, Tutar (`> 0`), Para Birimi (`TRY` / `USD`), Tarihsel `USD/TRY` Kuru (isteğe bağlı/geçmiş tarihte önerilen), Not.
- **Anlık Doğrulama Geri Bildirimi:**
  - Form kaydedilmeden önce `replayLedger()` simülasyonu çalışır:
    - Negatif varlık → kırmızı engelleyici kutu (`Kaydet` devre dışı).
    - Negatif nakit (`strictCashMode = false`) → amber uyarı kutusu (kaydedilebilir).
    - Negatif nakit (`strictCashMode = true`) → kırmızı engelleyici kutu (`Kaydet` devre dışı).
  - Düzenleme modunda: *"Bu değişiklik sonraki X işlemi ve maliyet hesaplarını yeniden değerlendirecek"* bilgi notu gösterilir.

---

### 4.3. İşlem Geçmişi Ekranı

- **Filtre Çubuğu (5 filtre):** Kişi (`Tümü` / aktif & pasif), Tarih Aralığı (`Başlangıç – Bitiş`), İşlem Türü (`Alış`, `Satış`, `Para Yatırma`, `Para Çekme`), Yatırım Kategorisi, Yatırım Aracı.
- **Tablo Sütunları:** Tarih, Kişi, Tür (renkli rozet), Araç / Kategori, Miktar, Birim Fiyat / Tutar, Komisyon, Kur, Not, Aksiyonlar (`Düzenle`, `Sil`).
- **Silme Onay Penceresi:** İşlemin silinmesi sonrası oluşacak nakit/varlık hatası varsa silme engellenir ve nedeni açıklanır; geçerliyse etki özeti gösterilip onay istenir.
- **Boş Durum:** Filtre eşleşmezse `"Filtreye uygun işlem bulunamadı"` + `Filtreleri Temizle` butonu.

---

### 4.4. Kişi Yönetimi Ekranı

- **Sekmeler:** `Aktif Kişiler` | `Pasif Kişiler`
- **Aktif Kişi Kartları / Satırları:** İsim, güncel portföy değeri, işlem sayısı, aksiyonlar: `Yeniden Adlandır`, `Pasife Al`.
- **Pasif Kişi Satırları:** İsim, `Pasif` rozeti, korunan işlem sayısı, aksiyonlar: `Geçmişi Gör` (salt-okunur portföy/işlem görünümü), `Yeniden Adlandır`, `Yeniden Aktifleştir`.
- **Yeni Kişi Ekleme:** Satır içi veya küçük modal form; boş isim ve aktifler arasında mükerrer isim engellenir.
- **Pasife Alma Onayı:** Verilerin **silinmeyeceği**, yalnızca sekmelerden ve Genel Bakış toplamından çıkarılacağı açıkça belirtilir.

---

### 4.5. Yatırım Aracı Yönetimi Ekranı

- **Üst Kontroller:** Kategori sekmeleri (`Tümü`, `Kripto`, `BIST`, `ABD`, `Altın/Gümüş`, `Döviz`, `Fon`), arama kutusu, `+ Özel Araç Ekle` butonu.
- **Tablo Sütunları:** Sembol, Ad, Kategori, Para Birimi, Sağlayıcı/Kaynak, Otomatik Fiyat + Zaman, Etkin Fiyat (`Manuel` / `Bayat` rozeti), Aksiyonlar (`Manuel Fiyat`, `Otomatik Fiyatı Geri Yükle`, `Düzenle`).
- **Satır İçi Manuel Fiyat Popover:** Fiyat, not (opsiyonel), `Uygula`, `Manuel Fiyatı Kaldır` butonları. Kaldırıldığında otomatik fiyat anında yeniden etkinleşir.
- **Özel Araç Ekleme Formu:** Sembol, ad, kategori, kote para birimi, isteğe bağlı sağlayıcı sembol eşleşmesi (boş bırakılırsa manuel fiyatla çalışır).

---

### 4.6. Veri Yönetimi Ekranı

Üç net bölüm/sekme içerir:

1. **Excel / CSV İçe Aktarma (8 Adımlı Sihirbaz):**
   - `1. Dosya Seç` (`.csv`, `.xlsx`, `.xls` sürükle-bırak)
   - `2. Dosya Okuma` (sayfa seçimi — Excel çok sayfalıysa)
   - `3. Sütun Eşleştirme` (otomatik tahmin + kullanıcı dropdown seçimi: Tarih, Kişi, Tür, Sembol, Kategori, Miktar, Fiyat/Tutar, Para Birimi, Komisyon, Komisyon PB, Kur, Not)
   - `4. Doğrulama` (Zod + domain ledger kontrolü + `importHash` kontrolü)
   - `5. Önizleme` (geçerli satırlar, yeni oluşturulacak araç önerileri)
   - `6. Hata ve Mükerrer Raporu` (satır bazlı kırmızı hatalar, amber `DUPLICATE_IMPORT_RECORD` satırları — atlama/dahil etme seçimi)
   - `7. Onay` (`X geçerli, Y mükerrer atlandı, Z hatalı` özeti)
   - `8. Kayıt` (atomik IndexedDB yazımı + sonuç özeti)
2. **JSON Yedekleme ve Geri Yükleme:**
   - `JSON Yedek İndir`: `portfolio-backup-YYYY-MM-DD.json` indirir.
   - `JSON Geri Yükle`: Dosya seçilir → şema ve referans bütünlüğü doğrulanır → mevcut DB vs yedek kayıt sayıları yan yana gösterilir → kullanıcı onayıyla atomik geri yüklenir.
3. **Başlangıç & Demo Veri Kontrolleri:**
   - `Demo Veri Yükle` (Ahmet, Mehmet, Veli için örnek işlem/fiyat/14 günlük snapshot seti; mevcut veri varsa uyarı ve onay).
   - `Tüm Verileri Sıfırla` (çift onaylı yıkıcı işlem; öncesinde yedek indirme kısayolu).

---

### 4.7. Ayarlar Ekranı

| Ayar | Bileşen | Varsayılan | Açıklama |
|---|---|---|---|
| Varsayılan Gösterim Para Birimi | Segmented toggle (`TRY` / `USD`) | `TRY` | Uygulama açılış para birimi |
| Görünüm Teması | Segmented toggle (`Koyu` / `Açık`) | `Koyu` | Arayüz teması |
| Katı Nakit Modu (`strictCashMode`) | Switch | Kapalı (`false`) | Açıldığında nakit bakiyesini eksiye düşüren işlemler/importlar engellenir |
| Bayat Fiyat Eşiği | Sayısal input (dakika) | `60` | Bu süreden eski otomatik fiyatlar `Bayat` işaretlenir |
| Sağlayıcı Bağlantı Durumu | Salt-okunur durum listesi | — | CoinGecko, Frankfurter, Vite Proxy (`/api/yahoo`, `/api/tefas`, `/api/tcmb`) son başarı/hata zamanları |
| Veritabanı & Şema Bilgisi | Salt-okunur bilgi kartı | `v1` | `schemaVersion`, toplam kayıt sayıları |
