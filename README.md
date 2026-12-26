# Türkiye İlçe Düzeyinde Sağlık Hizmetlerine Erişim Analizi (2SFCA)

Bu proje, Türkiye genelinde ilçe düzeyinde sağlık hizmetlerine erişim eşitsizliğini **2SFCA (Two-Step Floating Catchment Area)** yöntemi ve makine öğrenmesi modelleri (K-Means, k-NN, Decision Tree) ile analiz etmektedir.

## Kullanılan Veri Kaynakları
* **Sağlık Tesisleri:** OpenStreetMap / HDX (Sağlık tesislerinin konum ve tür bilgileri)
* **Nüfus Verisi:** WorldPop (100m çözünürlüklü raster nüfus verisi)
* **İdari Sınırlar:** Türkiye ilçe sınırları (GeoJSON)

*(Not: Ham veri setleri boyutları nedeniyle depoya eklenmemiştir.)*

## Kullanılan Yöntemler
* **2SFCA Erişim Skoru:** Nüfus ve sağlık tesisi kapasitelerini mekansal mesafeye göre ağırlıklandırarak ilçe bazlı erişim skoru hesaplandı.
* **K-Means Kümeleme:** İlçeler erişim profillerine göre gruplandırıldı.
* **Sınıflandırma (k-NN & Decision Tree):** GroupKFold doğrulama yöntemiyle erişim düzeylerinin tahmin edilmesi ve özellik önemlerinin (feature importance) incelenmesi sağlandı.

## Temel Görseller ve Çıktılar

### Sağlık Tesisi Türü Dağılımı
![Sağlık Tesisi Türü Dağılımı](fig_facility_type_distribution.png)

### K-Means Kümeleme Analizi
![Silhouette Skoru](fig_kmeans_silhouette.png)
![Küme Büyüklükleri](fig_kmeans_cluster_sizes.png)

### Model Karşılaştırma ve Karmaşıklık Matrisleri (GroupKFold)
![Model Doğruluk Karşılaştırması](fig_model_accuracy_compare.png)
![k-NN Confusion Matrix](fig_knn_confusion_matrix.png)
![Decision Tree Confusion Matrix](fig_dt_confusion_matrix.png)

### Karar Ağacı Yapısı
![Decision Tree](fig_dt_tree.png)

### Yatırım Önceliği En Yüksek 10 İlçe
![Yatırım Önceliği Top 10](fig_investment_priority_top10.png)

## Dosya Yapısı
* `district_features_with_2sfca.csv`: İlçe bazlı öznitelikler ve 2SFCA erişim skorları
* `2sfca_urban_rural_summary.csv`: Kentsel/kırsal erişim özeti
* `investment_priority_top10.csv`: Yatırım önceliği en yüksek 10 ilçe tablosu
* `districts_with_kmeans.csv`, `kmeans_cluster_profiles.csv`, `kmeans_silhouette_by_k.csv`: K-Means çıktıları
* `knn_groupkfold_results.csv`, `dt_groupkfold_results.csv`, `dt_feature_importance.csv`, `model_evaluation_summary.csv`: Model performans tabloları
* `sonuc_ozeti.md`, `model_limitations.txt`, `knn_reliability_note.txt`: Detaylı bulgu ve kısıt notları
