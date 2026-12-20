# Kamus Data

| Butir | Keterangan |
|-------|------------|
| **Dataset** | Harga dan spesifikasi laptop (1.100 listing mentah → 1.079 listing bersih) |
| **Berkas mentah** | `data/raw/laptopPrice_1100.csv` — 1.100 baris × 20 kolom, tanpa sel kosong (NaN) literal; **tidak pernah diubah** |
| **Berkas bersih** | `data/processed/laptopPrice_1100_bersih.csv` — 1.079 baris × 22 kolom, 1.007 sel kosong (NaN); hasil `notebooks/02_cleaning.ipynb` |
| **Checksum SHA-256 berkas mentah** | `5408f5ff616797a25269a83e469779b27efd3e9253d77645bd6510b9f2f1d028` |
| **Sumber** | Kaggle — *Laptop Prices Dataset* oleh Anubhav Goyal (`anubhavgoyal10`), <https://www.kaggle.com/datasets/anubhavgoyal10/laptop-prices-dataset> |
| **Lisensi** | CC0: Public Domain (CC0 1.0 Universal) |
| **Komposisi bersih** | 802 baris asli dari dataset Kaggle (`is_synthetic = 0`) + 277 baris tambahan buatan tim (`is_synthetic = 1`, 25,7%); 21 duplikat penuh dihapus |
| **Tanggal verifikasi** | 20 Desember 2026 |

Kolom **Tipe** ditulis sebagai `tipe di berkas mentah → tipe di berkas bersih (M2)`. Kolom **Nilai yang mungkin** memakai data bersih (n = 1.079); angka mentah (n = 1.100) dicantumkan dalam tanda kurung bila berbeda. Tanda `–` berarti tidak bersatuan. Kolom **Data pribadi?** memakai tiga kategori: `langsung` (mengidentifikasi orang secara langsung), `tidak langsung` (bisa mengidentifikasi bila digabung dengan data lain), dan `tidak` (tidak berkaitan dengan orang perorangan). Kolom **Sumber** merujuk pada asal variabel: *Berkas mentah (Kaggle + tim)* berarti kolom tersebut ada di `data/raw/laptopPrice_1100.csv`; *Turunan M2* berarti ditambahkan di `notebooks/02_cleaning.ipynb`.

## Daftar variabel

| No | Nama kolom | Tipe | Satuan | Deskripsi | Nilai yang mungkin (jumlah baris; bersih n=1.079, mentah n=1.100) | Data pribadi? | Sumber |
|----|------------|------|--------|-----------|-----------------------------------|---------------|--------|
| 1 | `brand` | teks → kategorikal nominal | – | Merek laptop. Penulisan diseragamkan huruf besar di M2 (`Lenovo` → `LENOVO`, `acer` → `ACER`, `Avita` → `AVITA`; 265 baris mentah). | ASUS 348 (354), DELL 200 (202), LENOVO 181, HP 180, ACER 66, MSI 62, APPLE 32 (37), AVITA 10 (18) | tidak | Berkas mentah (Kaggle + tim); diseragamkan M2 |
| 2 | `processor_brand` | teks → kategorikal nominal | – | Pembuat prosesor. Nilai `M1` sebenarnya nama chip Apple, bukan pembuat; dipertahankan agar sama dengan sumber. | Intel 786 (802), AMD 266, M1 27 (32) | tidak | Berkas mentah (Kaggle + tim) |
| 3 | `processor_name` | teks → kategorikal nominal | – | Seri prosesor. | Core i5 378 (384), Core i3 216 (219), Core i7 134 (140), Ryzen 5 104, Ryzen 7 83, Ryzen 3 42, Ryzen 9 38, Celeron Dual 30 (31), M1 27 (32), Pentium Quad 17, Core i9 10 | tidak | Berkas mentah (Kaggle + tim) |
| 4 | `processor_gnrtn` | teks → kategorikal ordinal (teks) | generasi ke-n | Generasi prosesor; hanya valid untuk Intel Core (Core i3/i5/i7/i9). Placeholder `"Not Available"` (315 baris mentah) dan label generasi non-Core (`M1`/`Ryzen 5` berlabel `10th`; 31 baris setelah dedup) dijadikan `NaN` di M2. | 11th 437 (443), 10th 225 (262), 8th 48 (54), 7th 8 (10), 9th 8, 12th 6, 4th 2, NaN 345 (0 literal; 315 `"Not Available"`) | tidak | Berkas mentah (Kaggle + tim); dibersihkan M2 |
| 5 | `ram_gb` | teks `"N GB"` → numerik diskret (`int64`) | GB | Kapasitas RAM; diurai dari teks di M2. | 4 (297/300), 8 (551/565), 16 (229/233), 32 (2); rentang 4–32, median 8 | tidak | Berkas mentah (Kaggle + tim); tipe diperbaiki M2 |
| 6 | `ram_type` | teks → kategorikal nominal | – | Jenis RAM. | DDR4 927 (946), LPDDR4X 75 (77), LPDDR4 35, LPDDR3 18, DDR5 14, DDR3 10 | tidak | Berkas mentah (Kaggle + tim) |
| 7 | `ssd` | teks `"N GB"` → numerik diskret (`int64`) | GB | Kapasitas SSD; diurai dari teks di M2. `0` berarti tidak ada SSD (nol struktural). | 0 (163/164), 128 (3), 256 (232/242), 512 (523/532), 1024 (155/156), 2048 (2), 3072 (1); median 512 | tidak | Berkas mentah (Kaggle + tim); tipe diperbaiki M2 |
| 8 | `hdd` | teks `"N GB"` → numerik diskret (`int64`) | GB | Kapasitas HDD; diurai dari teks di M2. `0` berarti tidak ada HDD (nol struktural). | 0 (820/839), 512 (52/53), 1024 (206/207), 2048 (1); median 0 | tidak | Berkas mentah (Kaggle + tim); tipe diperbaiki M2 |
| 9 | `os` | teks → kategorikal nominal | – | Sistem operasi bawaan. | Windows 1027 (1043), Mac 32 (37), DOS 20 | tidak | Berkas mentah (Kaggle + tim) |
| 10 | `os_bit` | teks → kategorikal biner | bit | Arsitektur sistem operasi. 149 baris tercatat 32-bit, termasuk 50 laptop generasi ke-11 dan 2 Core i9; dipertahankan dan dicatat sebagai keterbatasan. | 32-bit 149, 64-bit 930 (951) | tidak | Berkas mentah (Kaggle + tim) |
| 11 | `graphic_card_gb` | teks `"N GB"` → numerik diskret (`int64`) | GB | Memori kartu grafis; diurai dari teks di M2. `0` diduga berarti tanpa kartu grafis terpisah (asumsi, belum terverifikasi). | 0 (749/769), 2 (85), 4 (174/175), 6 (50), 8 (21) | tidak | Berkas mentah (Kaggle + tim); tipe diperbaiki M2 |
| 12 | `weight` | teks → kategorikal nominal | – | Nama kolom menyesatkan: isinya segmen/kelas laptop, bukan berat dalam kilogram. Label `ThinNlight` dipertahankan (kemungkinan singkatan "Thin & Light"). | Casual 688 (699), ThinNlight 338 (348), Gaming 53 | tidak | Berkas mentah (Kaggle + tim) |
| 13 | `warranty` | teks → kategorikal ordinal | tahun | Masa garansi. | 1 year 666 (677), No warranty 369 (379), 2 years 30, 3 years 14 | tidak | Berkas mentah (Kaggle + tim) |
| 14 | `Touchscreen` | teks → kategorikal biner | – | Apakah layar sentuh. | No 951 (971), Yes 128 (129) | tidak | Berkas mentah (Kaggle + tim) |
| 15 | `msoffice` | teks → kategorikal biner | – | Apakah Microsoft Office sudah terpasang. | No 721 (741), Yes 358 (359) | tidak | Berkas mentah (Kaggle + tim) |
| 16 | `Price` | bilangan bulat → numerik kontinu (`int64`) | mata uang tidak dinyatakan di berkas (kemungkinan rupee India, belum terverifikasi) | Harga listing laptop. Distribusi menjulur ke kanan; 60 nilai di atas pagar IQR atas 154.760 dipertahankan sebagai laptop premium. | 16.990–441.990; median 63.990; rata-rata 75.930 (mentah 76.033); Q1 45.960; Q3 89.480 | tidak | Berkas mentah (Kaggle + tim) |
| 17 | `rating` | teks `"N stars"` → numerik ordinal (`float64`) | bintang (1–5) | Rating listing. Placeholder `"3 stars"` pada `Number of Ratings = 0` dijadikan `NaN` di M2 (330 baris mentah; 317 setelah dedup). | 1: 3, 2: 10, 3: 132 (mentah 463), 4: 598 (605), 5: 19, NaN: 317; rata-rata valid 3,814 (mentah 3,570) | tidak | Berkas mentah (Kaggle + tim); tipe & placeholder diperbaiki M2 |
| 18 | `Number of Ratings` | bilangan bulat → numerik diskret (`int64`) | jumlah penilai | Banyaknya pembeli yang memberi rating. | 0–15.279; nol di 317 baris (mentah 330); median 17 | tidak | Berkas mentah (Kaggle + tim) |
| 19 | `Number of Reviews` | bilangan bulat → numerik diskret (`int64`) | jumlah ulasan | Banyaknya ulasan tertulis. Tidak pernah melebihi `Number of Ratings`. | 0–1.947; nol di 399 baris (mentah 412); median 2 | tidak | Berkas mentah (Kaggle + tim) |
| 20 | `is_synthetic` | bilangan bulat → kategorikal biner (`int64`) | – | Penanda asal baris: `0` = baris asli dari dataset Kaggle, `1` = baris tambahan buatan tim untuk memenuhi syarat ukuran minimal sekitar 1.000 baris. Prosedur rincinya belum terdokumentasi. | 0: 802 (823), 1: 277 | tidak | Ditambahkan tim pada berkas mentah |
| 21 | `processor_gen_num` | – (kolom baru) → numerik ordinal (`float64`) | generasi ke-n | **Turunan M2:** angka generasi hasil ekstraksi `^(\d+)th$` dari `processor_gnrtn`; `NaN` bila generasi kosong (345 baris). Jangan diisi 0. | 4: 2, 7: 8, 8: 48, 9: 8, 10: 225, 11: 437, 12: 6, NaN: 345 | tidak | Turunan M2 (`02_cleaning.ipynb`) |
| 22 | `storage_total_gb` | – (kolom baru) → numerik diskret (`int64`) | GB | **Turunan M2:** total penyimpanan = `ssd + hdd`. Tidak ada baris dengan keduanya nol. | 128: 2, 256: 142, 512: 568, 1024: 269, 1152: 1, 1280: 90, 1536: 3, 2048: 3, 3072: 1; rentang 128–3.072, median 512 | tidak | Turunan M2 (`02_cleaning.ipynb`) |

## Ringkasan nilai kosong pada data bersih

| Kolom | Jumlah NaN | Persen | Pola dan penanganan |
|-------|-----------:|-------:|---------------------|
| `processor_gnrtn` | 345 | 32,0% | Terikat `processor_brand`: AMD 100%, M1 100%, Intel 6,6% (χ² = 855,74; V = 0,891). Bukan MCAR; `NaN` dibiarkan, analisis generasi memakai 734 baris diketahui. |
| `rating` | 317 | 29,4% | Tepat saat `Number of Ratings = 0`; terkait harga (median 81.990 vs 59.100; p ≈ 7,3 × 10⁻²¹). `NaN` dibiarkan, analisis rating memakai 762 baris berating. |
| `processor_gen_num` | 345 | 32,0% | Mewarisi `NaN` dari `processor_gnrtn` (bukan 0). |
| Kolom lain (19 kolom) | 0 | 0% | – |
| **Total** | **1.007** | – | 662 sel di 20 kolom asli (345 + 317) + 345 sel di `processor_gen_num`. |

## Tindakan penanganan data pribadi

| Kolom | Kategori | Tindakan | Alasan |
|-------|----------|----------|--------|
| `brand` | tidak | Dipertahankan | Merek laptop; atribut produk, bukan data orang. |
| `processor_brand` | tidak | Dipertahankan | Pembuat prosesor; atribut produk. |
| `processor_name` | tidak | Dipertahankan | Seri prosesor; atribut produk (bukan nama orang). |
| `processor_gnrtn` | tidak | Dipertahankan | Generasi prosesor; atribut produk. |
| `ram_gb` | tidak | Dipertahankan | Kapasitas RAM; atribut produk. |
| `ram_type` | tidak | Dipertahankan | Jenis RAM; atribut produk. |
| `ssd` | tidak | Dipertahankan | Kapasitas SSD; atribut produk. |
| `hdd` | tidak | Dipertahankan | Kapasitas HDD; atribut produk. |
| `os` | tidak | Dipertahankan | Sistem operasi; atribut produk. |
| `os_bit` | tidak | Dipertahankan | Arsitektur sistem operasi; atribut produk. |
| `graphic_card_gb` | tidak | Dipertahankan | Memori kartu grafis; atribut produk. |
| `weight` | tidak | Dipertahankan | Segmen/kelas laptop; atribut produk. |
| `warranty` | tidak | Dipertahankan | Masa garansi; atribut produk. |
| `Touchscreen` | tidak | Dipertahankan | Fitur layar; atribut produk. |
| `msoffice` | tidak | Dipertahankan | Fitur perangkat lunak; atribut produk. |
| `Price` | tidak | Dipertahankan | Harga listing; bukan data keuangan pribadi. |
| `rating` | tidak | Dipertahankan | Rating agregat per listing; tanpa identitas pengulas. |
| `Number of Ratings` | tidak | Dipertahankan | Jumlah penilai agregat per listing; tanpa identitas pengulas. |
| `Number of Reviews` | tidak | Dipertahankan | Jumlah ulasan agregat per listing; tanpa identitas pengulas. |
| `is_synthetic` | tidak | Dipertahankan | Penanda asal baris; bukan data pribadi. |
| `processor_gen_num` | tidak | Dipertahankan | Turunan generasi prosesor; atribut produk. |
| `storage_total_gb` | tidak | Dipertahankan | Turunan kapasitas penyimpanan; atribut produk. |

Tidak ada kolom yang perlu dihapus, di-hash, atau digeneralisasi. Pemeriksaan regex email, nomor telepon, dan URL telah dilakukan pada seluruh kolom teks di `notebooks/01_quality.ipynb` dan diulang di `notebooks/02_cleaning.ipynb` sebelum penyimpanan: **0 sel cocok** dan tidak ada kolom pengenal. Karena itu tidak ada fungsi penyamaran (`samarkan`) yang diterapkan.

## Catatan tambahan

- **Dua versi data:** `data/raw/laptopPrice_1100.csv` (1.100 × 20) adalah arsip mentah yang tidak boleh diubah; analisis M3 ke depan memakai `data/processed/laptopPrice_1100_bersih.csv` (1.079 × 22). Rincian setiap langkah ada di `cleaning_log.md` dan `notebooks/02_cleaning.ipynb`.
- **Satuan harga:** berkas tidak mencantumkan mata uang. Rentang 16.990–441.990 membuat kami menduga rupee India (INR), tetapi ini belum terverifikasi.
- **`weight` bukan berat:** isinya kelas laptop (`Casual`, `ThinNlight`, `Gaming`). Nama kolom dipertahankan agar sama dengan berkas mentah; `ThinNlight` tidak diubah karena tidak ada varian penulisan lain.
- **Nilai `0` pada `ssd`, `hdd`, dan `graphic_card_gb`:** nol struktural — komponen tidak ada, bukan data hilang. Tidak ada baris yang `ssd` dan `hdd`-nya nol sekaligus.
- **`Not Available` dan label generasi non-Core:** pada data bersih keduanya sudah menjadi `NaN` di `processor_gnrtn`. Generasi hanya terisi untuk Intel Core (734 baris); seluruh AMD, M1, Celeron Dual, dan Pentium Quad tidak punya generasi.
- **Rating bawaan:** seluruh listing dengan `Number of Ratings = 0` di data mentah berrating `3 stars`; di data bersih ratingnya `NaN` (317 baris). Rata-rata rating valid 3,814 (bukan 3,570 yang tercemar placeholder).
- **Duplikat:** 21 duplikat penuh dihapus (semua baris asli; 1.100 → 1.079). Duplikat spesifikasi+harga dengan rating berbeda (16 baris kelebihan) sengaja dipertahankan dan dicatat di `cleaning_log.md`.
- **Anomali yang dipertahankan:** 50 baris generasi ke-11 ber-`os_bit` 32-bit, 2 Core i9 32-bit, 1 baris generasi ke-8 ber-RAM DDR5, dan 60 nilai `Price` di atas pagar IQR atas 154.760. Semua dilaporkan sebagai keterbatasan, tidak dikoreksi tanpa bukti.
- **Baris sintetis:** 277 baris terakhir (`is_synthetic = 1`) ditambahkan tim; 98 di antaranya bergenerasi kosong dan 74 tanpa rating. Profil harga mirip baris asli (median 62.880 vs 63.990 pada data bersih), tetapi baris ini tidak boleh diperlakukan sebagai pengamatan lapangan: analisis M3 wajib melaporkan hasil dengan dan tanpa `is_synthetic = 1`.
- **`processor_brand` = `M1`:** tercampur antara pembuat prosesor dan nama chip; dipertahankan karena konsisten dengan `processor_name = M1` dan `brand = APPLE`.
