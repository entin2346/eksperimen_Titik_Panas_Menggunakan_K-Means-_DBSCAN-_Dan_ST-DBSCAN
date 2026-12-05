Analisis Pola Karhutla Berdasarkan Titik Panas

Deskripsi
Repositori ini berisi kode eksperimen untuk artikel "Analisis Pola Karhutla
Berdasarkan Titik Panas Menggunakan K-Means, DBSCAN, dan ST-DBSCAN".

Kami membandingkan tiga metode clustering pada titik panas VIIRS di Indonesia
tahun 2022 dan 2023, yaitu K-Means, DBSCAN (jarak Haversine), dan ST-DBSCAN
(ruang dan waktu). Hasilnya dievaluasi dengan Silhouette Score,
Davies-Bouldin Index, jumlah kluster, dan proporsi noise.

Sumber Dataset
Data diambil dari NASA FIRMS, produk VIIRS S-NPP 375 m (SV-C2) untuk wilayah
Indonesia, periode Januari-Desember 2022 dan 2023.

- fire_archive_SV-C2_835450.csv : data 2022
- fire_archive_SV-C2_835452.csv : data 2023

Total ada 310.608 baris. Setelah disaring (type = 0, vegetasi), tersisa
283.456 titik.

Cara Menjalankan
1. Clone repositori ini.
2. Install dependensi:

   pip install -r requirements.txt
   
3. Letakkan kedua file CSV satu folder dengan notebook. Kalau lokasinya
   berbeda, ubah DATA_DIR di sel pertama notebook.
4. Buka eksperimen_karhutla1.ipynb dengan Jupyter lalu jalankan semua sel
   (Run All). Hasil gambar dan tabel akan tersimpan di folder hasil/.

Dependensi
- Python 3.11.8
- numpy 2.4.6
- pandas 3.0.5
- scikit-learn 1.9.0
- scipy 1.17.1
- matplotlib
- notebook

Anggota Kelompok 2
Muja Adila Setiawan, Fitri Afrianti, Yasrin
