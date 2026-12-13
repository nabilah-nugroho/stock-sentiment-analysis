# Analisis Sentimen Twitter dan Pergerakan Saham

Proyek ini dibuat untuk mata kuliah Analisis Big Data. Kami ingin tahu: **kalau sebuah saham ramai dibicarakan di Twitter, apakah harganya cenderung naik, atau saham itu cuma lagi menarik perhatian?**

## Data yang digunakan

Kami menggunakan [dataset publik dari Kaggle](https://www.kaggle.com/datasets/equinxx/stock-tweets-for-sentiment-analysis-and-prediction) yang berisi cuitan tentang 25 saham dan data perdagangan harian dari Yahoo Finance. Periode pengamatannya 30 September 2021 sampai 29 September 2022. Setelah data dibersihkan dan cuitan dicocokkan dengan kode sahamnya, ada **56.492 cuitan** yang kami analisis.

## Apa yang kami lakukan?

Kami menghitung seberapa sering setiap saham dibicarakan, mengelompokkan nada cuitan menjadi positif, netral, atau negatif, lalu membandingkannya dengan volume perdagangan dan perubahan harga. Kami juga mencoba melihat apakah informasi dari cuitan membantu model menebak arah harga.

## Apa yang kami temukan?

Saham yang lebih ramai dibicarakan cenderung lebih aktif diperdagangkan. Namun, ramainya percakapan hampir tidak berkaitan dengan apakah harga saham naik atau turun. Jadi, **jumlah cuitan lebih berguna untuk melihat saham mana yang sedang menarik perhatian**, bukan untuk menentukan arah harganya.

## Visualisasi

![Jumlah cuitan per saham dan per bulan](outputs/figures/01_eda/01_eda_jumlah_tweet_per_saham_dan_bulan.png)

[Grafik lainnya](outputs/figures/) · [Notebook analisis](notebooks/)

<!-- Aktifkan tautan ini setelah GitHub Pages terbit:
[📊 Lihat grafik interaktif](https://nabilah-nugroho.github.io/stock-sentiment-analysis/)
-->
