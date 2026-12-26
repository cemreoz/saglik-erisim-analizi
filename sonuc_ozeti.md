# Türkiye İlçe Düzeyi Sağlık Hizmetlerine Mekânsal Erişim Analizi — Sonuç Özeti

## 1. Genel Bulgular
* **Analiz Kapsamı:** Toplam **973** ilçe ve yaklaşık **86,354,046** nüfus analiz edilmiştir.
* **Kentsel / Kırsal Dağılım (150 kişi/km² eşiği):**
  * **Kentsel ilçeler:** 221 ilçe (nüfus ağırlıklı ort. 2SFCA erişim skoru: `0.00003`)
  * **Kırsal ilçeler:** 752 ilçe (nüfus ağırlıklı ort. 2SFCA erişim skoru: `0.00003`)

## 2. Yatırım Önceliği En Yüksek İlk 10 İlçe
Bölüm 16'da hesaplanan ağırlıklı sıralama (düşük erişim %35, yüksek nüfus %25, düşük tesis yoğunluğu %25, az hastane %15) sonucunda yatırım önceliği en yüksek ilk 5 ilçe **Can (Canakkale), Arsuz (Hatay), Uludere (Sirnak), Yahyali (Kayseri), Gurpinar (Van)** olarak belirlenmiştir.

| adm2_name   | adm1_name   |   pop_analytic |   access_2sfca_20 |   n_hospital |   facilities_primary_per_10k |   investment_priority |
|:------------|:------------|---------------:|------------------:|-------------:|-----------------------------:|----------------------:|
| Can         | Canakkale   |        48331   |                 0 |            0 |                            0 |                0.9024 |
| Arsuz       | Hatay       |        87666   |                 0 |            0 |                            0 |                0.8931 |
| Uludere     | Sirnak      |        46279.6 |                 0 |            0 |                            0 |                0.8931 |
| Yahyali     | Kayseri     |        35711.3 |                 0 |            0 |                            0 |                0.8852 |
| Gurpinar    | Van         |        32433.9 |                 0 |            0 |                            0 |                0.8682 |
| Sarigol     | Manisa      |        35593.7 |                 0 |            0 |                            0 |                0.8632 |
| Kula        | Manisa      |        43566.3 |                 0 |            0 |                            0 |                0.8627 |
| Yayladagi   | Hatay       |        36473.7 |                 0 |            0 |                            0 |                0.8606 |
| Tuzluca     | Igdir       |        23211.7 |                 0 |            0 |                            0 |                0.8563 |
| Yenice      | Canakkale   |        30523.4 |                 0 |            0 |                            0 |                0.852  |

## 3. Sınırlılıklar
* **Veri Kaynağı:** Sağlık tesisleri verisi açık kaynaklı (OSM vb.) olduğundan kırsal bölgelerdeki bazı küçük sağlık evleri veya yeni açılan tesisler eksik kalmış olabilir.
* **Mesafe Ölçümü:** 2SFCA (20 km) modeli kuş uçuşu mesafe üzerinden hesaplanmıştır; gerçek kara yolu ulaşım süreleri, engebeli arazi ve trafik koşulları erişimi daha da zorlaştırabilir.
* **Tesis Kapasitesi:** Tüm hastane ve klinikler eşit arz ağırlığıyla değerlendirilmiştir; yatak sayısı veya uzman doktor sayısı verisi dahil edilmemiştir.
