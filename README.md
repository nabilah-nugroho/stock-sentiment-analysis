# Analisis Sentimen Media Sosial dan Pergerakan Harga Saham

Repositori analisis pengaruh sentimen ritel (X/Twitter) terhadap volatilitas dan return 25 saham pada Yahoo Finance.

## Alur Eksekusi (`notebooks/stock_sentiment_end_to_end.ipynb`)
1. **Data Collection & Storage** — Memuat `data/raw/stock_tweets.csv` dan `data/raw/stock_yfinance_data.csv`.
2. **Data Preprocessing** — Penyaringan *multi-ticker*, pembersihan teks, pelabelan VADER, dan penyelarasan hari bursa ke `data/processed/`.
3. **Exploratory Data Analysis (EDA)** — Statistik deskriptif, volatilitas saham, frekuensi kata, dan korelasi Spearman.
4. **Modeling & Clustering** — Pemodelan prediktif (Logistic Regression, Random Forest) dan segmentasi K-Means + PCA.
5. **Data Visualization** — Ekspor grafik resolusi tinggi ke `outputs/figures/`.
