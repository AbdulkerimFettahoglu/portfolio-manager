# ADR-0002: IndexedDB, Dexie ve Repository Pattern

- **Durum:** Kabul Edildi
- **Tarih:** 2026-12-30
- **İlgili Dokümanlar:** [../02-teknik-mimari.md](../02-teknik-mimari.md), [../03-veri-modeli.md](../03-veri-modeli.md)

## Bağlam

İlk sürüm tamamen tarayıcıda, sunucusuz ve yerel veritabanı ile çalışacaktır. Yapısal finansal veriler (işlemler, nakit hareketleri, kurlar, snapshot'lar) `localStorage` sınırlarına ve sorgulama eksikliğine sığmaz. Ayrıca gelecekte bulut senkronizasyonu eklenebilmesi için veri erişiminin soyutlanması gerekmektedir.

## Karar

Yerel kalıcılık katmanı olarak **IndexedDB** üzerinde **`dexie`** kullanılacak ve tüm erişim `src/domain/ports/` altındaki `I*Repository` ve `IBackupStore` arayüzlerinin arkasına saklanacaktır. Tüm kayıtlar istemcide üretilen UUID `id`, `createdAt`, `updatedAt` ve sürümlendirilmiş şema (`schemaVersion`) kullanacaktır.

## Değerlendirilen Alternatifler

- **`localStorage`:** 5 MB civarı kota, senkron bloklama, indeks/transaction yokluğu nedeniyle reddedildi.
- **Ham IndexedDB API:** Verbose callback/request yapısı ve migration yönetim zorluğu nedeniyle reddedildi; `dexie` ince ve kararlı bir katman sağlar.
- **SQLite (WASM):** Daha büyük bundle boyutu ve tarayıcı OPFS karmaşıklığı v1 kapsamı için gereksiz görüldü.

## Sonuçlar

- **Olumlu:** Bileşik indeksler, atomik transaction'lar, net sürüm migration'ları ve `fake-indexeddb` ile hızlı entegrasyon testleri elde edilir.
- **Ödünleşim:** Tarayıcı verileri temizlenirse yerel DB silinebilir; bunu azaltmak için JSON yedekleme ve geri yükleme MVP kapsamına alınmıştır.
