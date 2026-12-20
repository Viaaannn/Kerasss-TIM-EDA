# Pola Harga Laptop dan Spesifikasinya

**Tim Kerasss** · Proyek Kelompok Exploratory Data Analysis (KMTI21133)
Program Studi Teknik Informatika, STT Terpadu Nurul Fikri · Semester Ganjil 2026/2027

| Nama | NIM |
|------|-----|
| Eka Nurviantoro | 0110225028 |
| Muhamad Rafly Zidan | 0110225096 |
| Muhamad Yusuf Fathurrohman | 0110225153 |
| Mulki Fahrudien | 0110225084 |

Status: **M5 - Produk Akhir** (tag `m5`). M1-M4 selesai (tag `m1`-`m4`).

## Tujuan

Menggambarkan pola harga laptop pada 1.100 listing dan melihat hubungan harga dengan spesifikasi, merek, tambahan paket, serta rating. Ini analisis eksploratif, bukan model prediksi harga. Temuan hanya berlaku untuk isi dataset ini, karena 277 barisnya buatan (`is_synthetic = 1`).

## Pertanyaan analisis

1. Bagaimana pola sebaran harga pada 1.100 listing laptop dalam dataset ini, dan kombinasi spesifikasi (RAM, SSD, jenis prosesor, kartu grafis) apa yang paling sering muncul di kelompok harga teratas, dibandingkan kelompok harga bawah?
2. Bagaimana perbedaan harga antarmerek dan antarsegmen (Casual, ThinNlight, Gaming), dan apakah perbedaan itu masih terlihat ketika laptop dengan RAM dan jenis prosesor yang setara dibandingkan?
3. Bagaimana pola rating, jumlah rating, dan jumlah review pada berbagai rentang harga dan merek, dan seberapa banyak listing yang sama sekali belum punya penilaian pembeli?
4. Apakah laptop dengan tambahan seperti garansi, Microsoft Office terpasang, dan layar sentuh cenderung berada di rentang harga yang berbeda, dan apakah pola itu berubah antarmerek?

Dataset tidak punya kolom tanggal, jadi "periode" berarti satu waktu pengambilan data yang tidak tercatat.

## Data

| Butir | Isi |
|-------|-----|
| Berkas mentah | `data/raw/laptopPrice_1100.csv` — 1.100 baris × 20 kolom, tanpa sel kosong literal; tidak pernah diubah |
| SHA-256 mentah | `5408f5ff616797a25269a83e469779b27efd3e9253d77645bd6510b9f2f1d028` |
| Berkas bersih | `data/processed/laptopPrice_1100_bersih.csv` — 1.079 baris × 22 kolom, 1.007 sel `NaN` |
| SHA-256 bersih | `ee8a7cf540371b68168b076a3d4a6beff1755385d943282319c38563e0170320` (109.355 byte; LF) |
| Sumber | Kaggle — *Laptop Prices Dataset* oleh Anubhav Goyal (`anubhavgoyal10`), <https://www.kaggle.com/datasets/anubhavgoyal10/laptop-prices-dataset> |
| Lisensi | CC0: Public Domain (CC0 1.0 Universal) |
| Komposisi mentah | 823 baris asli dari Kaggle (`is_synthetic = 0`) + 277 baris buatan tim (`is_synthetic = 1`, 25,2%) |
| Komposisi bersih | 802 baris asli + 277 baris sintetis (21 duplikat penuh dihapus; semuanya baris asli) |
| Tanggal verifikasi | 20 Desember 2026 |
| Bukti M1 | [`reports/Proposal_M1.pdf`](reports/Proposal_M1.pdf) · [`reports/Bukti_Sumber_Lisensi_Data.pdf`](reports/Bukti_Sumber_Lisensi_Data.pdf) |
| Laporan M2 | [`reports/Data_Quality_Report_M2.pdf`](reports/Data_Quality_Report_M2.pdf) |
| Slide progres M3 | [`reports/Slide_Progres_M3.pdf`](reports/Slide_Progres_M3.pdf) |
| Workflow KNIME M4 | [`knime/Kerasss_EDA_M4.knwf`](knime/Kerasss_EDA_M4.knwf) |
| Catatan perbandingan M4 | [`reports/Catatan_Perbandingan_Python_vs_KNIME_M4.pdf`](reports/Catatan_Perbandingan_Python_vs_KNIME_M4.pdf) |
| Laporan EDA M5 | [`reports/Laporan_EDA_M5.pdf`](reports/Laporan_EDA_M5.pdf) |
| Slide presentasi akhir M5 | [`reports/Slide_Presentasi_Akhir_M5.pdf`](reports/Slide_Presentasi_Akhir_M5.pdf) |
| Pembagian slide & catatan pembicara M5 | [`reports/Catatan_Pembicara_M5.pdf`](reports/Catatan_Pembicara_M5.pdf) |
| Kamus data | [`data_dictionary.md`](data_dictionary.md) |
| Catatan pembersihan | [`cleaning_log.md`](cleaning_log.md) |

Berkas asli dari Kaggle berukuran 823 baris × 19 kolom; 823 baris itu sudah diverifikasi identik sel per sel dengan baris `is_synthetic = 0` pada berkas proyek. Karena syarat ukuran minimal sekitar 1.000 baris, tim menambahkan 277 baris baru di bagian akhir berkas dan menandainya dengan kolom `is_synthetic = 1`; 823 baris pertama tidak diubah sama sekali. Baris buatan memakai nilai kategori yang ada pada data asli, tetapi bukan hasil pengamatan lapangan, sehingga temuan tidak boleh digeneralisasi ke populasi laptop umum. Perbandingan profil baris asli dan buatan ada di `notebooks/01_quality.ipynb` dan laporan M2.

### Ringkasan hasil M2

- **Diagnosis lima dimensi** (`notebooks/01_quality.ipynb`, 40 sel): kelengkapan, keunikan, konsistensi, validitas, akurasi, ditambah pemeriksaan pola data pribadi.
- **Pembersihan** (`notebooks/02_cleaning.ipynb`, 35 sel): 8 langkah berurutan, masing-masing dengan *apa*, *mengapa*, *alternatif*, dan bukti dampak sebelum–sesudah. Seluruh pipeline dibungkus fungsi `bersihkan(df_raw)` dan divalidasi dengan `assert`.
- **Temuan kunci:** 315 placeholder `processor_gnrtn = "Not Available"` dan 330 placeholder `rating = "3 stars"` saat `Number of Ratings = 0` dijadikan `NaN` (tanpa imputasi, tanpa membuang baris); 21 duplikat penuh dihapus (1.100 → 1.079); 265 sel `brand` diseragamkan kapitalisasinya; 31 label generasi non-Core dikosongkan; 60 nilai `Price` ekstrem dipertahankan; dua kolom turunan ditambahkan (`processor_gen_num`, `storage_total_gb`).
- **Hasil akhir:** 1.079 baris × 22 kolom; `NaN` pada `processor_gnrtn` 345 (32,0%), `rating` 317 (29,4%), `processor_gen_num` 345 → total 1.007 sel; rata-rata rating valid 3,814; `Price` 16.990–441.990 (median 63.990).
- **Gambar laporan (grayscale/hitam-putih):** `reports/figures/m2_pola_generasi_hilang.png`, `m2_pola_rating_harga.png`, `m2_profil_asli_vs_sintetis.png`, `m2_rating_sebelum_sesudah.png`, `m2_harga_sebelum_sesudah.png`, `m2_harga_asli_vs_sintetis.png`.

### Ringkasan hasil M3

- **Notebook univariat** (`notebooks/03_univariate.ipynb`, 29 sel: 13 kode, 16 markdown): memilih variabel berdasarkan P1–P4, menafsirkan distribusi 10 variabel numerik/ordinal dan 12 variabel kategorikal, menguji transformasi `log10(Price)`, serta memutuskan penanganan outlier (ditandai, tidak dihapus: 60 outlier IQR dan 25 nilai |z| > 3 pada `Price`). Menghasilkan 12 gambar `m3_univ_*.png`.
- **Notebook bivariat & multivariat** (`notebooks/04_multivariate.ipynb`, 55 sel: 27 kode, 28 markdown): memuat kelima butir wajib panduan — (1) heatmap korelasi Pearson dan Spearman berdampingan dengan skala sama (`vmin=-1, vmax=1, center=0`); (2) dua scatter plot utama (`Price–SSD`, `Price–Number of Ratings`) dengan paragraf tafsiran, ditambah grid scatter untuk semua pasangan lain yang angkanya dikutip; (3) crosstab dinormalkan per baris + Cramér's V (`warranty × msoffice`, V = 0,510; pembanding `brand × msoffice`, V = 0,413); (4) faceting scatter dengan `sharex=True, sharey=True` (`Price` vs `ssd` menurut `weight`, plus dua facet perancu); (5) paragraf kandidat variabel perancu (`processor_brand` untuk RAM–Price; `brand`/`warranty`; `weight`/`ram_type`). Setiap pertanyaan P1–P4 dijawab dengan **Temuan / Bukti / Keterbatasan**. Menghasilkan 14 gambar `m3_*.png`.
- **Temuan kunci:** `Price` menjulur kanan (median 63.990; mean 75.930; skew +2,37; log10 menurunkan skew ke +0,43). Hubungan terkuat dengan harga: `SSD` (r = 0,630; ρ = 0,640), `RAM` (0,505; 0,479), `GPU` (0,481; 0,486); `HDD` negatif (−0,253; −0,322); `processor_gen_num` praktis nol (0,009; 0,036; n = 734). `Price–Number of Ratings` punya selisih r–ρ terbesar (r = −0,147; ρ = −0,350; n = 1.079). Kelompok harga atas (Q4) vs bawah (Q1): RAM ≥ 16 GB 55,2% vs 0%; SSD ≥ 1.024 GB 49,3% vs 0%; GPU ≥ 4 GB 47,4% vs 0%; Touchscreen 22,2% vs 0%; HDD > 0 justru 10,0% vs 43,0%. Setelah disetarakan RAM 8 GB & Core i5, perbedaan merek menyusut (H = 19,70 → 13,37 tanpa APPLE/AVITA; baris asli p = 0,132); segmen ThinNlight konsisten paling murah. Sebanyak 317 listing (29,4%) belum punya rating dan porsinya naik dari 16,7% di Q1 menjadi 50,0% di Q4. Layar sentuh berkaitan dengan harga lebih tinggi (median 86.494,5 vs 59.990; rb +0,491; p < 0,001), Microsoft Office tidak (p = 0,329), garansi kecil (+0,113).
- **Kepekaan terhadap baris sintetis:** seluruh analisis dilaporkan dengan 1.079 baris dan tanpa baris sintetis (`is_synthetic = 0`, n = 802), plus baris sintetis saja (n = 277). Selisih korelasi semua vs asli maksimum 0,041 poin (pada `Price–Generasi` yang dekat nol), ≤ 0,021 untuk pasangan utama; Cramér's V bergeser ≤ 0,017; uji kelompok searah. Klaim "merek masih berbeda setelah spesifikasi setara" dilemahkan menjadi hati-hati karena pada baris asli tanpa APPLE/AVITA hasilnya tidak nyata (p = 0,132).
- **Slide progres** (`reports/Slide_Progres_M3.pdf`): 18 slide 16:9 grayscale murni untuk presentasi Pertemuan 8 (UTS), memuat posisi M3, data & pertanyaan, univariat, heatmap, dua scatter utama, grid scatter, crosstab + V, faceting, perancu, jawaban P1–P4, kepekaan, batas tafsiran, checklist, dan langkah berikutnya.
- **Gambar (grayscale murni, 26 PNG di `reports/figures/`):** univariat `m3_univ_price.png`, `m3_univ_log_harga.png`, `m3_univ_ram.png`, `m3_univ_ssd.png`, `m3_univ_hdd.png`, `m3_univ_storage.png`, `m3_univ_gpu.png`, `m3_univ_gen.png`, `m3_univ_rating.png`, `m3_univ_nor.png`, `m3_univ_norev.png`, `m3_univ_kategorikal.png`; multivariat `m3_korelasi_heatmap.png`, `m3_scatter_price_ssd.png`, `m3_scatter_price_nor.png`, `m3_scatter_price_grid.png`, `m3_scatter_nonprice_grid.png`, `m3_crosstab_msoffice.png`, `m3_facet_price_ssd_weight.png`, `m3_facet_price_ram_proc.png`, `m3_facet_price_ssd_ram.png`, `m3_p1_profil_harga.png`, `m3_p2_harga_merek_segmen.png`, `m3_p3_rating_kelompok_harga.png`, `m3_p4_tambahan_harga.png`, `m3_p4_touchscreen_merek.png`.

### Ringkasan hasil M4

- **Workflow KNIME** ([`knime/Kerasss_EDA_M4.knwf`](knime/Kerasss_EDA_M4.knwf), dibuat dan dijalankan di KNIME Analytics Platform 5.12.1): 46 node dalam empat metanode beranotasi — Persiapan Data (3), Statistik Deskriptif (10), Korelasi (25), Visualisasi (8). Data masukan adalah salinan byte-identik `data/processed/laptopPrice_1100_bersih.csv` di folder data workflow (SHA-256 sama), semua path relatif (`knime.workflow.data`), dan *Execute All* selesai sekitar 6 detik tanpa galat.
- **Keluaran 11 tabel CSV** (`data/hasil_knime/` di dalam workflow): `01_statistik_deskriptif` (12 kolom numerik), `02`–`05_harga_per_{merek,segmen,processor_brand,kelompok_harga}`, `06`–`07_korelasi_pearson_{pasangan,matriks}`, `08`–`09_korelasi_spearman_{pasangan,matriks}`, `10`–`11_korelasi_kategorikal_{pasangan,matriks}`.
- **Konsistensi dengan Python (diverifikasi dengan pandas/scipy):** Pearson 45 pasangan r selisih maks 5,4e-15 (p 2,5e-13), matriks 10×10 7,8e-15; Spearman 45 pasangan ρ 2,8e-15 (p 2,6e-14), matriks 2,8e-15; Cramér's V 45 pasangan 1,1e-16 (p 9,4e-16); Statistics 12 kolom selisih maks 2,4e-7 (relatif 3e-15); GroupBy mean 8,7e-11, median dan count identik; kelompok harga 270/539/270.
- **Perbedaan yang ditemukan dan dijelaskan di catatan perbandingan:** KNIME memakai skewness/kurtosis sampel (pandas) sedangkan scipy bawaan populasi (Price 2,372896 vs 2,369596; kurtosis 8,954036 vs 8,907042); `cramers_v` notebook memakai koreksi Yates untuk 2×2 sedangkan KNIME tidak (3 pasangan, V ≤ 0,0033); Rank Correlation KNIME membuang missing listwise sedangkan pandas/scipy pairwise (diselesaikan dengan empat cabang Rank Correlation + filter + Concatenate); ambang kuartil di-hardcode di Rule Engine; p yang sangat kecil ditulis 0 oleh KNIME.
- **Dokumen:** [`reports/Catatan_Perbandingan_Python_vs_KNIME_M4.pdf`](reports/Catatan_Perbandingan_Python_vs_KNIME_M4.pdf) (3 halaman, grayscale murni) dan tangkapan layar workflow [`reports/figures/m4_workflow_knime.png`](reports/figures/m4_workflow_knime.png) (grayscale murni).

### Ringkasan hasil M5

- **Notebook analisis lanjut** (`notebooks/05_advanced.ipynb`, 35 sel: 18 kode, 17 markdown): regresi eksploratif (`Price ~ ssd`: R² = 0,397; `log10(Price) ~ RAM + SSD + HDD + GPU`: R² = 0,587, adjusted 0,586), KMeans pada empat fitur spesifikasi yang diskalakan (k = 3; silhouette 0,478; tiga cluster: HDD ekonomis 254, SSD menengah 605, SSD atas 220; χ² terhadap kelompok harga = 292,72; p = 4,0e-62), dan PCA (2 komponen = 74,4% ragam; PC1 "kapasitas modern" ρ = 0,714 dengan harga vs PC2 0,192). Bagian deret waktu dihapus karena dataset tidak punya kolom waktu. Semua teknik diulang tanpa baris sintetis, dan bagian 6 menghasilkan kelima gambar laporan M5.
- **Gambar M5 (10 PNG berwarna):** analisis `m5_regresi_ssd_residual.png`, `m5_regresi_multivariat.png`, `m5_cluster_pilih_k.png`, `m5_cluster_profil.png`, `m5_cluster_vs_harga.png`, `m5_pca_scree.png`, `m5_pca_loading.png`; gambar laporan `m5_warna_p1_profil.png`, `m5_warna_p3_rating.png`, `m5_warna_p4_tambahan.png`. Teks dan tabel dokumen tetap hitam-putih; hanya gambar M5 yang berwarna (M1-M4 tetap sepenuhnya hitam-putih).
- **Laporan EDA akhir** ([`reports/Laporan_EDA_M5.pdf`](reports/Laporan_EDA_M5.pdf)): 9 halaman (8 halaman badan + 1 lampiran) mengikuti delapan bagian `PANDUAN_Struktur_Laporan_EDA.docx` - ringkasan, latar dan pertanyaan, data dan penyiapan, metode, tiga temuan (masing-masing satu grafik eksplanatori, satu paragraf, dan satu kalimat cara pemeriksaan), keterbatasan tiga jenis (cakupan, data, kesimpulan), rekomendasi dengan ukuran keberhasilan, dan lampiran. Memuat 5 grafik berwarna di badan dan 12 tabel.
- **Slide presentasi akhir** ([`reports/Slide_Presentasi_Akhir_M5.pdf`](reports/Slide_Presentasi_Akhir_M5.pdf)): 15 slide 16:9 berwarna (posisi M5, pertanyaan, data, metode, tiga temuan, analisis lanjut, verifikasi KNIME, kepekaan, keterbatasan, rekomendasi, reproduktibilitas, penutup).
- **Pembagian slide & catatan pembicara** ([`reports/Catatan_Pembicara_M5.pdf`](reports/Catatan_Pembicara_M5.pdf)): pembagian 15 slide untuk empat pembicara, catatan per slide, pembagian demo notebook, dan siapa menjawab apa saat tanya jawab.

**`data/raw/` tidak boleh diubah.** Berkas `laptopPrice_1100.csv` tidak boleh diedit, ditimpa, dirapikan, atau diganti namanya. Semua perubahan ditulis sebagai kode di notebook dan hasilnya disimpan ke `data/processed/`. Siapa pun bisa memeriksa bahwa berkas masih asli dengan mencocokkan checksum:

```bash
sha256sum data/raw/laptopPrice_1100.csv
```

Di Windows (PowerShell):

```powershell
Get-FileHash data/raw/laptopPrice_1100.csv -Algorithm SHA256
```

Berkas CSV dikecualikan dari konversi akhir baris di `.gitattributes` (`*.csv -text`), jadi hasil clone di Windows maupun Linux memiliki byte yang sama dengan checksum di atas. Berkas bersih di `data/processed/` juga ditulis dengan akhir baris LF.

### Penanganan data pribadi

Tidak ada data pribadi pada ke-20 kolom mentah maupun 22 kolom bersih. Setiap baris adalah satu listing laptop berisi atribut produk dan angka agregat per listing; tidak ada nama, email, nomor telepon, maupun pengenal orang. Kolom `rating`, `Number of Ratings`, dan `Number of Reviews` hanya berupa angka agregat tanpa identitas pemberi ulasan. Pemindaian regex email, nomor telepon, dan URL di `notebooks/01_quality.ipynb` dan `notebooks/02_cleaning.ipynb` menemukan 0 sel cocok, sehingga tidak ada kolom yang perlu dihapus, di-hash, atau digeneralisasi. Rincian penandaan per kolom ada di [`data_dictionary.md`](data_dictionary.md). Repositori bersifat publik.

## Struktur repositori

```
├── README.md
├── requirements.txt
├── .gitattributes            akhir baris CSV dipertahankan agar checksum konsisten
├── data_dictionary.md
├── AI_usage_log.md
├── cleaning_log.md           catatan keputusan pembersihan (terisi, M2)
├── data/
│   ├── raw/                  data asli, tidak pernah diubah (laptopPrice_1100.csv)
│   └── processed/            hasil pembersihan M2 (laptopPrice_1100_bersih.csv)
├── notebooks/
│   ├── 01_quality.ipynb      M2 — diagnosis kualitas data (selesai)
│   ├── 02_cleaning.ipynb     M2 — pembersihan dan validasi (selesai)
│   ├── 03_univariate.ipynb   M3 — analisis univariat (selesai)
│   ├── 04_multivariate.ipynb M3 — analisis bivariat dan multivariat (selesai)
│   └── 05_advanced.ipynb     M5 — regresi eksploratif, clustering, PCA (selesai)
├── knime/                    workflow KNIME M4 (Kerasss_EDA_M4.knwf + folder workflow siap eksekusi)
├── reports/
│   ├── Proposal_M1.pdf
│   ├── Bukti_Sumber_Lisensi_Data.pdf
│   ├── Data_Quality_Report_M2.pdf
│   ├── Slide_Progres_M3.pdf  slide presentasi progres M3 (18 slide, 16:9, grayscale)
│   ├── Catatan_Perbandingan_Python_vs_KNIME_M4.pdf  catatan perbandingan M4 (3 halaman, grayscale)
│   ├── Laporan_EDA_M5.pdf   laporan EDA akhir M5 (8 halaman + lampiran, grayscale)
│   ├── Slide_Presentasi_Akhir_M5.pdf  slide presentasi akhir M5 (15 slide, 16:9, berwarna)
│   ├── Catatan_Pembicara_M5.pdf  pembagian slide untuk 4 pembicara + catatan per slide
│   └── figures/              gambar grayscale untuk notebook/laporan M2 (m2_*.png), M3 (m3_*.png), M4 (m4_*.png) dan M5 (m5_*.png)
└── latihan_individu/         arsip praktikum P02–P05 tiap anggota (bukan data proyek)
```

## Cara menjalankan

```bash
git clone https://github.com/Viaaannn/Kerasss-TIM-EDA.git
cd Kerasss-TIM-EDA
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

Jalankan notebook berurutan dengan **Restart & Run All**: `01_quality`, `02_cleaning`, `03_univariate`, `04_multivariate`, `05_advanced`.
- `01_quality.ipynb` hanya membaca `data/raw/laptopPrice_1100.csv`, memverifikasi SHA-256, dan menulis gambar ke `reports/figures/`. Tidak mengubah data apa pun.
- `02_cleaning.ipynb` membaca `data/raw/`, menjalankan 8 langkah pembersihan, memvalidasi hasil dengan `assert`, menyimpan `data/processed/laptopPrice_1100_bersih.csv`, dan menulis gambar ke `reports/figures/`. Notebook ini juga memverifikasi ulang bahwa `data/raw/` tidak berubah.
- `03_univariate.ipynb` dan `04_multivariate.ipynb` hanya membaca `data/processed/laptopPrice_1100_bersih.csv` (checksum diverifikasi di awal), menulis 26 gambar `m3_*.png` ke `reports/figures/`, dan tidak mengubah data apa pun. Keduanya dijalankan setelah `02_cleaning.ipynb` dan dapat dijalankan ulang dari awal tanpa galat (Restart & Run All).
- `05_advanced.ipynb` membaca data bersih yang sama, menulis 7 gambar `m5_*.png`, dan memakai scikit-learn (KMeans, PCA, StandardScaler, LinearRegression) serta scipy. Tidak ada data yang diubah.
- Semua path di notebook relatif terhadap folder `notebooks/` (`..`), sehingga dapat dijalankan dari clone baru tanpa penyesuaian. Versi pustaka dikunci di `requirements.txt` (pandas 2.2.3, numpy 2.1.3, matplotlib 3.9.2, seaborn 0.13.2, scipy 1.14.1, scikit-learn 1.5.2, jupyterlab 4.3.0).
- Workflow KNIME (`knime/`) dijalankan setelah `02_cleaning`, karena memakai berkas di `data/processed/`. Cara menjalankan: buka `knime/Kerasss_EDA_M4.knwf` di KNIME Analytics Platform 5.12.1 (File → Import KNIME Workflow), lalu *Execute All*. Data masukan sudah disalin ke folder data workflow (byte identik dengan `data/processed/`), dan hasilnya ditulis ke `data/hasil_knime/` (11 CSV). Workflow menyimpan hasil eksekusi terakhir; untuk menguji dari nol gunakan *Reset All* lalu *Execute All*.

## Pembagian peran

Peran bergilir tiap milestone.

| Milestone | Koordinator | Data engineer | Analis | Penulis / visual designer |
|-----------|-------------|---------------|--------|---------------------------|
| M1 | Eka Nurviantoro | Muhamad Rafly Zidan | Muhamad Yusuf Fathurrohman | Mulki Fahrudien |
| M2 | Muhamad Rafly Zidan | Muhamad Yusuf Fathurrohman | Mulki Fahrudien | Eka Nurviantoro |
| M3 | Muhamad Yusuf Fathurrohman | Mulki Fahrudien | Eka Nurviantoro | Muhamad Rafly Zidan |
| M4 | Mulki Fahrudien | Eka Nurviantoro | Muhamad Rafly Zidan | Muhamad Yusuf Fathurrohman |
| M5 | Eka Nurviantoro | Muhamad Rafly Zidan | Muhamad Yusuf Fathurrohman | Mulki Fahrudien |

Tugas M1: Koordinator membuat repositori dan mengunggah ke LMS; Data engineer menaruh data mentah dan mencatat checksum; Analis menyusun pertanyaan dan mengisi kamus data; Penulis merapikan proposal dan lampiran.

Tugas M2: Koordinator memimpin penyusunan Data Quality Report dan memastikan tag `m2` serta unggahan LMS; Data engineer menulis pipeline pembersihan di `02_cleaning.ipynb`; Analis mendiagnosis kelima dimensi kualitas di `01_quality.ipynb`; Penulis menyusun laporan PDF hitam-putih dan merapikan dokumen pendukung. Setiap anggota wajib memiliki commit bermakna pada milestone ini.

Tugas M3: Koordinator memimpin penyusunan notebook EDA tahap 1, presentasi progres, dan memastikan tag `m3` serta unggahan LMS; Data engineer menyiapkan data bersih yang dipakai notebook 03–04 dan memeriksa konsistensi angka dengan M2; Analis menyusun analisis univariat, bivariat–multivariat, pemeriksaan kepekaan, dan jawaban P1–P4; Penulis / visual designer merapikan seluruh gambar grayscale dan slide presentasi progres. Setiap anggota wajib memiliki commit bermakna pada milestone ini.

## Status milestone

| Milestone | Tag Git | Status |
|-----------|---------|--------|
| M1 | `m1` | Selesai — proposal, kamus data, dataset awal, bukti sumber dan lisensi |
| M2 | `m2` | Selesai — Data Quality Report, notebook diagnosis & cleaning, cleaning log, data bersih 1.079 × 22 |
| M3 | `m3` | Selesai — notebook 03 (29 sel) & 04 (55 sel), 26 gambar grayscale, slide progres 18 halaman |
| M4 | `m4` | Selesai — workflow KNIME 46 node (4 metanode), 11 keluaran CSV diverifikasi terhadap Python, catatan perbandingan 3 halaman, tangkapan layar workflow |
| M5 | `m5` | Selesai — notebook 05 (regresi, clustering, PCA), laporan EDA akhir (8 halaman + lampiran), slide presentasi akhir 15 halaman |

## Catatan

- Satuan harga belum dipastikan (kemungkinan rupee India). Lihat `data_dictionary.md`.
- 277 dari 1.079 baris bersih (25,7%) adalah baris buatan bertanda `is_synthetic = 1`; rincian prosedur pembuatannya belum terdokumentasi. Semua analisis M3 wajib melaporkan hasil dengan dan tanpa baris sintetis sebagai pemeriksaan kepekaan.
- Nilai kosong di data bersih (`processor_gnrtn` 345, `rating` 317, `processor_gen_num` 345) **tidak diimputasi** dan barisnya tidak dibuang. Analisis memakai complete-case per pertanyaan dan melaporkan n.
- Anomali yang dipertahankan dan dilaporkan sebagai keterbatasan: 60 nilai `Price` ekstrem (dipertahankan), 50 baris generasi ke-11 ber-`os_bit` 32-bit, 2 Core i9 32-bit, 1 baris generasi ke-8 ber-DDR5, serta 16 baris kelebihan spesifikasi+harga dengan rating berbeda di luar 21 duplikat penuh.
- Template resmi `TEMPLATE_Data_Quality_Report.docx` dan `cek_m2.py` tidak tersedia di folder proyek/FileFilenua saat pengerjaan; struktur laporan disusun mengikuti PANDUAN M2 dan validasi dilakukan dengan `assert` di `02_cleaning.ipynb`.
- Seluruh gambar M3 dan slide `reports/Slide_Progres_M3.pdf` (PDF 16:9, 18 halaman) memakai palet grayscale murni (R = G = B) agar konsisten dengan dokumen M2.
- Workflow KNIME M4 memakai path relatif (`knime.workflow.data`) sehingga dapat dipindahkan ke komputer lain; data masukan berada di dalam folder workflow dan berkas `data/raw/` tetap tidak tersentuh. Tangkapan layar workflow dan catatan perbandingan M4 juga grayscale murni.
- Laporan dan slide M5 memakai **gambar berwarna**, sedangkan teks dan tabelnya tetap hitam-putih; dokumen M1-M4 tidak diubah dan tetap sepenuhnya hitam-putih.
- Penggunaan AI generatif dicatat di [`AI_usage_log.md`](AI_usage_log.md).
- Riwayat keputusan pembersihan selengkapnya ada di [`cleaning_log.md`](cleaning_log.md).
