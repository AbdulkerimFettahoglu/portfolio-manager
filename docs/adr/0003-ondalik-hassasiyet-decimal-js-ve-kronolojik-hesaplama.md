# ADR-0003: Ondalık Hassasiyet (`decimal.js`) ve Kronolojik Yeniden Hesaplama

- **Durum:** Kabul Edildi
- **Tarih:** 2026-12-30
- **İlgili Dokümanlar:** [../04-finansal-hesaplama-kurallari.md](../04-finansal-hesaplama-kurallari.md), [../03-veri-modeli.md](../03-veri-modeli.md)

## Bağlam

JavaScript `number` (IEEE 754) tipi `0.1 + 0.2 = 0.30000000000000004` gibi yuvarlama hataları üretir. Ayrıca geçmiş tarihli bir işlemin eklenmesi, düzenlenmesi veya silinmesi sonraki tüm ortalama maliyet, satış kârı ve nakit bakiyelerini etkiler.

## Karar

1. Tüm parasal tutar, miktar, birim fiyat, komisyon ve döviz kurları `DecimalString` olarak saklanır ve `decimal.js` (`precision: 28`, `ROUND_HALF_UP`) ile hesaplanır.
2. Türetilmiş bakiyeler ve ortalama maliyetler veritabanında kalıcı durum olarak **saklanmaz**; her zaman `Transaction` ve `CashMovement` olaylarının deterministik kronolojik sırasından (`date ASC` → `DEPOSIT/BUY/SELL/WITHDRAWAL` → `sequence` → `createdAt` → `id`) yeniden hesaplanır (`replayLedger`).

## Değerlendirilen Alternatifler

- **Tamsayı (kuruş/satoshi) saklama:** Farklı varlıkların (kripto 8 hane, hisse 4–6 hane, kur 4 hane, ortalama maliyet sınırsız ondalık) tek bir sabit ölçekle temsili zor ve hataya açıktır.
- **Önceden hesaplanmış özet tablolar (incremental balances):** Geçmiş tarihli düzenleme/silmede senkron bozulması ve tutarsızlık riski çok yüksektir.

## Sonuçlar

- **Olumlu:** Mutlak denetlenebilirlik, geçmiş işlem değişikliklerinde sıfır tutarsızlık ve hassas çoklu para birimi hesabı.
- **Ödünleşim:** Bireysel portföylerde işlem sayısı tipik olarak yüzler–binler düzeyinde olduğundan tam replay maliyeti ihmal edilebilir düzeydedir; gerekirse ileride bellek içi memoization eklenebilir.
