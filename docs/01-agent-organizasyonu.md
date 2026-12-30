# Agent Organizasyonu ve Geliştirme Yönetişimi

Bu doküman, [Genel Proje Özeti v1.0](../README.md) Bölüm 11 ve Bölüm 16 kapsamında **AI-First Development** modelinin rollerini, sorumluluk sınırlarını, iş akışını, kod inceleme mekanizmasını ve insan onay kapılarını tanımlar.

---

## 1. Roller ve Sorumluluk Sınırları

### 1.1. Proje Sahibi (İnsan)

Tek nihai karar vericidir. Aşağıdaki sorumlulukları devretmez:

- İş gereksinimlerini ve öncelikleri belirlemek
- Mimari kararları (`ADR`) ve veri şeması değişikliklerini onaylamak
- Yeni harici bağımlılık ve kapsam genişletme taleplerini onaylamak
- Finansal hesaplama kurallarını gerçek/örnek verilerle doğrulamak
- Kritik değişiklikleri ve sürüm kabul testlerini (`AC-*`) onaylamak

### 1.2. Uzman AI Agent Rolleri

| Rol | Kod Adı | Ana Sorumluluk Alanı | Ürettiği / Sahip Olduğu Çıktılar | Değiştiremeyeceği Alanlar |
|---|---|---|---|---|
| **Proje Koordinatörü** | `coordinator` | Görev parçalama, bağımlılık sırası, ilerleme takibi, onay kapılarını yönetme | Görev planları, ilerleme özetleri, risk/bloker raporları | Finansal formülleri veya kabul kriterlerini tek taraflı değiştiremez |
| **Yazılım Mimarı** | `architect` | Katman sınırları, arayüz sözleşmeleri, ADR'ler, teknoloji/kütüphane seçimi | `02-teknik-mimari.md`, `adr/*`, port/arayüz tasarımları | UI stil detaylarını veya onaylı ürün kapsamını değiştiremez |
| **Finansal Domain Uzmanı** | `domain` | `src/domain/` saf finansal mantığı: WAC, K/Z, nakit, FX, TWR, validasyon | `src/domain/**`, domain birim testleri, `04-finansal-hesaplama-kurallari.md` | React bileşenleri, Dexie/IndexedDB, `fetch` veya proxy kodu yazamaz |
| **Frontend Geliştirici** | `frontend` | `src/presentation/` ekranlar, formlar, tablolar, grafikler, tema, erişilebilirlik | `src/presentation/**`, UI bileşen testleri | Finansal formülleri React bileşeni içine yazamaz; `infrastructure`'a doğrudan erişemez |
| **Veri & Entegrasyon Geliştiricisi** | `integration` | `src/infrastructure/` (Dexie, repository, fiyat adaptörleri, Vite proxy, CSV/Excel/JSON I/O) | `src/infrastructure/**`, `src/application/**` I/O koordinasyonu, `vite.config.ts` proxy | `src/domain/` kurallarını gevşetemez veya şema versiyonunu onaysız kıramaz |
| **Test & Kalite Kontrol Mühendisi** | `qa` | Bağımsız doğrulama, sayısal test matrisi, kenar durum testleri, kod incelemesi | `tests/**`, inceleme raporları, kabul kriteri doğrulama çıktıları | Testleri geçirmek için kaynak kodun iş kuralını zayıflatamaz veya test atlayamaz |

> **Önemli Kural:** Geliştirmeyi yapan agent ile o çıktıyı inceleyen/doğrulayan agent birbirinden bağımsız çalışmalıdır (bkz. Bölüm 4).

---

## 2. 10 Temel Çalışma İlkesi (Operasyonel Karşılıkları)

[README.md](../README.md) Bölüm 11.4'teki 10 ilke aşağıdaki operasyonel kurallarla uygulanır:

| # | İlke | Operasyonel Uygulama |
|---|---|---|
| 1 | Onaylanmış gereksinimleri referans al | Her görev başlamadan önce ilgili `README.md`, `docs/` ve `ADR` bölümüne bağlantı verir; varsayımlar açıkça yazılır. |
| 2 | Açık kabul kriterleri | `07-gorev-tanimlari.md` içindeki her görev en az bir `AC-*` ve ölçülebilir DoD ölçütüne bağlanır. |
| 3 | Küçük ve test edilebilir parçalar | Bir görev tek bir katman veya tek bir alt modüle odaklanır; ideal değişiklik boyutu tek incelemede okunabilecek düzeydedir. |
| 4 | Kapsam genişletmeme | MVP dışı özellikler (geçmiş fiyat indirme, bulut senkronizasyonu, alt hesap vb.) görevde istenmedikçe eklenmez. |
| 5 | Mimari değişikliklerde onay | Katman sınırı, veri şeması, harici paket veya fiyat sağlayıcı değişikliği önce ADR taslağı + insan onayına sunulur. |
| 6 | Finansal hesaplamalara otomatik test | `src/domain/` altındaki her fonksiyon için en az bir normal durum + kenar durum Vitest testi yazılır; sayısal beklentiler bağımsız doğrulanır. |
| 7 | Test edilmemiş kod tamamlanmamıştır | `npm test`, `npm run typecheck` ve `npm run build` çıktıları yeşil olmadan görev "tamamlandı" işaretlenmez. |
| 8 | Değişiklikleri dokümante et | Davranış, şema, arayüz veya karar değiştiğinde ilgili `docs/` dosyası aynı görevde güncellenir. |
| 9 | Kritik değişikliklerde insan onayı | Aşağıdaki Bölüm 5'te listelenen onay kapıları geçilmeden birleştirme/uygulama yapılmaz. |
| 10 | Bağımsız inceleme | Her kod ve doküman çıktısı, üretenden farklı bir inceleme adımı (`qa` veya `architect`) tarafından kontrol edilir. |

---

## 3. Altı Adımlı Geliştirme İş Akışı

```mermaid
flowchart LR
    S1["1. Tanımla\n(Görev + AC + Kapsam)"] --> S2["2. Tasarla\n(Sözleşme + Test Planı)"]
    S2 --> G1{"Mimari / Şema /\nFinansal Etki?"}
    G1 -- Evet --> H1["İnsan Onayı\n(Tasarım Kapısı)"]
    G1 -- Hayır --> S3["3. Geliştir\n(Kod + Doküman)"]
    H1 --> S3
    S3 --> S4["4. Test Et\n(Unit + Int + Type + Build)"]
    S4 -- Hata --> S3
    S4 -- Geçti --> S5["5. İncele\n(Bağımsız Review)"]
    S5 -- Bulgular --> S3
    S5 -- Uygun --> S6["6. Onayla\n(Proje Sahibi Kabul)"]
    S6 --> Done["Tamamlandı"]
```

### Adım Detayları

1. **Tanımla:** Görev kartı (`TASK-*`) açılır; hedef, girdi/çıktı, kapsam dışı maddeler ve `AC-*` referansları netleştirilir.
2. **Tasarla:** Değişecek dosyalar, fonksiyon/arayüz imzaları, kenar durumlar ve test senaryoları listelenir.
3. **Geliştir:** Sorumlu agent, [05-kodlama-standartlari.md](05-kodlama-standartlari.md) kurallarına göre yalnızca görev kapsamındaki dosyaları günceller.
4. **Test Et:** Otomatik testler, tip kontrolü ve derleme çalıştırılır; başarısız testler düzeltilmeden sonraki adıma geçilmez.
5. **İncele:** Bağımsız inceleme kontrol listesi (Bölüm 4) üzerinden bulgular (`Kritik`, `Önemli`, `Öneri`) raporlanır. `Kritik` ve `Önemli` bulgular çözülmeden onay verilmez.
6. **Onayla:** Proje Sahibi çıktıyı ve test kanıtlarını değerlendirerek görevi kabul eder veya revizyon ister.

---

## 4. Bağımsız Kod İnceleme Kontrol Listesi

Her incelemede aşağıdaki maddeler kontrol edilir:

### 4.1. Kapsam ve Mimari
- [ ] Değişiklik yalnızca atanmış `TASK-*` kapsamıyla sınırlı mı?
- [ ] Katman bağımlılık yönü korunmuş mu (`domain` hiçbir üst katmanı/React/Dexie/fetch import etmiyor mu)?
- [ ] Repository ve Provider arayüzleri bypass edilmeden kullanılmış mı?
- [ ] Gereksiz soyutlama veya MVP dışı altyapı eklenmiş mi?

### 4.2. Finansal Güvenlik ve Doğruluk
- [ ] Para ve miktar işlemlerinde JS `number` aritmetiği yerine `decimal.js` kullanılmış mı?
- [ ] Kronolojik sıralama (`date ASC`, tür önceliği, `sequence`, `createdAt`, `id`) doğru uygulanmış mı?
- [ ] Negatif varlık engeli (`NEGATIVE_HOLDING_ERROR`) ve `strictCashMode` davranışı korunmuş mu?
- [ ] Eksik fiyat veya kur durumunda `0` üretmek yerine `null` ve açık hata/uyarı kodu döndürülüyor mu?
- [ ] TWR hesabında dış nakit akışları kazançtan ayrıştırılmış ve eksik günde sonuç üretilmemiş mi?

### 4.3. Veri Bütünlüğü ve Güvenlik
- [ ] IndexedDB şema değişikliği varsa `schemaVersion` artırılmış ve migration yazılmış mı?
- [ ] JSON geri yükleme ve CSV/Excel içe aktarma `zod` ile doğrulanıyor mu?
- [ ] Soft delete (`isActive = false`) uygulanan kişilerin verileri korunuyor ve Genel Bakış'tan dışlanıyor mu?
- [ ] Kullanıcıdan gelen metinler/notlar güvenli şekilde render ediliyor mu (`dangerouslySetInnerHTML` yok mu)?

### 4.4. Test ve Dokümantasyon
- [ ] Normal, sınır ve hata durumlarını kapsayan testler mevcut ve yeşil mi?
- [ ] `09-test-senaryolari.md` içindeki ilgili `TS-*` senaryoları otomatik teste bağlanmış mı?
- [ ] İlgili `docs/` dokümanları davranış değişikliğiyle uyumlu mu?

---

## 5. Zorunlu İnsan Onay Kapıları (Approval Gates)

Aşağıdaki durumlarda agent çalışmayı durdurur ve Proje Sahibi'nden açık onay bekler:

| Kapı | Tetikleyici Durum | Gerekli Girdi |
|---|---|---|
| **G1 — Faz Geçişi** | Aşama 1–3 dokümantasyondan Aşama 4 kodlamaya geçiş, veya Aşama 5 → 6 geçişi | Önceki aşamanın tamamlanmış çıktıları ve doğrulama raporu |
| **G2 — Veri Şeması / Migration** | Dexie tablo yapısı, indeks, `BackupEnvelopeV1` şeması veya `importHash` formülünde değişiklik | Etki analizi, migration stratejisi, geriye dönük uyumluluk notu |
| **G3 — Finansal Kural Değişikliği** | WAC, komisyon, FX dönüşümü, nakit kontrolü, TWR formülü veya yuvarlama politikası değişikliği | Öncesi/sonrası sayısal örnek karşılaştırması + ADR güncellemesi |
| **G4 — Yeni Bağımlılık / Dış API** | `package.json` içine yeni kütüphane ekleme veya yeni piyasa veri sağlayıcısı bağlama | Gerekçe, lisans/CORS/rate-limit değerlendirmesi, alternatif analizi |
| **G5 — Yıkıcı Veri İşlemi** | Gerçek kullanıcı verisini silebilecek, sıfırlayabilecek veya üzerine yazabilecek akışların tasarımı/değişikliği | Onay penceresi, yedek alma uyarısı ve geri alma davranışı |
| **G6 — Kapsam / Gereksinim Değişikliği** | `README.md` MVP kapsamı dışında özellik ekleme veya bir MVP kriterini erteleme | Etki özeti ve güncellenmiş görev/kabul kriteri listesi |

---

## 6. Hata ve Eskalasyon Kuralları

1. Bir agent aynı hatayı iki kez düzeltmeyi deneyip çözemezse tahmin yürütmeyi bırakır; kök neden bulgularını, denenen yaklaşımları ve seçenekleri `coordinator` / Proje Sahibi'ne sunar.
2. Gereksinimler arasında çelişki veya belirsizlik tespit edildiğinde kod yazmak yerine çelişki dokümante edilir ve karar kapısına taşınır.
3. Harici piyasa veri sağlayıcısında erişim/CORS/rate-limit değişikliği oluşursa ilgili sağlayıcı adaptörü devre dışı bırakılır, manuel fiyat girişi çalışmaya devam eder ve durum raporlanır.
