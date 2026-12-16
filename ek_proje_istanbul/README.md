# Ek proje · İstanbul'da kirlilik epizodu önceden tespit edilebilir mi?

**BIL545 Veri Madenciliğinde İleri Konular · Grup 03** · Süleyman Balsak · Seda Erten · İlkin Urcan · Aslıhan Semiz Varlı

> Bu klasör **zorunlu değildir** ve Proje 2 tesliminin parçası değildir. Proje 2'nin teslim defteri: [`proje2/BIL545_Proje2_Beijing_PM25.ipynb`](../proje2/BIL545_Proje2_Beijing_PM25.ipynb).

Proje 2'deki tez öncülü İstanbul gibi yerel bir şehrin açık hava kalitesi verisiyle kirlilik epizotlarını erken tespit etmekti. Bu ek proje o soruyu küçük ölçekte sınıyor: **yalnızca şu an bilinenlerle 1, 6 ve 24 saat sonraki epizot ne kadar tespit edilebilir?**

## Veri
- **Hava kalitesi:** Çevre, Şehircilik ve İklim Değişikliği Bakanlığı, Ulusal Hava Kalitesi İzleme Ağı, İstanbul – Üsküdar-MTHM istasyonu, saatlik PM10, 1 Ocak 2024 – 1 Aralık 2026 (sim.csb.gov.tr → Veri Bankası → Hava Kalitesi – İstasyon Veri İndirme). İstasyonda PM2.5 ölçülmüyor.
- **Veri depoda tutulmuyor.** Defter dosyayı grubun herkese açık [Drive klasöründen](https://drive.google.com/drive/folders/1lq4Qwz9TKsAwrk2U-3qGr7r4ycTQj0jQ) kendisi indiriyor.
- **Meteoroloji:** Open-Meteo geçmiş hava servisi (ERA5 yeniden analizi), anahtar gerektirmez.
- **Epizot:** PM10 > 50 µg/m³ (Türk mevzuatındaki günlük sınır değer; saatlik değere uygulanıyor).

## Çalıştırma
`BIL545_Ek_Proje_Istanbul_Erken_Tespit.ipynb` dosyasını Colab'da açın (Dosya → Not defteri aç → GitHub) ve **Çalışma zamanı → Tümünü çalıştır**. Yaklaşık 1 dakika sürer.

## Yöntem
Üç yöntem: **kalıcılık** ("h saat sonra da şimdiki durum sürer"), **rastgele orman · yalnız hava**, **rastgele orman · hava + PM10 geçmişi**. Son %20 dokunulmayan test (25 Mart – 1 Aralık 2026); geliştirmede `TimeSeriesSplit(5, gap = 24 + h)`.

## Sonuçlar (F1, epizot)

| Ufuk | Kalıcılık · CV / test | RF hava + PM10 geçmişi · CV / test | RF yalnız hava · CV |
|---|---|---|---|
| 1 saat | 0,754 / 0,684 | 0,749 / 0,690 | 0,358 |
| 6 saat | 0,448 / 0,370 | **0,484 / 0,474** | 0,292 |
| 24 saat | 0,342 / 0,262 | 0,305 / 0,289 | 0,194 |

- 1 saatte model kalıcılıktan ayırt edilemiyor; 6 saatte kalıcılığı geçiyor (CV farkı std içinde, sınanmadı); 24 saatte ikisi de zayıf.
- Şimdiki hava tek başına zayıf bir sinyal (F1 0,19–0,36); Pekin'de aynı saatin havasıyla 0,73.
- Sınırlılıklar: tek istasyon, tek test dönemi, büyük std, meteoroloji yeniden analiz.

## Sunum
[`BIL545_Ek_Proje_Istanbul_Sunum.pdf`](BIL545_Ek_Proje_Istanbul_Sunum.pdf) · 5 slayt.

## Yapay zekâ beyanı
Bu ek projede Claude (Anthropic), grubun yönlendirmesiyle kodlama ve yazım asistanı olarak kullanılmıştır; veri grup tarafından indirildi, defter grup tarafından çalıştırıldı ve kontrol edildi.
