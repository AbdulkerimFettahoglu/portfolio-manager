# ADR-0006: TWR ve Günlük Snapshot Veri Yeterliliği

- **Durum:** Kabul Edildi
- **Tarih:** 2026-12-30
- **İlgili Dokümanlar:** [../03-veri-modeli.md](../03-veri-modeli.md), [../04-finansal-hesaplama-kurallari.md](../04-finansal-hesaplama-kurallari.md)

## Bağlam

Para giriş ve çıkışlarının yatırım kazancı gibi görünmesini önlemek için Time-Weighted Return (TWR) yöntemi kullanılacaktır. Ancak ilk sürümde geçmiş piyasa fiyatları otomatik indirilmeyecektir; bu nedenle yalnızca uygulamanın açık olduğu günlerde `PortfolioSnapshot` kaydedilebilir.

## Karar

1. TWR hesabı, gün sonu nakit akışı konvansiyonuyla $r_t = \frac{V_t - CF_t}{V_{t-1}} - 1$ ve kümülatif $\text{TWR} = \prod (1 + r_t) - 1$ formülüyle yapılır.
2. Seçilen dönemde en az 2 geçerli ve eksiksiz (`isComplete = true`) snapshot yoksa veya arada eksik gün/eksik fiyat varsa **tahmini performans üretilmez**; `INSUFFICIENT_SNAPSHOT_DATA` durumu ve eksik tarih listesi döndürülür.
3. Genel Bakış (`ALL`) TWR'si yalnızca aktif kişilerin günlük birleşik portföy değerleri ($V_{t,\text{ALL}}$) ve birleşik dış nakit akışları ($CF_{t,\text{ALL}}$) üzerinden hesaplanır; kişilerin getiri yüzdelerinin aritmetik ortalaması **kesinlikle kullanılmaz**.

## Değerlendirilen Alternatifler

- **Eksik günleri doğrusal interpolasyonla doldurmak:** Gerçek piyasa dalgalanmasını gizleyip yanıltıcı getiri üreteceği için `README.md` kurallarına aykırı bulunarak reddedildi.
- **TWR yerine yalnızca basit K/Z ÷ Net Sermaye göstermek:** Dış para giriş/çıkışlarını performanstan ayrıştıramadığı için reddedildi.

## Sonuçlar

- **Olumlu:** Gösterilen her TWR yüzdesi denetlenebilir gerçek günlük snapshot verisine dayanır; sahte doğruluk hissi verilmez.
- **Ödünleşim:** Uygulama ilk kurulduğunda veya birkaç gün kapalı kaldığında ilgili dönemlerde grafikte veri yetersizliği mesajı görünür. v2+ geçmiş fiyat entegrasyonu geldiğinde aynı snapshot yapısını doldurarak TWR kapsamını geriye dönük genişletecektir.
