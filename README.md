# KİŞİSEL YATIRIM PORTFÖY YÖNETİM SİSTEMİ
## Genel Proje Özeti v1.0

**Proje türü:** Web tabanlı yatırım portföy yönetim uygulaması  
**Geliştirme yaklaşımı:** AI-First Development  
**Teknoloji:** Vite + React + TypeScript + IndexedDB  
**Geliştirme ortamı:** Visual Studio Code  
**Hedef platform:** Modern web tarayıcıları  
**Veri saklama:** İlk sürümde yerel veritabanı  
**Durum:** Gereksinimler belirlenmiş, geliştirme öncesi referans dokümanı

---

# 1. PROJENİN AMACI VE KAPSAMI

## 1.1. Projenin amacı

Bu projenin amacı, birden fazla kişiye ait yatırım portföylerinin tek bir uygulama üzerinden, birbirinden bağımsız olarak yönetilmesini sağlamaktır.

Uygulama, yatırım işlemlerinin kayıt altına alınmasını, mevcut varlıkların güncel değerlerinin hesaplanmasını ve yatırım performansının analiz edilmesini sağlayacaktır.

Temel kullanım senaryosu, aile bireylerinin yatırımlarını yöneten tek bir kullanıcının tüm finansal hareketleri merkezi bir arayüz üzerinden takip etmesidir.

Başlangıçta yönetilecek portföyler:

- Ahmet
- Mehmet
- Veli

Ancak uygulama bu kişilerle sınırlı olmayacaktır.

Yeni portföy sahipleri eklenebilecek, mevcut kişilerin isimleri değiştirilebilecek ve kişiler pasife alınabilecektir.

## 1.2. Temel hedefler

Uygulama aşağıdaki sorulara kolayca cevap verebilmelidir:

1. Her kişinin toplam yatırımı bugün ne kadar değerli?
2. Hangi yatırım araçlarına ne kadar para yatırıldı?
3. Hangi yatırımlar kârda, hangileri zararda?
4. Toplam gerçekleşmiş kâr/zarar ne kadar?
5. Elde tutulan varlıkların gerçekleşmemiş kâr/zararı ne kadar?
6. Portföye toplam ne kadar para eklendi veya çekildi?
7. Her kişinin nakit bakiyesi ne kadar?
8. Portföyün ne kadarı kripto, hisse, altın, döviz veya fonlardan oluşuyor?
9. Yatırım performansı zaman içerisinde nasıl değişiyor?
10. Tüm portföylerin toplam finansal durumu nedir?

## 1.3. Tasarım yaklaşımı

CoinMarketCap Portfolio ekranı referans alınacaktır.

Uygulama:

- Sade
- Modern
- Anlaşılır
- Hızlı
- Veri odaklı
- Gereksiz özelliklerden arındırılmış

olmalıdır.

Öncelik, çok sayıda özelliğe sahip olmak değil, temel ihtiyaçları güvenilir şekilde karşılamaktır.

## 1.4. Desteklenen yatırım kategorileri

İlk sürümde aşağıdaki yatırım kategorileri desteklenecektir:

1. Kripto paralar
2. BIST hisseleri
3. ABD hisseleri
4. Altın ve gümüş
5. Döviz
6. Yatırım fonları

Her kategoride birden fazla yatırım aracı bulunabilecektir.

Kullanıcı, hazır yatırım araçları arasından seçim yapabilecek veya özel yatırım aracı tanımlayabilecektir.

---

# 2. EKRANLAR VE KULLANICI DENEYİMİ

## 2.1. Genel ekran yapısı

Uygulama mümkün olduğunca az sayıda ana ekran içerecektir.

Temel ekranlar:

1. Portföy ve Genel Bakış
2. İşlem Geçmişi
3. Kişi Yönetimi
4. Yatırım Aracı Yönetimi
5. Veri Yönetimi
6. Ayarlar

İşlem ekleme ve düzenleme işlemleri ayrı sayfalara geçmek yerine açılır form üzerinden gerçekleştirilebilecektir.

## 2.2. Portföy ekranı

Uygulamanın ana ekranıdır.

Üst bölümde dinamik portföy sekmeleri bulunacaktır.

Örnek:

**Genel Bakış | Ahmet | Mehmet | Veli**

Sekmeler arasında geçiş yapıldığında ilgili portföyün bilgileri gösterilecektir.

### Portföy özet kartları

Her portföyde dört temel kart bulunacaktır:

**1. Güncel Portföy Değeri**

Nakit ve yatırım araçlarının güncel toplam değeri.

**2. Net Yatırılan Sermaye**

Toplam para girişlerinden toplam para çıkışlarının çıkarılmasıyla hesaplanan tutar.

**3. Toplam Kâr/Zarar**

Güncel portföy değeri ile net yatırılan sermaye arasındaki fark.

**4. Getiri Yüzdesi**

Yeterli veri bulunduğunda zaman ağırlıklı getiri yöntemiyle hesaplanan performans.

Basit kâr/sermaye oranı ile TWR birbirine karıştırılmayacaktır.

### Yatırım araçları tablosu

Tabloda aşağıdaki alanlar bulunacaktır:

| Alan | Açıklama |
|---|---|
| Yatırım aracı | BTC, THYAO, AAPL vb. |
| Kategori | Kripto, BIST, ABD hissesi vb. |
| Miktar | Elde tutulan miktar |
| Ortalama maliyet | Ağırlıklı ortalama alış maliyeti |
| Güncel fiyat | Otomatik veya manuel fiyat |
| Güncel değer | Miktar × güncel fiyat |
| Kâr/Zarar | Gerçekleşmemiş kâr/zarar |
| Kâr/Zarar % | Maliyete göre getiri |

Tablo, yatırım araçlarının finansal durumunu tek bakışta gösterecektir.

Pozitif ve negatif değerler görsel olarak ayrıştırılacaktır.

## 2.3. Performans grafiği

Ana ekranda yatırım performansını gösteren bir grafik bulunacaktır.

Grafik, para giriş ve çıkışlarının yatırım kazancı olarak değerlendirilmediği zaman ağırlıklı getiri yaklaşımını kullanacaktır.

Tarih seçenekleri:

- 1 Gün
- 7 Gün
- 1 Ay
- 3 Ay
- 1 Yıl
- Tüm Zamanlar

İlk sürümde geçmiş piyasa fiyatları otomatik olarak indirilmeyecektir.

Bu nedenle:

- Mevcut günlük portföy değerleri kaydedilecektir.
- Yeterli veri bulunan dönemlerde performans hesaplanacaktır.
- Eksik dönemler kullanıcıya bildirilecektir.
- Eksik verilerden tahmini performans üretilmeyecektir.

Geçmiş fiyat entegrasyonu sonraki sürümlerde eklenecektir.

## 2.4. Varlık dağılımı

Portföyün yatırım kategorilerine göre dağılımı gösterilecektir.

Örneğin:

- Kripto: %30
- BIST: %25
- ABD hisseleri: %20
- Altın/gümüş: %15
- Nakit: %10

Bu değerler örnektir.

Dağılım, güncel portföy değerleri üzerinden hesaplanacaktır.

## 2.5. Genel Bakış ekranı

Genel Bakış ekranında yalnızca aktif kişilerin portföyleri toplama dahil edilecektir.

Gösterilecek bilgiler:

- Tüm aktif portföylerin toplam değeri
- Toplam net yatırılan sermaye
- Toplam kâr/zarar
- Kişi bazında portföy değerleri
- Genel yatırım kategorisi dağılımı

Genel portföy performansı, uygun tarihsel veriler üzerinden birleşik portföy olarak hesaplanacaktır.

Kişilerin getiri yüzdelerinin basit aritmetik ortalaması kullanılmayacaktır.

Pasif kişiler Genel Bakış hesaplamalarına dahil edilmeyecektir.

---

# 3. KİŞİ VE PORTFÖY YÖNETİMİ

## 3.1. Dinamik kişi yönetimi

Kişiler uygulama içerisinde yönetilebilir olacaktır.

Desteklenen işlemler:

- Yeni kişi ekleme
- Kişi ismini değiştirme
- Kişiyi pasife alma
- Pasif kişileri listeleme
- Pasif kişilerin geçmiş verilerini görüntüleme
- Pasif kişinin ismini düzenleme
- Pasif kişiyi yeniden aktifleştirme

## 3.2. Kişi silme davranışı

Kişiler fiziksel olarak silinmeyecektir.

Silme işlemi, teknik olarak **soft delete** yaklaşımıyla uygulanacaktır.

Bir kişi pasife alındığında:

- Aktif portföy sekmelerinden kaldırılır.
- Genel Bakış hesaplamalarından çıkarılır.
- Tüm işlemleri veritabanında korunur.
- Nakit hareketleri korunur.
- Geçmiş analiz verileri korunur.
- İstenirse yeniden aktif hale getirilebilir.

## 3.3. Portföy bağımsızlığı

Her kişinin portföyü tamamen bağımsızdır.

Kişilerin:

- Nakit bakiyeleri
- Yatırım araçları
- İşlem geçmişleri
- Para giriş/çıkışları
- Kâr/zarar hesaplamaları

birbirinden ayrı tutulacaktır.

İlk sürümde banka, aracı kurum veya kripto borsası bazında alt hesap yönetimi bulunmayacaktır.

---

# 4. İŞLEM YÖNETİMİ

## 4.1. İşlem türleri

Dört temel işlem türü bulunacaktır:

1. Alış
2. Satış
3. Para yatırma
4. Para çekme

## 4.2. İşlem ekleme

Tek bir işlem formu kullanılacaktır.

Seçilen işlem türüne göre form alanları değişecektir.

### Alış ve satış işlemleri

Kaydedilecek bilgiler:

- Portföy sahibi
- Yatırım aracı
- İşlem türü
- İşlem tarihi
- Miktar
- Birim fiyat
- İşlem para birimi
- Komisyon
- Komisyon para birimi
- Not

### Para yatırma ve çekme

Kaydedilecek bilgiler:

- Portföy sahibi
- İşlem türü
- Tarih
- Tutar
- Para birimi
- Not

## 4.3. Geçmiş tarihli işlemler

Kullanıcı geçmişte gerçekleştirdiği işlemleri sisteme kaydedebilecektir.

İşlemlerin gerçek tarihleri, fiyatları ve miktarları kullanılacaktır.

Örneğin altı ay önce yapılan bir alış işlemi bugün sisteme girilebilecektir.

İşlemler, kayıt oluşturulma tarihine göre değil, finansal işlem tarihine göre hesaplamalara dahil edilecektir.

## 4.4. İşlem geçmişi ekranı

Tüm işlemler tek bir ekranda görüntülenecektir.

Filtreler:

- Kişi
- Tarih aralığı
- İşlem türü
- Yatırım kategorisi
- Yatırım aracı

İşlemler tarih sırasına göre listelenecektir.

## 4.5. İşlem düzenleme ve silme

Kullanıcı mevcut işlemleri düzenleyebilecek ve silebilecektir.

Silme işleminden önce onay istenecektir.

Bir işlem değiştirildiğinde:

- İlgili nakit bakiyeleri
- Varlık miktarları
- Ortalama maliyetler
- Gerçekleşmiş kâr/zarar
- Gerçekleşmemiş kâr/zarar
- Portföy toplamları
- Etkilenen performans hesaplamaları

yeniden değerlendirilecektir.

İşlem değişiklikleri finansal tutarsızlık oluşturuyorsa sistem kullanıcıyı uyaracak ve geçersiz değişiklikleri engelleyecektir.

---

# 5. NAKİT VE PARA HAREKETLERİ

## 5.1. Nakit yönetimi

Nakit bakiyeler portföyün bir parçasıdır.

TL ve USD nakit bakiyeleri ayrı takip edilecektir.

Örneğin:

- TL nakit: 25.000 TL
- USD nakit: 1.500 USD

Bu tutarlar portföy toplamına dahil edilecektir.

## 5.2. Nakit hareketleri

**Para yatırma:**
Nakit bakiyesini artırır.

**Para çekme:**
Nakit bakiyesini azaltır.

**Alış:**
İlgili para birimindeki nakit bakiyesini azaltır.

**Satış:**
İlgili para birimindeki nakit bakiyesini artırır.

**Komisyon:**
İşlemin maliyetine veya net satış gelirine ve ilgili nakit bakiyesine yansıtılır.

## 5.3. Sermaye ve yatırım kazancı ayrımı

Portföye eklenen para yatırım kazancı olarak değerlendirilmez.

Portföyden çekilen para da yatırım zararı olarak değerlendirilmez.

Örneğin:

Başlangıç sermayesi: 100.000 TL  
Eklenen para: 50.000 TL  
Çekilen para: 20.000 TL  
Güncel portföy: 150.000 TL

Net yatırılan sermaye:

100.000 + 50.000 − 20.000 = **130.000 TL**

Toplam kâr:

150.000 − 130.000 = **20.000 TL**

Bu örnek, bütün tutarların aynı para biriminde olduğu durumu göstermektedir.

---

# 6. FİNANSAL HESAPLAMA KURALLARI

Finansal hesaplamalar uygulamanın en kritik bileşenidir.

Hesaplama mantığı kullanıcı arayüzünden ve veritabanından bağımsız bir domain katmanında geliştirilecektir.

## 6.1. Maliyet hesaplama yöntemi

**Ağırlıklı ortalama maliyet yöntemi kullanılacaktır.**

Yeni alış işlemlerinde toplam maliyet ve toplam miktar üzerinden ortalama maliyet yeniden hesaplanacaktır.

Satışlarda satılan miktarın maliyeti mevcut ağırlıklı ortalama üzerinden belirlenecektir.

Komisyonlar maliyet ve net gelir hesaplamalarına dahil edilecektir.

## 6.2. Gerçekleşmiş kâr/zarar

Satılan yatırım araçlarından elde edilen net gelir ile satılan miktarın maliyeti arasındaki farktır.

**Gerçekleşmiş K/Z = Net Satış Geliri − Satılan Miktarın Maliyeti**

## 6.3. Gerçekleşmemiş kâr/zarar

Elde tutulan yatırım araçlarının güncel değeri ile kalan maliyeti arasındaki farktır.

**Gerçekleşmemiş K/Z = Güncel Değer − Kalan Maliyet**

## 6.4. Toplam portföy değeri

**Portföy Değeri = Nakit Bakiyeler + Yatırım Araçlarının Güncel Değerleri**

Tüm tutarlar seçilen gösterim para birimine dönüştürülerek hesaplanacaktır.

## 6.5. Toplam kâr/zarar

**Toplam K/Z = Güncel Portföy Değeri − Net Yatırılan Sermaye**

Bu hesaplamanın güvenilir olması için portföyün başlangıç bakiyeleri ve dış para hareketleri eksiksiz kaydedilmiş olmalıdır.

## 6.6. Getiri hesaplama yöntemi

Yatırım performansında **Time-Weighted Return (TWR)** yöntemi kullanılacaktır.

Bu yöntem, dış para giriş ve çıkışlarının yatırım performansı üzerindeki etkisini ayrıştıracaktır.

TWR hesaplamaları için gerekli tarihsel değerler bulunmadığında sonuç üretilmeyecektir.

## 6.7. Para birimi dönüşümü

Uygulamada TL ve USD arasında gösterim değiştirilebilecektir.

Kurallar:

- Güncel portföy değerlerinde güncel döviz kuru kullanılır.
- Geçmiş işlemlerde işlem tarihindeki döviz kuru esas alınır.
- Tarihsel kur verisi yoksa manuel giriş yapılabilir.
- Eksik kur bilgisiyle tahmini sonuç üretilmez.

Farklı para birimlerindeki kâr/zarar değerleri dönüştürülürken tarihsel maliyetler ve güncel değerler kendi ilgili kurlarıyla ele alınacaktır.

## 6.8. Finansal hesaplama güvenliği

Hesaplamalarda:

- Ondalık hassasiyet korunacaktır.
- Finansal tutarlarda kontrolsüz kayan nokta işlemlerinden kaçınılacaktır.
- Negatif varlık miktarına yol açan işlemler engellenecektir.
- Geçersiz nakit hareketleri kontrol edilecektir.
- Eksik fiyatlar açıkça bildirilecektir.
- Hesaplanamayan değerler sıfır olarak gösterilmeyecektir.

---

# 7. GÜNCEL FİYAT YÖNETİMİ

## 7.1. Otomatik güncel fiyatlar

İlk sürümde güncel piyasa fiyatlarının internetten alınması hedeflenmektedir.

Desteklenecek kategoriler:

- Kripto
- BIST
- ABD hisseleri
- Altın/gümüş
- Döviz
- Fonlar

Fiyat sağlayıcıları kategori bazında farklı olabilir.

Sağlayıcıların kullanılabilirliği, veri gecikmeleri, erişim koşulları ve kapsadıkları yatırım araçları entegrasyon aşamasında doğrulanacaktır.

## 7.2. Manuel fiyat değiştirme

Kullanıcı otomatik gelen fiyatları değiştirebilecektir.

Fiyat önceliği:

1. Manuel olarak belirlenmiş fiyat
2. Güncel otomatik fiyat
3. Son kayıtlı fiyat

Manuel fiyat kaldırıldığında otomatik fiyat kullanılacaktır.

## 7.3. Fiyat bilgileri

Her fiyat kaydında:

- Yatırım aracı
- Fiyat
- Para birimi
- Fiyat kaynağı
- Son güncelleme zamanı

bilgileri tutulacaktır.

Güncel olmayan fiyatlar açıkça işaretlenecektir.

## 7.4. Geçmiş fiyatlar

İlk sürümde geçmiş piyasa fiyatları otomatik olarak indirilmeyecektir.

Geçmiş fiyat entegrasyonu sonraki sürümlere bırakılmıştır.

---

# 8. VERİ YÖNETİMİ

## 8.1. Yerel veritabanı

İlk sürümde IndexedDB kullanılacaktır.

Veriler kullanıcının tarayıcısında saklanacaktır.

Sunucu tabanlı bir veritabanı zorunlu olmayacaktır.

## 8.2. Excel/CSV içe aktarma

Kullanıcı geçmiş yatırım işlemlerini Excel veya CSV dosyasından içe aktarabilecektir.

İçe aktarma süreci:

1. Dosya seçimi
2. Verilerin okunması
3. Sütunların eşleştirilmesi
4. Verilerin doğrulanması
5. Önizleme
6. Hataların gösterilmesi
7. Onay
8. Veritabanına kayıt

Hatalı veya eksik kayıtlar kullanıcıya bildirilecektir.

Aynı işlemlerin tekrar aktarılmasını önlemeye yönelik kontroller uygulanacaktır.

## 8.3. JSON yedekleme

Tüm uygulama verileri JSON formatında dışa aktarılabilecektir.

Yedek dosyası:

- Kişileri
- Yatırım araçlarını
- İşlemleri
- Para hareketlerini
- Fiyat kayıtlarını
- Günlük portföy kayıtlarını
- Uygulama ayarlarını

içerecektir.

## 8.4. JSON geri yükleme

Kullanıcı daha önce oluşturduğu yedeği geri yükleyebilecektir.

Geri yükleme öncesinde:

- Dosya formatı doğrulanacak.
- Veri şeması kontrol edilecek.
- Hatalı kayıtlar tespit edilecek.
- Mevcut verilerin etkilenme durumu gösterilecek.
- Kullanıcıdan onay alınacaktır.

## 8.5. Günlük portföy kayıtları

Uygulama açıkken mevcut fiyatlar üzerinden günlük portföy değerleri kaydedilecektir.

Kayıtlarda:

- Tarih
- Portföy sahibi
- Portföy değeri
- Para birimi
- Kullanılan fiyatların güncellik bilgileri

bulunacaktır.

Uygulamanın kapalı olduğu günlerde otomatik kayıt oluşturulması garanti edilmeyecektir.

Eksik günler performans analizlerinde açıkça belirtilecektir.

---

# 9. VERİ MODELİ

İlk sürümün temel veri varlıkları aşağıdaki gibi olacaktır.

| Varlık | Sorumluluk |
|---|---|
| Person | Portföy sahibi |
| Asset | Yatırım aracı |
| Transaction | Alış/satış işlemleri |
| CashMovement | Para yatırma/çekme |
| MarketPrice | Piyasa fiyatları |
| PriceOverride | Manuel fiyatlar |
| ExchangeRate | Döviz kurları |
| PortfolioSnapshot | Günlük portföy kayıtları |
| AppSettings | Uygulama ayarları |

## 9.1. Veri modeli kuralları

- Tüm kayıtların benzersiz UUID kimlikleri olacaktır.
- Kişiler aktif/pasif durum bilgisine sahip olacaktır.
- Finansal işlemler tarih bilgisiyle saklanacaktır.
- İşlem para birimleri açıkça tutulacaktır.
- Komisyon tutarı ve para birimi saklanacaktır.
- Finansal tutarlarda hassasiyet korunacaktır.
- Veri şeması sürümlendirilecektir.
- Oluşturulma ve güncellenme zamanları tutulacaktır.

## 9.2. Veri bütünlüğü

Bir işlem değiştirildiğinde finansal sonuçlar işlem tarihinden itibaren yeniden değerlendirilecektir.

Geçmiş bir işlemde yapılan değişiklik:

- Sonraki maliyetleri
- Sonraki satış kârlarını
- Nakit bakiyelerini
- Güncel varlık miktarlarını
- Geçmiş portföy analizlerini

etkileyebilir.

Bu nedenle hesaplamalar yalnızca mevcut toplamlar üzerinden değil, gerektiğinde kronolojik işlem geçmişinden yeniden üretilecektir.

---

# 10. TEKNİK MİMARİ

## 10.1. Teknoloji yığını

| Bileşen | Teknoloji |
|---|---|
| Geliştirme ortamı | VS Code |
| Proje altyapısı | Vite |
| Arayüz | React |
| Programlama dili | TypeScript |
| Veritabanı | IndexedDB |
| Veri erişimi | Repository Pattern |
| Mimari | Katmanlı, modüler yapı |
| Piyasa verileri | API adaptörleri |
| Dosya aktarımı | Excel/CSV/JSON |
| Test | Otomatik test altyapısı |

## 10.2. Mimari katmanlar

### Presentation Layer

Kullanıcı arayüzünden sorumludur.

- Sayfalar
- Bileşenler
- Formlar
- Grafikler
- Kullanıcı etkileşimleri

### Application Layer

Uygulama iş akışlarını yönetir.

- İşlem ekleme
- İşlem düzenleme
- İşlem silme
- Portföy oluşturma
- Veri içe aktarma
- Veri dışa aktarma

### Domain Layer

Finansal iş kurallarını içerir.

- Maliyet hesaplama
- Nakit hesaplama
- Kâr/zarar
- Portföy değerleme
- TWR
- Döviz dönüşümü

### Infrastructure Layer

Dış sistemlerle iletişimi sağlar.

- IndexedDB
- Piyasa fiyat servisleri
- Dosya işlemleri
- Yedekleme
- Gelecekteki bulut entegrasyonları

## 10.3. Mimari ilkeler

- Finansal hesaplamalar React bileşenlerinin içinde yapılmayacaktır.
- Domain katmanı veritabanından bağımsız olacaktır.
- Veri erişimi arayüzler üzerinden gerçekleştirilecektir.
- Fiyat sağlayıcıları değiştirilebilir olacaktır.
- Modüller düşük bağımlılıkla geliştirilecektir.
- Kodlar test edilebilir yapıda olacaktır.
- Gereksiz soyutlamalardan kaçınılacaktır.

## 10.4. Bulut senkronizasyonuna hazırlık

İlk sürüm yerel çalışacaktır.

Ancak gelecekte bulut senkronizasyonu eklenebilmesi için:

- Veri erişim katmanı soyutlanacaktır.
- UUID kullanılacaktır.
- Kayıtların değişiklik zamanları tutulacaktır.
- Veri şeması sürümlendirilecektir.
- Yerel ve uzak veri kaynakları için adaptör eklenebilecek yapı oluşturulacaktır.

Bulut senkronizasyonu ilk sürümde geliştirilmeyecektir.

---

# 11. AI-FIRST GELİŞTİRME STRATEJİSİ

## 11.1. Temel yaklaşım

Projenin analiz, tasarım, kodlama, test ve dokümantasyon süreçleri yapay zekâ teknolojileri kullanılarak yürütülecektir.

Kullanıcı, projenin teknik ve ürün kararlarından sorumlu olacaktır.

AI agent'ları geliştirme faaliyetlerini gerçekleştirecektir.

## 11.2. İnsan ve yapay zekâ sorumlulukları

### Proje sahibi

- Gereksinimleri belirler.
- Teknik kararları onaylar.
- Mimari önerileri değerlendirir.
- Geliştirme çıktılarını kontrol eder.
- Kritik değişiklikleri onaylar.
- Nihai kabul testlerini değerlendirir.

### AI agent'ları

- Gereksinimleri teknik görevlere dönüştürür.
- Mimari öneriler hazırlar.
- Kod geliştirir.
- Test senaryoları oluşturur.
- Testleri çalıştırır.
- Hataları analiz eder.
- Kod incelemesi gerçekleştirir.
- Dokümantasyonu günceller.

## 11.3. Agent tabanlı çalışma

Geliştirme görevleri uzmanlık alanlarına ayrılacaktır.

Olası sorumluluk alanları:

- Proje koordinasyonu
- Yazılım mimarisi
- Finansal domain
- Frontend geliştirme
- Veri ve entegrasyon geliştirme
- Test ve kalite kontrol

Agent sayısı, görev paylaşımı ve çalışma mekanizması ayrı bir organizasyon dokümanında belirlenecektir.

## 11.4. Agent çalışma ilkeleri

1. Agent'lar onaylanmış gereksinimleri referans alacaktır.
2. Her görev açık kabul kriterlerine sahip olacaktır.
3. Görevler küçük ve test edilebilir parçalara ayrılacaktır.
4. Agent'lar kapsamı kendiliğinden genişletmeyecektir.
5. Mimari değişiklikler onaya sunulacaktır.
6. Finansal hesaplamalar otomatik testlerle doğrulanacaktır.
7. Test edilmemiş kod tamamlanmış kabul edilmeyecektir.
8. Yapılan değişiklikler dokümante edilecektir.
9. Kritik değişikliklerde insan onayı alınacaktır.
10. Agent çıktıları bağımsız incelemeden geçirilecektir.

## 11.5. AI geliştirme için dokümantasyon

Proje geliştirme sürecinde aşağıdaki dokümanlar oluşturulacaktır:

- Genel Proje Özeti
- Teknik Mimari
- Veri Modeli
- Finansal Hesaplama Kuralları
- Agent Organizasyonu
- Kodlama Standartları
- Görev Tanımları
- Kabul Kriterleri
- Test Senaryoları
- Mimari Karar Kayıtları

Bu dokümanlar agent'ların ortak çalışma referansı olacaktır.

---

# 12. GELİŞTİRME AŞAMALARI

## Aşama 1: Proje organizasyonu

- Agent rollerinin belirlenmesi
- Agent çalışma kurallarının oluşturulması
- Geliştirme iş akışının tanımlanması
- Kod inceleme mekanizmasının belirlenmesi
- Onay süreçlerinin tanımlanması

## Aşama 2: Teknik tasarım

- Uygulama mimarisi
- Klasör yapısı
- Veri modelleri
- Repository arayüzleri
- Finansal hesaplama kuralları
- Test stratejisi

## Aşama 3: UI/UX tasarımı

- Ana ekran tasarımı
- Portföy ekranı
- İşlem geçmişi
- İşlem ekleme formu
- Kişi yönetimi
- Veri yönetimi

## Aşama 4: Proje altyapısı

- Vite kurulumu
- React ve TypeScript yapılandırması
- IndexedDB altyapısı
- Test altyapısı
- Temel uygulama iskeleti

## Aşama 5: Finansal çekirdek

- İşlem yönetimi
- Nakit hesaplamaları
- Ağırlıklı ortalama maliyet
- Gerçekleşmiş kâr/zarar
- Gerçekleşmemiş kâr/zarar
- Portföy değerleme
- Döviz dönüşümleri
- TWR hesaplamaları

## Aşama 6: Kullanıcı arayüzü

- Portföy ekranları
- İşlem formları
- İşlem geçmişi
- Kişi yönetimi
- Finansal tablolar
- Grafikler

## Aşama 7: Entegrasyonlar

- Güncel fiyat servisleri
- Manuel fiyat yönetimi
- Excel/CSV içe aktarma
- JSON yedekleme
- JSON geri yükleme

## Aşama 8: Test ve doğrulama

- Birim testleri
- Entegrasyon testleri
- Finansal hesaplama testleri
- Veri bütünlüğü testleri
- Kullanıcı kabul testleri
- Gerçek yatırım verileriyle doğrulama

---

# 13. MVP KAPSAMI

İlk sürümde bulunacak özellikler:

### Portföy yönetimi
- Dinamik kişi yönetimi
- Bağımsız portföyler
- Pasif kişi yönetimi
- Genel Bakış
- TL/USD gösterimi

### İşlem yönetimi
- Alış/satış
- Para yatırma/çekme
- Komisyon
- Not
- Geçmiş tarihli işlem
- İşlem düzenleme
- İşlem silme

### Finansal hesaplamalar
- Ağırlıklı ortalama maliyet
- Güncel portföy değeri
- Net yatırılan sermaye
- Gerçekleşmiş kâr/zarar
- Gerçekleşmemiş kâr/zarar
- TWR
- Döviz dönüşümü

### Görselleştirme
- Portföy özet kartları
- Yatırım araçları tablosu
- Kategori dağılımı
- Veri yeterliliğine bağlı performans grafiği

### Entegrasyonlar
- Otomatik güncel fiyatlar
- Manuel fiyat değiştirme
- Excel/CSV içe aktarma
- JSON yedekleme ve geri yükleme

### Veri yönetimi
- IndexedDB
- Günlük portföy kayıtları
- Veri doğrulama
- Veri şeması sürümlendirme

---

# 14. SONRAKİ SÜRÜMLER

İlk sürümden sonraya bırakılan özellikler:

1. Geçmiş piyasa fiyatlarının otomatik alınması
2. Eksik geçmiş portföy değerlerinin tamamlanması
3. Gelişmiş tarihsel performans analizleri
4. Bulut senkronizasyonu
5. Çoklu cihaz desteği
6. İhtiyaç halinde yeni yatırım kategorileri

Bu özellikler için ilk sürümde gerekli mimari esneklik sağlanacaktır.

Ancak kullanılmayacak altyapılar önceden gereksiz yere geliştirilmeyecektir.

---

# 15. KALİTE VE KABUL KRİTERLERİ

İlk sürüm aşağıdaki koşulları karşıladığında tamamlanmış kabul edilecektir.

### Fonksiyonel kriterler

- Kişiler eklenebiliyor ve düzenlenebiliyor.
- Kişiler pasife alınabiliyor.
- Pasif kişilerin verileri korunuyor.
- Portföyler birbirinden bağımsız çalışıyor.
- Alış ve satış işlemleri kaydedilebiliyor.
- Para giriş/çıkışları takip edilebiliyor.
- Geçmiş işlemler içe aktarılabiliyor.
- İşlemler düzenlenebiliyor ve silinebiliyor.
- Güncel portföy değeri hesaplanabiliyor.
- TL/USD gösterimi çalışıyor.
- Manuel fiyat değişiklikleri uygulanabiliyor.
- JSON yedekleme ve geri yükleme çalışıyor.

### Finansal kriterler

- Ağırlıklı ortalama maliyet doğru hesaplanıyor.
- Kısmi satışlarda maliyet doğru düşülüyor.
- Gerçekleşmiş kâr/zarar doğru hesaplanıyor.
- Gerçekleşmemiş kâr/zarar doğru hesaplanıyor.
- Komisyonlar doğru yansıtılıyor.
- Para giriş/çıkışları yatırım kazancına dahil edilmiyor.
- Döviz dönüşümleri doğru uygulanıyor.
- Eksik fiyat ve kur verileri açıkça bildiriliyor.
- TWR yalnızca yeterli veri bulunduğunda hesaplanıyor.

### Teknik kriterler

- Uygulama tarayıcıda çalışıyor.
- Veriler IndexedDB'de saklanıyor.
- Veri şeması sürümlendiriliyor.
- Finansal hesaplamalar testlerle doğrulanıyor.
- Kod modüler ve sürdürülebilir yapıda.
- Veri erişim katmanı değiştirilebilir.
- Fiyat sağlayıcıları değiştirilebilir.
- Gelecekte bulut senkronizasyonu eklenebilecek mimari mevcut.

---

# 16. PROJENİN TEMEL GELİŞTİRME PRENSİBİ

Bu proje, yapay zekâ tarafından geliştirilecek ancak insan tarafından yönetilecek bir yazılım projesidir.

Temel prensip:

**Önce gereksinim, sonra tasarım, ardından kontrollü geliştirme ve doğrulama.**

Hiçbir geliştirme görevi yalnızca kod üretildiği için tamamlanmış kabul edilmeyecektir.

Her özellik:

1. Tanımlanacak.
2. Tasarlanacak.
3. Geliştirilecek.
4. Test edilecek.
5. İncelenecek.
6. Onaylanacak.

Projenin başarısı yalnızca uygulamanın çalışmasıyla değil, finansal sonuçlarının doğruluğu, verilerin güvenilirliği ve geliştirilen kodun sürdürülebilirliğiyle değerlendirilecektir.

**Genel Proje Özeti v1.0**