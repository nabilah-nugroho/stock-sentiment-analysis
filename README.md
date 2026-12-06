# Analisis Sentimen Media Sosial dan Pergerakan Harga Saham

Proyek ini menggabungkan tweet terkait saham dari X (Twitter) dengan data harga dan volume perdagangan harian dari Yahoo Finance. Analisis mencakup data yang tersedia dari 30 September 2021 hingga 29 September 2022 dan menguji apakah fitur sentimen membantu klasifikasi arah pergerakan harga harian.

## Struktur proyek

| Lokasi | Isi |
| --- | --- |
| [`data/raw/`](data/raw/) | `stock_tweets.csv` berisi teks tweet, waktu, dan ticker. `stock_yfinance_data.csv` berisi harga dan volume perdagangan harian. |
| [`data/processed/`](data/processed/) | `cleaned_tweets.csv` berisi teks yang sudah dibersihkan dan ditokenisasi. `cleaned_stock_data.csv` mencakup imbal hasil dan perubahan harga harian. |
| [`notebooks/`](notebooks/) | Dua notebook untuk prapemrosesan, eksplorasi, pemodelan, dan visualisasi. |
| [`outputs/figures/`](outputs/figures/) | Grafik EDA dan hasil analisis yang sudah disimpan. |
| [`paper/`](paper/) | Folder untuk naskah laporan. |

## Menjalankan analisis dengan data yang tersedia

Jalankan perintah berikut dari direktori utama proyek dengan Python 3. Sebaiknya gunakan lingkungan virtual.

```bash
python -m pip install -r requirements.txt
python -m pip install wordcloud
python -m jupyter notebook
```

1. Buka [`02_eda_data_analytics_visualization.ipynb`](notebooks/02_eda_data_analytics_visualization.ipynb).
2. Pada sel yang membaca CSV, ubah nama file menjadi `../data/processed/cleaned_tweets.csv` dan `../data/processed/cleaned_stock_data.csv`. Notebook membaca kedua CSV dari direktori kerja kernel, dan jalur relatif ini berlaku saat kernel berjalan dari folder `notebooks/`.
3. Jalankan semua sel secara berurutan. Grafik ditampilkan di notebook. Sel yang memanggil `savefig` juga menyimpan PNG ke direktori kerja kernel.

Untuk menjalankan notebook kedua di Google Colab, unggah kedua CSV dari `data/processed/` ke direktori kerja sesi, pertahankan nama file bawaan, dan pasang dependensi tambahan dengan `%pip install vaderSentiment wordcloud` sebelum menjalankan analisis.

## Mengulang prapemrosesan dari data mentah

1. Buat arsip ZIP dengan `stock_tweets.csv` dan `stock_yfinance_data.csv` dari `data/raw/` di tingkat teratas arsip.
2. Buka [`01_data_storage_and_preprocessing.ipynb`](notebooks/01_data_storage_and_preprocessing.ipynb) di Google Colab. Jalankan sel secara berurutan dan unggah ZIP ketika diminta.
3. Notebook menyaring periode pengamatan, menangani data kosong dan duplikat, membersihkan teks, melakukan lemmatisasi dengan model spaCy `en_core_web_sm`, dan menghitung imbal hasil harian.
4. Unduh `hasil_preprocessing.zip` dari sel terakhir. Gunakan `cleaned_tweets.csv` dan `cleaned_stock_data.csv` dari arsip sebagai masukan notebook kedua.

## Metode dan keluaran

- **Eksplorasi data** mencakup volume tweet, kata dan pasangan kata yang sering muncul, perubahan harga, volatilitas, serta korelasi Spearman.
- **Analisis sentimen** menggunakan VADER untuk memberi skor dan label sentimen pada tweet yang menyebut ticker terkait. Notebook juga menampilkan sentimen mingguan bersama harga penutupan untuk TSLA.
- **Klasifikasi arah harga** membandingkan Logistic Regression dan Random Forest, dengan dan tanpa fitur sentimen dan jumlah tweet dari hari perdagangan sebelumnya. Evaluasi dilaporkan dengan akurasi, skor F1, dan matriks konfusi.
- **Pengelompokan saham** menggunakan K-Means, skor siluet untuk mengevaluasi jumlah klaster, dan PCA untuk menampilkan klaster dalam dua dimensi.

Grafik yang sudah tersedia dapat dibuka di [hasil EDA](outputs/figures/01_eda/) dan [hasil analisis data](outputs/figures/02_analisis_data/).
