# ADR-0005: Nakit Kontrol Politikası ve Para Birimi Kapsamı

- **Durum:** Kabul Edildi
- **Tarih:** 2026-12-30
- **İlgili Dokümanlar:** [../03-veri-modeli.md](../03-veri-modeli.md), [../04-finansal-hesaplama-kurallari.md](../04-finansal-hesaplama-kurallari.md)

## Bağlam

Kullanıcılar geçmiş işlemlerini tek tek veya Excel/CSV üzerinden aktarırken nakit yatırma kayıtlarını her zaman eksiksiz veya tam sırayla girmemiş olabilir. Katı bir engel bu akışı gereksiz yere bloke edebilir. Diğer yandan elde olmayan bir varlığın satılması (negatif miktar) ağırlıklı ortalama maliyeti ve gerçekleşmiş K/Z'yi matematiksel olarak bozar.

## Karar

1. İlk sürümde işlem ve nakit defteri para birimleri **`TRY` ve `USD`** ile sınırlandırılacaktır. (`EUR` gibi yabancı dövizler `FX` kategorisinde yatırım aracı olarak tutulabilir.)
2. **Negatif varlık miktarı** her koşulda **kesin olarak engellenir** (`NEGATIVE_HOLDING_ERROR`).
3. **Negatif nakit bakiyesi** varsayılan olarak **uyarı verir (`NEGATIVE_CASH_WARNING`)** ancak işlemi ve içe aktarmayı engellemez.
4. Ayarlar ekranında isteğe bağlı **`strictCashMode`** (varsayılan `false`) sunulur; açıldığında negatif nakde yol açan işlemler/importlar `INSUFFICIENT_CASH_ERROR` ile engellenir.

## Değerlendirilen Alternatifler

- **Negatif nakdi her zaman engellemek:** Geçmiş işlem aktarımı ve ilk kurulumda yüksek sürtünme yaratacağı için varsayılan yapılmadı.
- **v1'de TRY, USD ve EUR nakit defteri:** Tüm tarihsel çapraz kur matrisini (`EUR/TRY`, `EUR/USD`) ve kullanıcı giriş yükünü artıracağı için v2+'ya bırakıldı.

## Sonuçlar

- **Olumlu:** Veri girişi esnek ve gerçekçi kalırken maliyet/K/Z matematiği korunur; katı disiplin isteyen kullanıcı `strictCashMode`'u açabilir.
- **Ödünleşim:** `strictCashMode = false` iken kullanıcı eksi nakdi göz ardı ederse portföy toplam değeri bunu eksiltilmiş olarak yansıtır; bu durum belirgin amber rozetle görünür kılınır.
