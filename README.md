# Segmentasi Produk Reksa Dana Indonesia dengan K-Means Clustering

## Gambaran proyek

Repositori ini berisi notebook Jupyter untuk menganalisis dan mengelompokkan produk reksa dana Indonesia berdasarkan pola return pada empat horizon waktu. Algoritma utama yang digunakan adalah K-Means, dengan evaluasi jumlah cluster menggunakan _Inertia_ (Elbow Method), Silhouette Score, dan Davies-Bouldin Index. Hubungan antarhorizon return dianalisis menggunakan korelasi peringkat Spearman dan koreksi Holm.

**Judul penelitian:** Segmentasi Produk Reksa Dana Indonesia Berdasarkan Pola Pertumbuhan Return Menggunakan K-Means Clustering

**Snapshot dataset:** 27 November 2026, reksadana-id-2026-11-27.csv

## Fitur analisis

- Prapemrosesan data, pemfilteran mata uang IDR, _Complete Case Analysis_, dan deteksi pencilan IQR.
- Exploratory Data Analysis (EDA) untuk ringkasan statistik, distribusi, komposisi jenis reksa dana, dan korelasi awal.
- Segmentasi K-Means menggunakan empat variabel return yang telah distandardisasi.
- Pengujian korelasi Spearman untuk enam pasangan variabel dan koreksi Holm.
- Analisis sensitivitas dengan membandingkan skenario data sebelum dan sesudah penghapusan pencilan.

## Struktur repositori

```text
.
├── README.md
├── requirements.txt
├── .gitignore
└── notebooks/
    ├── 00_pemeriksaan_lingkungan.ipynb
    ├── 01_preprocessing.ipynb
    ├── 02_EDA_reksadana.ipynb
    ├── 03_KMeans_clustering.ipynb
    ├── 04_Korelasi_Spearman.ipynb
    ├── 05_Analisis_Sensitivitas.ipynb
    ├── dataset/
    └── output/
        ├──gambar
        └──tabel

```

## Persiapan lingkungan

Disarankan menggunakan Python 3.10 atau lebih baru dan lingkungan virtual.

```bash
python -m venv .venv
```

Aktifkan lingkungan virtual, lalu instal dependensi:

```bash
# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

## Urutan menjalankan notebook

**Penting:** notebook menggunakan `Path.cwd()` untuk menentukan lokasi `dataset/` dan `output/`. Karena itu, jalankan Jupyter dengan direktori kerja `notebooks/`.

```bash
cd notebooks
jupyter notebook
```

Jalankan notebook sesuai urutan berikut:

| Urutan       | Notebook                          | Kegunaan                                                               |
| ------------ | --------------------------------- | ---------------------------------------------------------------------- |
| 0 (opsional) | `00_pemeriksaan_lingkungan.ipynb` | Memeriksa interpreter dan dependensi.                                  |
| 1            | `01_preprocessing.ipynb`          | Menghasilkan dataset IDR, complete case, data bersih, dan laporan IQR. |
| 2            | `02_EDA_reksadana.ipynb`          | Analisis eksploratif dataset bersih.                                   |
| 3            | `03_KMeans_clustering.ipynb`      | Evaluasi K-Means, pemodelan utama, profil cluster, dan ekspor label.   |
| 4            | `04_Korelasi_Spearman.ipynb`      | Korelasi Spearman dan koreksi Holm pada data bersih.                   |
| 5            | `05_Analisis_Sensitivitas.ipynb`  | Perbandingan skenario IQR dan tanpa IQR.                               |

Notebook 2–5 menggunakan file yang dihasilkan notebook sebelumnya. Untuk mereproduksi seluruh alur dari data sumber, mulai dari Notebook 1.

## Variabel clustering

Model utama menggunakan empat kolom return berikut:

- `1 bln (%)`
- `1 th (%)`
- `3 th/th (%)`
- `5 th/th (%)`

Kolom identitas produk tidak digunakan sebagai fitur clustering. Data distandardisasi menggunakan `StandardScaler` sebelum pemodelan K-Means.

## Parameter model utama

- Rentang kandidat jumlah cluster: K = 2–10.
- `random_state = 42`.
- `n_init = 20`.
- `max_iter = 300`.
- Jumlah cluster model utama pada dataset setelah IQR: K = 2.

Dalam analisis sensitivitas, evaluasi metrik pada dataset tanpa IQR menunjukkan K = 3 sebagai kandidat terbaik. K = 2 tetap dibentuk pada kedua skenario untuk menghitung ARI pada produk yang sama; kedua penggunaan K tersebut memiliki tujuan yang berbeda.

## Lokasi data dan hasil

- Data sumber dan dataset turunan: `notebooks/dataset/`.
- Tabel ringkasan dan evaluasi: `notebooks/output/tabel/`.
- Grafik pada notebook ditampilkan saat cell dijalankan. Untuk menyiapkan visual tertentu sebagai berkas, simpan secara eksplisit dari cell terkait.

## Reproduksibilitas dan catatan sebelum publikasi

- Jalankan notebook secara berurutan dari atas ke bawah setelah memilih kernel Python yang memiliki dependensi dalam `requirements.txt`.
- Output yang tersimpan dalam notebook merupakan hasil eksekusi terdahulu; jalankan ulang notebook untuk mereproduksi hasil berdasarkan file dataset yang disertakan.
- Sebelum repositori dipublikasikan secara terbuka, lengkapi informasi sumber, URL, lisensi, dan ketentuan penggunaan dataset pada bagian ini. Pastikan juga metadata sumber data dapat dicantumkan dengan benar dalam artikel ilmiah.
