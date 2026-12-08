# DM2026-Kelompok01-KMeansClusteringReksaDana

## Segmentasi Produk Reksa Dana Indonesia Berdasarkan Pola Pertumbuhan Return Menggunakan K-Means Clustering

### Identitas Kelompok

| Peran     | Nama       | NIM        |
| --------- | ---------- | ---------- |
| Anggota 1 | Nicky Chen | 202413004  |
| Anggota 2 | Elvan Li   | 2024133003 |

**Mata kuliah:** Data Mining 2026  
**Kelompok:** 01  
**Jurnal tujuan:** JoDENS (_Journal of Digital Ecosystem for Natural Sustainability_), Universitas Universal.

---

## 1. Deskripsi Proyek

Proyek ini menganalisis dan melakukan segmentasi produk reksa dana Indonesia berdasarkan pola return pada beberapa horizon waktu menggunakan algoritma K-Means Clustering. Analisis dilengkapi dengan _Exploratory Data Analysis_ (EDA), korelasi Spearman, serta analisis sensitivitas untuk membandingkan hasil pada dataset sebelum dan sesudah penanganan outlier.

Repositori ini memuat notebook Jupyter, dataset mentah dan hasil preprocessing, tabel hasil analisis, serta visualisasi yang dihasilkan selama penelitian.

## 2. Abstrak

Penelitian ini bertujuan mengidentifikasi segmentasi produk reksa dana Indonesia berdasarkan pola pertumbuhan return menggunakan algoritma K-Means Clustering. Dataset bersumber dari Reksadana ID dengan tanggal snapshot 27 November 2026. Dari 1.612 produk pada dataset awal, sebanyak 1.456 produk bermata uang rupiah dipilih, kemudian dilakukan _Complete Case Analysis_ sehingga diperoleh 753 produk dengan data lengkap pada empat variabel return. Penanganan outlier dilakukan menggunakan metode _Interquartile Range_ (IQR) dengan multiplier 1,5 dan menghasilkan 565 produk setelah 188 produk outlier unik dikeluarkan. Empat variabel return yang digunakan adalah return 1 bulan, 1 tahun, 3 tahun per tahun, dan 5 tahun per tahun. Data distandardisasi menggunakan `StandardScaler`, kemudian K-Means dievaluasi pada kandidat jumlah cluster K=2 sampai K=10. Pada dataset setelah penanganan IQR, model utama menggunakan K=2 dengan Silhouette Score 0,5272 dan Davies-Bouldin Index 0,8386, serta membentuk dua cluster beranggotakan 457 dan 108 produk. Analisis sensitivitas pada dataset tanpa penghapusan outlier menunjukkan K=3 sebagai kandidat terbaik berdasarkan evaluasi metrik. Perbandingan label pada K=2 untuk produk yang sama menghasilkan Adjusted Rand Index (ARI) sebesar 0,942. Selain itu, hubungan antarvariabel return dianalisis menggunakan korelasi Spearman dengan koreksi Holm terhadap enam pasangan variabel. Hasil analisis menunjukkan hubungan positif antarhorizon return, dengan hubungan yang relatif lebih kuat pada horizon menengah dan panjang dibandingkan horizon 1 bulan. Penelitian ini diharapkan memberikan gambaran segmentasi berdasarkan pola historis return, bukan rekomendasi investasi.

## 3. Sumber dan Lisensi Dataset

**Sumber dataset:** [Reksadana ID – Every Indonesian mutual fund, in one table](https://reksadana.risanb.com/en/)  
**Tanggal snapshot yang digunakan:** 27 November 2026  
**Nama file mentah:** `reksadana-id-2026-11-27.csv`

Reksadana ID menyediakan data untuk diunduh dalam format CSV dan JSON. Dokumentasi sumber menjelaskan bahwa data dikumpulkan dari beberapa penyedia, termasuk Bibit, Bareksa, Kontan, Makmur, dan OJK. Lihat [halaman Download](https://reksadana.risanb.com/en/download/), [dokumentasi API](https://reksadana.risanb.com/en/api/), dan [repositori sumber Reksadana ID](https://github.com/risan/reksadana-id).

**Catatan lisensi:** Ketersediaan unduhan gratis tidak dengan sendirinya berarti seluruh data memiliki lisensi terbuka yang sama. Dokumentasi proyek sumber menyatakan bahwa masing-masing penyedia tetap memiliki hak atas datanya. Karena itu, repositori ini tidak menyatakan dataset sebagai CC0, CC BY, MIT, atau lisensi terbuka lain tanpa dasar. Penggunaan ulang dan redistribusi data harus memperhatikan ketentuan penyedia data serta sumber asalnya. Atribusi kepada Reksadana ID dan sumber data terkait perlu dipertahankan.

## 4. Metode Penelitian

Tahapan analisis yang diterapkan adalah sebagai berikut:

1. **Pemeriksaan data:** memeriksa struktur, tipe data, kelengkapan, dan karakteristik awal dataset.
2. **Preprocessing:** memfilter produk bermata uang IDR, memilih baris dengan data lengkap (_Complete Case Analysis_), dan menyiapkan empat variabel return.
3. **Penanganan outlier:** mendeteksi outlier menggunakan IQR dengan multiplier 1,5. Produk yang teridentifikasi sebagai outlier dikeluarkan dari dataset utama.
4. **EDA:** menganalisis statistik deskriptif, distribusi return, komposisi jenis reksa dana, dan korelasi awal.
5. **Standardisasi:** mentransformasikan empat variabel return menggunakan `StandardScaler` sebelum clustering.
6. **K-Means Clustering:** mengevaluasi kandidat K=2 sampai K=10 menggunakan Inertia/Elbow Method, Silhouette Score, dan Davies-Bouldin Index.
7. **Korelasi Spearman:** menguji hubungan enam pasangan variabel return dan menerapkan koreksi Holm dengan taraf signifikansi 0,05.
8. **Analisis sensitivitas:** membandingkan hasil pada data setelah penanganan IQR dan data tanpa penghapusan outlier. ARI dihitung pada produk yang sama untuk membandingkan konsistensi label pada jumlah cluster yang setara.

### Variabel Clustering

Empat variabel return yang digunakan sebagai fitur clustering adalah:

- Return 1 bulan (`1 bulan (%)`)
- Return 1 tahun (`1 tahun (%)`)
- Return 3 tahun per tahun (`3 tahun per tahun (%)`)
- Return 5 tahun per tahun (`5 tahun per tahun (%)`)

Kolom identitas produk tidak digunakan sebagai fitur clustering.

### Parameter K-Means

| Parameter               | Nilai |
| ----------------------- | ----: |
| Rentang kandidat K      |  2–10 |
| `random_state`          |    42 |
| `n_init`                |    20 |
| `max_iter`              |   300 |
| Model utama setelah IQR |   K=2 |

## 5. Ringkasan Hasil

| Tahapan                       | Jumlah produk |
| ----------------------------- | ------------: |
| Dataset awal                  |         1.612 |
| Produk bermata uang IDR       |         1.456 |
| Complete Case                 |           753 |
| Outlier unik yang dikeluarkan |           188 |
| Dataset akhir setelah IQR     |           565 |

Hasil model utama pada dataset setelah penanganan IQR:

| Indikator            |              Hasil |
| -------------------- | -----------------: |
| Jumlah cluster       |                  2 |
| Silhouette Score     |             0,5272 |
| Davies-Bouldin Index |             0,8386 |
| Ukuran cluster       | 457 dan 108 produk |

Pada skenario tanpa penghapusan outlier, K=3 menjadi kandidat terbaik berdasarkan evaluasi metrik. Untuk membandingkan label pada jumlah cluster yang sama dan produk yang beririsan, model K=2 dibandingkan pada kedua skenario dan menghasilkan ARI sebesar 0,942. Nilai K=3 pada skenario tanpa IQR dan ARI K=2 memiliki tujuan evaluasi yang berbeda.

Analisis Spearman pada dataset setelah IQR menunjukkan korelasi positif antarvariabel return. Hubungan antara horizon menengah dan panjang relatif lebih kuat, sedangkan return 1 bulan memiliki hubungan yang lebih lemah dengan horizon lainnya. Pengujian enam pasangan variabel menggunakan koreksi Holm pada alpha 0,05.

## 6. Struktur Repositori

```text
DM2026-Kelompok01-KMeansClusteringReksaDana/
│
├── README.md
├── Manuscript/
│   ├── naskah_jurnal_final.docx       # ditambahkan setelah revisi final
│   └── naskah_jurnal_final.pdf        # ditambahkan setelah revisi final
│
├── code/
│   ├── 00_Pemeriksaan.ipynb
│   ├── 01_preprocessing.ipynb
│   ├── 02_EDA_reksadana.ipynb
│   ├── 03_KMeans_clustering.ipynb
│   ├── 04_Korelasi_Spearman.ipynb
│   ├── 05_Analisis_Sensitivitas.ipynb
│   └── requirements.txt
│
├── dataset/
│   ├── raw/
│   │   └── reksadana-id-2026-11-27.csv
│   └── processed/
│       ├── reksadana_idr.csv
│       ├── reksadana_complete_case.csv
│       ├── reksadana_outliers.csv
│       ├── reksadana_clean.csv
│       ├── reksadana_hasil_clustering.csv
│       └── reksadana_hasil_clustering_tanpa_iqr.csv
│
├── figures/
├── results/
│   └── tables/
└── submission/
    └── screenshot_bukti_submit_jurnal.png  # ditambahkan setelah submit
```

Nama file dapat sedikit berbeda sesuai nama aktual di repositori. Folder `Manuscript/` digunakan untuk menyimpan naskah yang sudah direvisi dan disetujui kelompok. Folder `submission/` digunakan untuk bukti pengiriman jurnal setelah proses submit benar-benar dilakukan.

## 7. Persiapan Lingkungan dan Cara Menjalankan

Disarankan menggunakan Python 3.10 atau lebih baru. Jalankan perintah berikut dari direktori utama repositori.

### Membuat virtual environment

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

### Menginstal dependensi

```powershell
python -m pip install --upgrade pip
pip install -r code/requirements.txt
```

### Membuka Jupyter

```powershell
jupyter notebook code/
```

Jalankan notebook sesuai urutan berikut agar file hasil dari tahapan sebelumnya tersedia:

| Urutan | Notebook                         | Fungsi                                                           |
| -----: | -------------------------------- | ---------------------------------------------------------------- |
|      0 | `00_Pemeriksaan.ipynb`           | Pemeriksaan lingkungan dan dependensi (opsional).                |
|      1 | `01_preprocessing.ipynb`         | Memuat data mentah dan menghasilkan dataset hasil preprocessing. |
|      2 | `02_EDA_reksadana.ipynb`         | Analisis eksploratif dan statistik deskriptif.                   |
|      3 | `03_KMeans_clustering.ipynb`     | Evaluasi dan pemodelan K-Means serta profil cluster.             |
|      4 | `04_Korelasi_Spearman.ipynb`     | Pengujian korelasi Spearman dan koreksi Holm.                    |
|      5 | `05_Analisis_Sensitivitas.ipynb` | Perbandingan skenario dengan dan tanpa penghapusan outlier.      |

Notebook menggunakan konfigurasi direktori berbasis `pathlib` dan relative project path. Jalankan Jupyter dari direktori utama repositori atau dari folder `code/` agar deteksi direktori proyek berjalan sesuai konfigurasi notebook. Gunakan **Run All** dari atas ke bawah pada setiap notebook untuk mereproduksi hasil.

## 8. Jurnal Tujuan

Naskah penelitian ditujukan ke **JoDENS – Journal of Digital Ecosystem for Natural Sustainability**, diterbitkan oleh Universitas Universal (E-ISSN 2798-6179). File naskah final DOCX/PDF akan ditempatkan pada folder `Manuscript/` setelah revisi dan pemeriksaan akhir kelompok selesai.

## 9. Catatan Reproduksibilitas

- Dataset yang digunakan adalah snapshot bertanggal 27 November 2026. Hasil dapat berbeda apabila menggunakan snapshot data lain.
- Jalankan notebook secara berurutan dari Notebook 01 sampai Notebook 05.
- Notebook harus dijalankan dengan output tersimpan agar alur analisis dan hasil dapat diperiksa.
- Seluruh path input dan output menggunakan struktur direktori proyek, bukan alamat absolut komputer anggota kelompok.
- Angka ringkasan pada README ini merujuk pada hasil analisis proyek yang telah dijalankan. Apabila notebook berubah dan menghasilkan angka baru, perbarui README agar konsisten dengan hasil terbaru.

---

https://github.com/NickyChen-Student/DataMining_Nicky_Elvan/tree/main
**Repositori proyek Data Mining 2026 – Kelompok 01**  
Nicky Chen (202413004) · Elvan Li (2024133003)
