# Mimari Karar Kayıtları (ADR)

Bu klasör, **Kişisel Yatırım Portföy Yönetim Sistemi** için alınan önemli teknik ve finansal mimari kararları kayıt altına alır.

---

## ADR İndeksi

| ID | Başlık | Durum | Tarih |
|---|---|---|---|
| [ADR-0001](0001-katmanli-mimari-ve-domain-izolasyonu.md) | Katmanlı Mimari ve Domain İzolasyonu | Kabul Edildi | 2026-12-30 |
| [ADR-0002](0002-indexeddb-dexie-ve-repository-pattern.md) | IndexedDB, Dexie ve Repository Pattern | Kabul Edildi | 2026-12-30 |
| [ADR-0003](0003-ondalik-hassasiyet-decimal-js-ve-kronolojik-hesaplama.md) | Ondalık Hassasiyet (`decimal.js`) ve Kronolojik Yeniden Hesaplama | Kabul Edildi | 2026-12-30 |
| [ADR-0004](0004-piyasa-fiyatlari-adaptor-mimarisi-ve-vite-proxy.md) | Piyasa Fiyatları Adaptör Mimarisi ve Vite Dev Proxy | Kabul Edildi | 2026-12-30 |
| [ADR-0005](0005-nakit-kontrol-politikasi-ve-para-birimi-kapsami.md) | Nakit Kontrol Politikası ve Para Birimi Kapsamı | Kabul Edildi | 2026-12-30 |
| [ADR-0006](0006-twr-ve-gunluk-snapshot-veri-yeterliligi.md) | TWR ve Günlük Snapshot Veri Yeterliliği | Kabul Edildi | 2026-12-30 |

---

## Standart ADR Şablonu

Yeni bir mimari karar eklenirken aşağıdaki format kullanılır:

```markdown
# ADR-XXXX: Kısa Karar Başlığı

- **Durum:** Önerildi | Kabul Edildi | Yerine Başka Karar Geçti | Reddedildi
- **Tarih:** YYYY-MM-DD
- **İlgili Dokümanlar:** ...

## Bağlam
Kararı gerektiren problem veya kısıt.

## Karar
Seçilen yaklaşım ve temel ilkeler.

## Değerlendirilen Alternatifler
Diğer seçenekler ve neden seçilmedikleri.

## Sonuçlar
Olumlu etkiler, ödünleşimler (trade-off) ve risk azaltma önlemleri.
```
