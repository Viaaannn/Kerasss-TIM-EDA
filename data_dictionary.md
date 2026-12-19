# Kamus Data

| Butir | Keterangan |
|-------|------------|
| **Dataset** | Harga dan spesifikasi laptop (1.100 listing) |
| **Berkas** | `data/raw/laptopPrice_1100.csv` |
| **Ukuran** | 1.100 baris × 20 kolom, tanpa sel kosong (NaN) |
| **Checksum SHA-256** | `5408f5ff616797a25269a83e469779b27efd3e9253d77645bd6510b9f2f1d028` |
| **Sumber** | Kaggle — *Laptop Prices Dataset* oleh Anubhav Goyal (`anubhavgoyal10`), <https://www.kaggle.com/datasets/anubhavgoyal10/laptop-prices-dataset> |
| **Lisensi** | CC0: Public Domain (CC0 1.0 Universal) |
| **Komposisi** | 823 baris asli dari dataset Kaggle (`is_synthetic = 0`) + 277 baris tambahan buatan tim (`is_synthetic = 1`, 25,2%) |
| **Tanggal verifikasi** | 20 Desember 2026 |

Kolom **Tipe** ditulis sebagai `tipe di berkas mentah → tipe rencana analisis`. Tipe rencana adalah usulan untuk M2, bukan perubahan pada data mentah. Tanda `–` berarti tidak bersatuan. Kolom **Data pribadi?** memakai tiga kategori: `langsung` (mengidentifikasi orang secara langsung), `tidak langsung` (bisa mengidentifikasi bila digabung dengan data lain), dan `tidak` (tidak berkaitan dengan orang perorangan). Kolom **Sumber** merujuk pada asal variabel: *Berkas mentah (Kaggle + tim)* berarti kolom tersebut ada di `data/raw/laptopPrice_1100.csv`, yang berisi 823 baris asli dari dataset Kaggle (19 kolom) ditambah 277 baris buatan tim (termasuk kolom ke-20, `is_synthetic`).

## Daftar variabel

| No | Nama kolom | Tipe | Satuan | Deskripsi | Nilai yang mungkin (jumlah baris) | Data pribadi? | Sumber |
|----|------------|------|--------|-----------|-----------------------------------|---------------|--------|
| 1 | `brand` | teks → kategorikal nominal | – | Merek laptop. Penulisan huruf besar-kecil belum seragam (mis. `acer`). | ASUS (354), DELL (202), Lenovo (181), HP (180), acer (66), MSI (62), APPLE (37), Avita (18) | tidak | Berkas mentah (Kaggle + tim) |
| 2 | `processor_brand` | teks → kategorikal nominal | – | Pembuat prosesor. Nilai `M1` sebenarnya nama chip Apple, bukan pembuat, jadi kolom ini mencampur pembuat dan nama chip. | Intel (802), AMD (266), M1 (32) | tidak | Berkas mentah (Kaggle + tim) |
| 3 | `processor_name` | teks → kategorikal nominal | – | Seri prosesor. | Core i5 (384), Core i3 (219), Core i7 (140), Ryzen 5 (104), Ryzen 7 (83), Ryzen 3 (42), Ryzen 9 (38), M1 (32), Celeron Dual (31), Pentium Quad (17), Core i9 (10) | tidak | Berkas mentah (Kaggle + tim) |
| 4 | `processor_gnrtn` | teks → kategorikal ordinal | generasi ke-n | Generasi prosesor. Berisi `Not Available` di 315 baris (28,6%); 32 laptop berprosesor Apple M1 tercatat `10th` (janggal). | 4th (2), 7th (10), 8th (54), 9th (8), 10th (262), 11th (443), 12th (6), Not Available (315) | tidak | Berkas mentah (Kaggle + tim) |
| 5 | `ram_gb` | teks → numerik diskret | GB | Kapasitas RAM, tertulis seperti `8 GB`. Perlu diurai di M2. | 4 GB (300), 8 GB (565), 16 GB (233), 32 GB (2) | tidak | Berkas mentah (Kaggle + tim) |
| 6 | `ram_type` | teks → kategorikal nominal | – | Jenis RAM. | DDR3 (10), DDR4 (946), DDR5 (14), LPDDR3 (18), LPDDR4 (35), LPDDR4X (77) | tidak | Berkas mentah (Kaggle + tim) |
| 7 | `ssd` | teks → numerik diskret | GB | Kapasitas SSD, tertulis seperti `512 GB`. `0 GB` diduga berarti tidak ada SSD. | 0 GB (164), 128 GB (3), 256 GB (242), 512 GB (532), 1024 GB (156), 2048 GB (2), 3072 GB (1) | tidak | Berkas mentah (Kaggle + tim) |
| 8 | `hdd` | teks → numerik diskret | GB | Kapasitas HDD, tertulis seperti `1024 GB`. `0 GB` diduga berarti tidak ada HDD. | 0 GB (839), 512 GB (53), 1024 GB (207), 2048 GB (1) | tidak | Berkas mentah (Kaggle + tim) |
| 9 | `os` | teks → kategorikal nominal | – | Sistem operasi bawaan. | Windows (1043), Mac (37), DOS (20) | tidak | Berkas mentah (Kaggle + tim) |
| 10 | `os_bit` | teks → kategorikal biner | bit | Arsitektur sistem operasi. 149 baris tercatat 32-bit, termasuk 50 laptop Intel generasi ke-11; kewajarannya perlu dicek. | 32-bit (149), 64-bit (951) | tidak | Berkas mentah (Kaggle + tim) |
| 11 | `graphic_card_gb` | teks → numerik diskret | GB | Memori kartu grafis, tertulis seperti `4 GB`. `0 GB` diduga berarti tanpa kartu grafis terpisah (asumsi, belum terverifikasi). | 0 GB (769), 2 GB (85), 4 GB (175), 6 GB (50), 8 GB (21) | tidak | Berkas mentah (Kaggle + tim) |
| 12 | `weight` | teks → kategorikal nominal | – | Nama kolom menyesatkan: isinya segmen/kelas laptop, bukan berat dalam kilogram. | Casual (699), ThinNlight (348), Gaming (53) | tidak | Berkas mentah (Kaggle + tim) |
| 13 | `warranty` | teks → kategorikal ordinal | tahun | Masa garansi. | No warranty (379), 1 year (677), 2 years (30), 3 years (14) | tidak | Berkas mentah (Kaggle + tim) |
| 14 | `Touchscreen` | teks → kategorikal biner | – | Apakah layar sentuh. | No (971), Yes (129) | tidak | Berkas mentah (Kaggle + tim) |
| 15 | `msoffice` | teks → kategorikal biner | – | Apakah Microsoft Office sudah terpasang. | No (741), Yes (359) | tidak | Berkas mentah (Kaggle + tim) |
| 16 | `Price` | bilangan bulat → numerik kontinu | mata uang tidak dinyatakan di berkas (kemungkinan rupee India, belum terverifikasi) | Harga listing laptop. Distribusi menjulur ke kanan. | 16.990–441.990; median 63.990; rata-rata 76.033 | tidak | Berkas mentah (Kaggle + tim) |
| 17 | `rating` | teks → numerik ordinal | bintang (1–5) | Rating listing, tertulis seperti `4 stars`. Semua listing dengan `Number of Ratings` = 0 berrating `3 stars` (diduga nilai bawaan). | 1 star (3), 2 stars (10), 3 stars (463), 4 stars (605), 5 stars (19) | tidak | Berkas mentah (Kaggle + tim) |
| 18 | `Number of Ratings` | bilangan bulat → numerik diskret | jumlah penilai | Banyaknya pembeli yang memberi rating. | 0–15.279; nol di 330 baris | tidak | Berkas mentah (Kaggle + tim) |
| 19 | `Number of Reviews` | bilangan bulat → numerik diskret | jumlah ulasan | Banyaknya ulasan tertulis. Tidak pernah melebihi `Number of Ratings`. | 0–1.947; nol di 412 baris | tidak | Berkas mentah (Kaggle + tim) |
| 20 | `is_synthetic` | bilangan bulat → kategorikal biner | – | Penanda asal baris: `0` = baris asli dari dataset Kaggle, `1` = baris tambahan buatan tim untuk memenuhi syarat ukuran minimal sekitar 1.000 baris. Baris buatan memakai nilai kategori yang ada pada data asli; prosedur rincinya belum terdokumentasi. | 0 (823), 1 (277) | tidak | Ditambahkan tim pada berkas mentah |

## Tindakan penanganan data pribadi

| Kolom | Kategori | Tindakan | Alasan |
|-------|----------|----------|--------|
| `brand` | tidak | Dipertahankan | Merek laptop; atribut produk, bukan data orang. |
| `processor_brand` | tidak | Dipertahankan | Pembuat prosesor; atribut produk. |
| `processor_name` | tidak | Dipertahankan | Seri prosesor; atribut produk. |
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

Tidak ada kolom yang perlu dihapus, di-hash, atau digeneralisasi. Pemeriksaan pola email, nomor telepon, dan URL akan ditambahkan di `notebooks/01_quality.ipynb` (M2) sebagai pengaman tambahan.

## Catatan tambahan

- **Satuan harga:** berkas tidak mencantumkan mata uang. Rentang 16.990–441.990 membuat kami menduga rupee India (INR), tetapi ini belum terverifikasi.
- **`weight` bukan berat:** isinya kelas laptop (`Casual`, `ThinNlight`, `Gaming`). Nama kolom dipertahankan agar sama dengan berkas mentah.
- **Nilai `0 GB`:** pada `ssd`, `hdd`, dan `graphic_card_gb`, nilai ini diduga berarti komponen tidak ada, bukan data hilang.
- **`Not Available`:** pada `processor_gnrtn` ini adalah nilai pengganti yang ditulis apa adanya di berkas, bukan sel kosong. Hampir seluruhnya prosesor AMD (262 dari 266 baris) serta seluruh Celeron Dual dan Pentium Quad.
- **Rating bawaan:** seluruh 330 listing dengan `Number of Ratings = 0` berrating `3 stars`; nilainya diduga bawaan sistem, bukan penilaian pembeli.
- **Duplikat:** ada 21 baris duplikat penuh, seluruhnya di antara 823 baris asli (`is_synthetic = 0`).
- **Anomali lain yang perlu dicek:** 32 laptop berprosesor Apple M1 tercatat bergenerasi `10th`; 149 baris tercatat 32-bit (50 di antaranya Intel generasi ke-11); `Price` memiliki nilai ekstrem sampai 441.990.
- **Baris sintetis:** 277 baris terakhir (`is_synthetic = 1`) ditambahkan tim. Seluruh nilai kategorinya ada pada data asli, tidak ada yang duplikat, dan 74 di antaranya mengikuti pola rating bawaan (`Number of Ratings = 0` → `3 stars`). Baris ini tidak boleh diperlakukan sebagai pengamatan lapangan.
- **`processor_brand` = `M1`:** tercampur antara pembuat prosesor dan nama chip; perlu dipertimbangkan saat analisis merek/prosesor.
