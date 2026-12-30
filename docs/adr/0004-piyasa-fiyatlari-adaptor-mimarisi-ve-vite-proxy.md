# ADR-0004: Piyasa Fiyatları Adaptör Mimarisi ve Vite Dev Proxy

- **Durum:** Kabul Edildi
- **Tarih:** 2026-12-30
- **İlgili Dokümanlar:** [../02-teknik-mimari.md](../02-teknik-mimari.md), [../04-finansal-hesaplama-kurallari.md](../04-finansal-hesaplama-kurallari.md)

## Bağlam

Uygulama 6 farklı varlık kategorisini (Kripto, BIST, ABD, Altın/Gümüş, Döviz, Fon) destekler. CoinGecko ve Frankfurter doğrudan tarayıcıdan CORS desteklerken; Yahoo Finance, TEFAS ve TCMB tarayıcıdan doğrudan çağrıldığında CORS engeline takılır. Ayrıca v1 tamamen yerel çalışacak şekilde planlanmıştır.

## Karar

1. Fiyat sağlayıcıları `IMarketPriceProvider` ve `IExchangeRateProvider` arayüzleriyle soyutlanır ve `ProviderRouter` ile kategori bazında eşleştirilir.
2. Doğrudan CORS destekli kaynaklar tarayıcıdan çağrılır (`CoinGecko`, `Frankfurter`).
3. CORS korumalı kaynaklar yerel **Vite dev proxy** üzerinden yönlendirilir (`/api/yahoo`, `/api/tefas`, `/api/tcmb`).
4. Herhangi bir sağlayıcıya erişilemediğinde sistem çökmez; son kayıtlı fiyat `STALE_PRICE` uyarısıyla korunur ve `PriceOverride` (manuel fiyat) her zaman 1. önceliğe sahiptir.

## Değerlendirilen Alternatifler

- **Yalnızca doğrudan CORS API'leri + API key zorunluluğu:** BIST ve TEFAS için kullanıcıya ekstra kurulum/maliyet yükü getireceği için tercih edilmedi.
- **v1'de ayrı bir Node/Cloudflare backend proxy geliştirmek:** "Sunucu tabanlı altyapı zorunlu olmamalı" ilkesini ve MVP kapsamını genişleteceği için v2+ seçeneği olarak bırakıldı.

## Sonuçlar

- **Olumlu:** Yerel kullanımda (`npm run dev`) 6 kategorinin tamamında ek sunucu olmadan canlı fiyat alınabilir; sağlayıcı değişimi tek adaptör dosyasıyla yapılır.
- **Ödünleşim:** Statik barındırmada proxy uç noktaları çalışmaz; bu durumda manuel fiyat önceliği ve son kayıtlı fiyat fallback mekanizması devreye girer.
