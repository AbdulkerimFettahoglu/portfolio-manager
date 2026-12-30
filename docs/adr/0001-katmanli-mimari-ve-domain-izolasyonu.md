# ADR-0001: Katmanlı Mimari ve Domain İzolasyonu

- **Durum:** Kabul Edildi
- **Tarih:** 2026-12-30
- **İlgili Dokümanlar:** [../02-teknik-mimari.md](../02-teknik-mimari.md), [../05-kodlama-standartlari.md](../05-kodlama-standartlari.md)

## Bağlam

Finansal portföy uygulamalarında hesaplama hataları doğrudan yanlış karar ve veri kaybı riski doğurur. Hesaplama mantığı React bileşenlerine veya veritabanı sorgularına gömüldüğünde test edilebilirlik düşer, değişiklikler yan etki üretir ve v2+ bulut senkronizasyonu geçişi zorlaşır.

## Karar

Uygulama dört katmanlı modüler mimariyle yapılandırılacaktır:
- `domain` (saf TypeScript + `decimal.js`, sıfır framework/DB/ağ bağımlılığı)
- `application` (use-case orkestrasyonu, yalnızca port arayüzlerine bağımlı)
- `infrastructure` (Dexie, fiyat sağlayıcı adaptörleri, dosya I/O, saat/ID üreticileri)
- `presentation` (React UI bileşenleri, `application` hook'larını çağırır)

Katman sınırları ESLint import kısıtlarıyla otomatik olarak denetlenecektir.

## Değerlendirilen Alternatifler

- **Özellik bazlı (feature-first) ancak katmansız React yapısı:** Başlangıçta daha hızlı görünse de finansal hesaplamaların UI'a sızmasına ve bağımlılıkların karışmasına yol açacağı için reddedildi.
- **Tam CQRS / Event Sourcing altyapısı:** Yerel MVP için gereksiz karmaşıklık ve bakım yükü getireceği için reddedildi.

## Sonuçlar

- **Olumlu:** `src/domain/` testleri tarayıcı ve DB olmadan milisaniyeler içinde koşar; UI veya depolama katmanı değişse bile finansal kurallar etkilenmez.
- **Ödünleşim:** Port arayüzleri ve composition root (`container.ts`) nedeniyle az miktarda başlangıç boilerplate kodu yazılır.
