# K-Means ile Iris Çiçeklerini Kümeleme

Iris çiçeklerini tür bilgisini kullanmadan, yalnızca yaprak ölçülerine göre gruplayan kümeleme uygulaması.

Çalışma, Caner Erden'in *Python ile Veri Madenciliği* (Kodlab, 2021) kitabının 11. bölümündeki K-Means uygulamasına dayanır.

## Kitaba ek olarak yapılanlar

- Küme numaraları rastgele olduğu için sonucun ARI ve küme-tür eşleştirmesiyle ölçülmesi
- Dirsek yöntemi ve silhouette skoruyla küme sayısının incelenmesi
- Ölçekleme ve özellik seçiminin etkisi
- K-Means'in NumPy ile sıfırdan yazılıp scikit-learn ile karşılaştırılması

## Sonuçlar

| Kullanılan veri | Doğru eşleşen | Doğruluk | ARI |
|---|---|---|---|
| 4 özellik (kitaptaki) | 134 / 150 | 0.893 | 0.730 |
| 4 özellik, ölçekli | 125 / 150 | 0.833 | 0.620 |
| **Yalnızca petal ölçüleri** | **144 / 150** | **0.960** | **0.886** |

![Gerçek türler ve kümeler](gorseller/kumeler.png)

Setosa tamamen ayrıldı. Hatalar, ölçüleri birbirine yakın olan versicolor ve virginica arasında oldu. Bütün ölçümler zaten santimetre olduğu için ölçekleme sonucu iyileştirmedi.

Silhouette skoru en yüksek değeri k=2'de, dirsek yöntemi ise k=3 civarında verdi. Üç tür olduğu bilindiği için k=3 kullanıldı.

![Küme sayısı](gorseller/kume_sayisi.png)

## Çalıştırma

```bash
pip install -r requirements.txt
jupyter notebook iris_kumeleme.ipynb
```

Veri seti scikit-learn ile birlikte geldiği için ayrıca indirmek gerekmez.

## Dosyalar

- `iris_kumeleme.ipynb`: kod, açıklamalar ve çıktılar
- `gorseller/`: notebook'un ürettiği grafikler

## Kaynaklar

- Erden, C. (2021). *Python ile Veri Madenciliği*. Kodlab.
- Fisher, R. A. (1936). The use of multiple measurements in taxonomic problems. *Annals of Eugenics*, 7(2), 179-188.
