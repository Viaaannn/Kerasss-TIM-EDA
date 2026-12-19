# Pola Harga Laptop dan Spesifikasinya

**Tim Kerasss** · Proyek Kelompok Exploratory Data Analysis (KMTI21133)
Program Studi Teknik Informatika, STT Terpadu Nurul Fikri · Semester Ganjil 2026/2027

| Nama | NIM |
|------|-----|
| Eka Nurviantoro | 0110225028 |
| Muhamad Rafly Zidan | 0110225096 |
| Muhamad Yusuf Fathurrohman | 0110225153 |
| Mulki Fahrudien | 0110225084 |

Status: **M1 — Proposal dan akuisisi data** (tag `m1`). Notebook analisis diisi mulai M2.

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
| Berkas | `data/raw/laptopPrice_1100.csv` |
| Ukuran | 1.100 baris, 20 kolom, tanpa sel kosong |
| SHA-256 | `5408f5ff616797a25269a83e469779b27efd3e9253d77645bd6510b9f2f1d028` |
| Sumber | Kaggle — *Laptop Prices Dataset* oleh Anubhav Goyal (`anubhavgoyal10`), <https://www.kaggle.com/datasets/anubhavgoyal10/laptop-prices-dataset> |
| Lisensi | CC0: Public Domain (CC0 1.0 Universal) |
| Komposisi | 823 baris asli dari Kaggle (`is_synthetic = 0`) + 277 baris buatan tim (`is_synthetic = 1`, 25,2%) |
| Tanggal verifikasi | 20 Desember 2026 |
| Bukti | [`reports/Proposal_M1.pdf`](reports/Proposal_M1.pdf) · [`reports/Bukti_Sumber_Lisensi_Data.pdf`](reports/Bukti_Sumber_Lisensi_Data.pdf) |
| Kamus data | [`data_dictionary.md`](data_dictionary.md) |

Berkas asli dari Kaggle berukuran 823 baris × 19 kolom; 823 baris itu sudah diverifikasi identik sel per sel dengan baris `is_synthetic = 0` pada berkas proyek. Karena syarat ukuran minimal sekitar 1.000 baris, tim menambahkan 277 baris baru di bagian akhir berkas dan menandainya dengan kolom `is_synthetic = 1`; 823 baris pertama tidak diubah sama sekali. Baris buatan memakai nilai kategori yang ada pada data asli, tetapi bukan hasil pengamatan lapangan, sehingga temuan tidak boleh digeneralisasi ke populasi laptop umum. Perbandingan baris asli dan buatan direncanakan di M2.

**`data/raw/` tidak boleh diubah.** Berkas `laptopPrice_1100.csv` tidak boleh diedit, ditimpa, dirapikan, atau diganti namanya. Semua perubahan ditulis sebagai kode di notebook dan hasilnya disimpan ke `data/processed/`. Siapa pun bisa memeriksa bahwa berkas masih asli dengan mencocokkan checksum:

```bash
sha256sum data/raw/laptopPrice_1100.csv
```

Di Windows (PowerShell):

```powershell
Get-FileHash data/raw/laptopPrice_1100.csv -Algorithm SHA256
```

Berkas CSV dikecualikan dari konversi akhir baris di `.gitattributes` (`*.csv -text`), jadi hasil clone di Windows maupun Linux memiliki byte yang sama dengan checksum di atas.

### Penanganan data pribadi

Tidak ada data pribadi pada ke-20 kolom. Setiap baris adalah satu listing laptop berisi atribut produk dan angka agregat per listing; tidak ada nama, email, nomor telepon, maupun pengenal orang. Kolom `rating`, `Number of Ratings`, dan `Number of Reviews` hanya berupa angka agregat tanpa identitas pemberi ulasan. Rincian penandaan per kolom ada di [`data_dictionary.md`](data_dictionary.md) dan bagian 4 proposal. Repositori bersifat publik.

## Struktur repositori

```
├── README.md
├── requirements.txt
├── .gitattributes            akhir baris CSV dipertahankan agar checksum konsisten
├── data_dictionary.md
├── AI_usage_log.md
├── cleaning_log.md           template starter kit (diisi mulai M2)
├── data/
│   ├── raw/                  data asli, tidak pernah diubah (laptopPrice_1100.csv)
│   └── processed/            hasil pembersihan (diisi di M2)
├── notebooks/
│   ├── 01_quality.ipynb      M2 — diagnosis kualitas data
│   ├── 02_cleaning.ipynb     M2 — pembersihan dan validasi
│   ├── 03_univariate.ipynb   M3 — analisis univariat
│   ├── 04_multivariate.ipynb M3 — analisis bivariat dan multivariat
│   └── 05_advanced.ipynb     M5 — regresi, clustering, PCA
├── knime/                    workflow .knwf (M4)
├── reports/
│   ├── Proposal_M1.pdf
│   ├── Bukti_Sumber_Lisensi_Data.pdf
│   └── figures/
└── latihan_individu/         arsip praktikum P02–P05 tiap anggota (bukan data proyek)
```

## Cara menjalankan

Tahap M1 belum punya notebook analisis; kelima notebook dan `cleaning_log.md` masih berupa template dari starter kit. Langkah di bawah berlaku saat notebook sudah diisi.

```bash
git clone https://github.com/Viaaannn/Kerasss-TIM-EDA.git
cd Kerasss-TIM-EDA
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

Jalankan notebook berurutan dengan Restart & Run All: `01_quality`, `02_cleaning`, `03_univariate`, `04_multivariate`, `05_advanced`. Workflow KNIME (`knime/`) dijalankan setelah `02_cleaning`, karena memakai berkas di `data/processed/`.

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

## Status milestone

| Milestone | Tag Git | Status |
|-----------|---------|--------|
| M1 | `m1` | Selesai — proposal, kamus data, dataset awal, bukti sumber dan lisensi |
| M2 | `m2` | Belum dikerjakan |
| M3 | `m3` | Belum dikerjakan |
| M4 | `m4` | Belum dikerjakan |
| M5 | `m5` | Belum dikerjakan |

## Catatan

- Satuan harga belum dipastikan (kemungkinan rupee India). Lihat `data_dictionary.md`.
- 277 dari 1.100 baris (25,2%) adalah baris buatan bertanda `is_synthetic = 1`; rincian prosedur pembuatannya belum terdokumentasi.
- Penggunaan AI generatif dicatat di [`AI_usage_log.md`](AI_usage_log.md).
- Riwayat keputusan pembersihan (`cleaning_log.md`) masih berupa template starter kit dan akan diisi mulai M2.
