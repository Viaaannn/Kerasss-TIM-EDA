# Pola Harga Laptop dan Spesifikasinya

**Tim Kerasss** · Proyek Kelompok Exploratory Data Analysis (KMTI21133)
Program Studi Teknik Informatika, STT Terpadu Nurul Fikri · Semester Ganjil 2026/2027

| Nama | NIM |
|------|-----|
| Eka Nurviantoro | 0110225028 |
| Muhamad Rafly Zidan | 0110225096 |
| Muhamad Yusuf Fathurrohman | 0110225153 |
| Mulki Fahrudien | 0110225084 |

Status: **M2 — Data Quality Report** (tag `m2`). M1 — Proposal dan akuisisi data selesai (tag `m1`).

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
| Kamus data | [`data_dictionary.md`](data_dictionary.md) |
| Catatan pembersihan | [`cleaning_log.md`](cleaning_log.md) |

Berkas asli dari Kaggle berukuran 823 baris × 19 kolom; 823 baris itu sudah diverifikasi identik sel per sel dengan baris `is_synthetic = 0` pada berkas proyek. Karena syarat ukuran minimal sekitar 1.000 baris, tim menambahkan 277 baris baru di bagian akhir berkas dan menandainya dengan kolom `is_synthetic = 1`; 823 baris pertama tidak diubah sama sekali. Baris buatan memakai nilai kategori yang ada pada data asli, tetapi bukan hasil pengamatan lapangan, sehingga temuan tidak boleh digeneralisasi ke populasi laptop umum. Perbandingan profil baris asli dan buatan ada di `notebooks/01_quality.ipynb` dan laporan M2.

### Ringkasan hasil M2

- **Diagnosis lima dimensi** (`notebooks/01_quality.ipynb`, 40 sel): kelengkapan, keunikan, konsistensi, validitas, akurasi, ditambah pemeriksaan pola data pribadi.
- **Pembersihan** (`notebooks/02_cleaning.ipynb`, 35 sel): 8 langkah berurutan, masing-masing dengan *apa*, *mengapa*, *alternatif*, dan bukti dampak sebelum–sesudah. Seluruh pipeline dibungkus fungsi `bersihkan(df_raw)` dan divalidasi dengan `assert`.
- **Temuan kunci:** 315 placeholder `processor_gnrtn = "Not Available"` dan 330 placeholder `rating = "3 stars"` saat `Number of Ratings = 0` dijadikan `NaN` (tanpa imputasi, tanpa membuang baris); 21 duplikat penuh dihapus (1.100 → 1.079); 265 sel `brand` diseragamkan kapitalisasinya; 31 label generasi non-Core dikosongkan; 60 nilai `Price` ekstrem dipertahankan; dua kolom turunan ditambahkan (`processor_gen_num`, `storage_total_gb`).
- **Hasil akhir:** 1.079 baris × 22 kolom; `NaN` pada `processor_gnrtn` 345 (32,0%), `rating` 317 (29,4%), `processor_gen_num` 345 → total 1.007 sel; rata-rata rating valid 3,814; `Price` 16.990–441.990 (median 63.990).
- **Gambar laporan (grayscale/hitam-putih):** `reports/figures/m2_pola_generasi_hilang.png`, `m2_pola_rating_harga.png`, `m2_profil_asli_vs_sintetis.png`, `m2_rating_sebelum_sesudah.png`, `m2_harga_sebelum_sesudah.png`, `m2_harga_asli_vs_sintetis.png`.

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
│   ├── 03_univariate.ipynb   M3 — analisis univariat
│   ├── 04_multivariate.ipynb M3 — analisis bivariat dan multivariat
│   └── 05_advanced.ipynb     M5 — regresi, clustering, PCA
├── knime/                    workflow .knwf (M4)
├── reports/
│   ├── Proposal_M1.pdf
│   ├── Bukti_Sumber_Lisensi_Data.pdf
│   ├── Data_Quality_Report_M2.pdf
│   └── figures/              gambar grayscale untuk notebook M2 dan laporan M2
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
- Semua path di notebook relatif terhadap folder `notebooks/` (`..`), sehingga dapat dijalankan dari clone baru tanpa penyesuaian. Versi pustaka dikunci di `requirements.txt` (pandas 2.2.3, numpy 2.1.3, matplotlib 3.9.2, seaborn 0.13.2, scipy 1.14.1, scikit-learn 1.5.2, jupyterlab 4.3.0).
- Workflow KNIME (`knime/`) dijalankan setelah `02_cleaning`, karena memakai berkas di `data/processed/`.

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

## Status milestone

| Milestone | Tag Git | Status |
|-----------|---------|--------|
| M1 | `m1` | Selesai — proposal, kamus data, dataset awal, bukti sumber dan lisensi |
| M2 | `m2` | Selesai — Data Quality Report, notebook diagnosis & cleaning, cleaning log, data bersih 1.079 × 22 |
| M3 | `m3` | Belum dikerjakan |
| M4 | `m4` | Belum dikerjakan |
| M5 | `m5` | Belum dikerjakan |

## Catatan

- Satuan harga belum dipastikan (kemungkinan rupee India). Lihat `data_dictionary.md`.
- 277 dari 1.079 baris bersih (25,7%) adalah baris buatan bertanda `is_synthetic = 1`; rincian prosedur pembuatannya belum terdokumentasi. Semua analisis M3 wajib melaporkan hasil dengan dan tanpa baris sintetis sebagai pemeriksaan kepekaan.
- Nilai kosong di data bersih (`processor_gnrtn` 345, `rating` 317, `processor_gen_num` 345) **tidak diimputasi** dan barisnya tidak dibuang. Analisis memakai complete-case per pertanyaan dan melaporkan n.
- Anomali yang dipertahankan dan dilaporkan sebagai keterbatasan: 60 nilai `Price` ekstrem (dipertahankan), 50 baris generasi ke-11 ber-`os_bit` 32-bit, 2 Core i9 32-bit, 1 baris generasi ke-8 ber-DDR5, serta 16 baris kelebihan spesifikasi+harga dengan rating berbeda di luar 21 duplikat penuh.
- Template resmi `TEMPLATE_Data_Quality_Report.docx` dan `cek_m2.py` tidak tersedia di folder proyek/FileFilenua saat pengerjaan; struktur laporan disusun mengikuti PANDUAN M2 dan validasi dilakukan dengan `assert` di `02_cleaning.ipynb`.
- Penggunaan AI generatif dicatat di [`AI_usage_log.md`](AI_usage_log.md).
- Riwayat keputusan pembersihan selengkapnya ada di [`cleaning_log.md`](cleaning_log.md).
