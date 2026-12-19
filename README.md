# TA-09: Segmentasi Listing Airbnb New York dengan K-Means Clustering

**Judul:** Segmentasi Listing Airbnb di New York Berdasarkan Harga, Aktivitas Ulasan, dan Ketersediaan untuk Strategi Optimasi Platform Menggunakan K-Means Clustering

Dataset: [New York City Airbnb Open Data (Kaggle)](https://www.kaggle.com/datasets/dgomonov/new-york-city-airbnb-open-data), file `AB_NYC_2019.csv` (48.895 listing, 16 kolom).

## Struktur proyek

```
.
├── TA09_KMeans_Airbnb.ipynb     # notebook lengkap (sudah berisi output dan analisis)
├── requirements.txt
├── data/                        # letakkan AB_NYC_2019.csv di sini
├── figures/                     # gambar untuk laporan (elbow, PCA, heatmap, snake plot, dll.)
├── profil_segmen_mean.csv       # tabel profil segmen (rata-rata)
├── profil_segmen_median.csv     # tabel profil segmen (median)
└── rekomendasi_strategi.csv     # rekomendasi tindakan per segmen
```

## Cara menjalankan

1. Unduh `AB_NYC_2019.csv` dari halaman Kaggle di atas, simpan ke folder `data/`.
2. Install library dan buka notebook:
   ```
   pip install -r requirements.txt
   jupyter notebook TA09_KMeans_Airbnb.ipynb
   ```
3. Jalankan semua sel dari atas ke bawah (**Kernel → Restart & Run All**). Prosesnya sekitar 1-2 menit.

Di Google Colab: upload notebook dan file CSV, lalu **Runtime → Run all**.

## Ringkasan hasil (k = 4, random_state = 42)

| Segmen | Jumlah | % | Ciri utama (median) |
|---|---|---|---|
| Favorit Tamu | 15.601 | 31,9 | 42 ulasan, 2,43 ulasan/bulan, harga 99 USD |
| Terbuka tapi Sepi | 12.157 | 24,9 | 2 ulasan, ketersediaan 177 hari, harga 125 USD |
| Dormant (Kalender Tertutup) | 18.337 | 37,5 | ketersediaan 0 hari, 2 ulasan |
| Operator Profesional | 2.789 | 5,7 | 49 listing/host, minimum 30 malam, 319 hari tersedia |

Stabilitas hasil: rata-rata Adjusted Rand Index 0,995 pada 5 seed berbeda.
# kmeans
# kmeans
# kmeans
# kmeans
