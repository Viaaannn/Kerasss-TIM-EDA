# Cleaning Log

**Tim:** Kerasss — Eka Nurviantoro (0110225028), Muhamad Rafly Zidan (0110225096), Muhamad Yusuf Fathurrohman (0110225153), Mulki Fahrudien (0110225084)
**Dataset:** `data/raw/laptopPrice_1100.csv` → `data/processed/laptopPrice_1100_bersih.csv`
**Baris mentah:** 1.100 → **baris bersih:** 1.079 (kolom 20 → 22)
**Terakhir diperbarui:** 20 Desember 2026

---

## Urutan langkah

| # | Langkah | Kolom | Baris terdampak | Keputusan | Alasan |
|---|---|---|---|---|---|
| 1 | Perbaiki tipe data | `ram_gb`, `ssd`, `hdd`, `graphic_card_gb`, `rating` | 1.100 baris × 5 kolom | Teks bersatuan → numerik (`int64`; `rating` `float64` 1–5) | Format satuan 100% konsisten (regex `^\d+ GB$` dan `^[1-5] stars?$` lolos untuk semua baris) sehingga penguraian tidak kehilangan nilai; teks bersatuan tidak bisa dianalisis sebagai angka. |
| 2 | Buang spasi pada kolom teks | 11 kolom teks tersisa | 0 sel berubah | `strip()` diterapkan; tidak ada spasi di awal/akhir | Spasi berlebih dapat memecah satu kategori menjadi beberapa; pemeriksaan menunjukkan 0 sel berspasi sehingga langkah ini murni pengaman dan tidak mengubah nilai. |
| 3 | Placeholder menjadi kosong | `processor_gnrtn`, `rating` | 645 sel (315 + 330); 0 baris dibuang | Ubah placeholder menjadi `NaN`; baris dipertahankan | `"Not Available"` terikat keluarga prosesor (AMD 98,5% vs Intel 6,6% vs M1 0%; χ² = 838,51; V = 0,873) dan `"3 stars"` muncul 330/330 saat `Ratings = 0` → keduanya nilai bawaan, bukan nilai sah; dijadikan `NaN` agar tidak mengarang generasi/rating; baris dipertahankan karena kolom lain lengkap dan penting untuk analisis harga. |
| 4 | Seragamkan kategori | `brand` | 265 sel (Lenovo 181, acer 66, Avita 18) | Ubah ke huruf besar: LENOVO, ACER, AVITA (pemetaan manual) | Tiga dari delapan merek tidak konsisten kapitalisasinya sehingga satu merek berisiko terhitung sebagai dua kategori; lima merek sudah huruf besar dan nama merek adalah singkatan/nama diri, sehingga huruf besar mengikuti mayoritas; pemetaan manual diverifikasi tidak menimbulkan tabrakan kategori. |
| 5 | Tangani duplikat | seluruh 20 kolom | 21 baris dihapus (1.100 → 1.079) | Hapus duplikat penuh, `keep='first'` | Tanpa ID listing, baris identik pada 20 kolom tidak dapat dibedakan sebagai unit berbeda; 16 kelompok duplikat (14×2, 1×3, 1×6; semua baris asli) menggelembungkan bobot kelompok tertentu dan menggeser statistik; `keep='first'` karena tidak ada penanda waktu; duplikat spesifikasi+harga dengan rating berbeda (16 baris kelebihan) tidak dihapus karena dapat merepresentasikan listing berbeda. |
| 6 | Tangani nilai mustahil | `processor_gnrtn` | 31 sel (M1 27, Ryzen 5 4); 0 baris dibuang | Kosongkan label generasi non-Core; outlier & anomali domain dipertahankan | Generasi hanya berlaku untuk Intel Core; M1 dan Ryzen 5 berlabel `10th` adalah label palsu yang akan menciptakan hubungan palsu dengan harga → dikosongkan tanpa menebak; 60 harga di atas pagar IQR 154.760 adalah laptop premium yang sah → dipertahankan; anomali 32-bit/DDR5 belum dapat diverifikasi mana yang salah → dipertahankan dan dilaporkan. |
| 7 | Tangani nilai kosong | `processor_gnrtn`, `rating` | 662 sel (345 + 317); 0 baris dibuang | Biarkan `NaN`; tanpa imputasi; tanpa membuang baris | Kekosongan tidak acak: generasi 100% hilang pada AMD dan M1 vs 6,6% Intel (χ² = 855,74; V = 0,891) dan rating hilang justru pada laptop lebih mahal (median 81.990 vs 59.100; p = 7,3 × 10⁻²¹). Imputasi modus/median mengarang generasi Intel untuk AMD dan rating 3 untuk listing tanpa penilai; listwise deletion menghilangkan 557 dari 1.079 baris (51,6%); MAR vs MNAR tak dapat dibedakan → `NaN` dibiarkan dan analisis memakai complete-case per pertanyaan sambil melaporkan n. |
| 8 | Buat kolom turunan | `processor_gen_num`, `storage_total_gb` | 2 kolom baru untuk 1.079 baris | Tambah `processor_gen_num` (float) dan `storage_total_gb = ssd + hdd` (int) | Analisis harga butuh generasi sebagai angka ordinal dan total penyimpanan sebagai satu besaran; kolom asli dipertahankan untuk audit; `processor_gen_num` mewarisi `NaN` (bukan 0) agar tidak terbaca generasi terendah; `storage_total_gb` aman karena 0 baris tanpa penyimpanan. |

---

## Peta keputusan manual

| Nilai asal | Diubah menjadi | Dasar keputusan |
|---|---|---|
| `Lenovo` | `LENOVO` | Nama merek; lima dari delapan merek sudah ditulis huruf besar penuh (`ASUS`, `DELL`, `HP`, `MSI`, `APPLE`), sehingga huruf besar mengikuti mayoritas dan konvensi penulisan merek. Diperiksa dengan `strip().lower()`: tidak ada varian lain maupun tabrakan kategori (tetap 8 merek unik). |
| `acer` | `ACER` | Sama seperti di atas; `acer` adalah merek Acer yang lazim ditulis kapital; satu-satunya varian dalam data. |
| `Avita` | `AVITA` | Sama seperti di atas; merek Avita; satu-satunya varian dalam data. |

Catatan: tidak ada penggabungan sinonim atau koreksi salah ketik. Pemeriksaan `strip().lower()` pada seluruh kolom teks tidak menemukan kategori kembar; label `ThinNlight` dan `processor_brand = M1` tidak diubah (lihat tabel berikut).

---

## Yang sengaja TIDAK diubah

| Masalah | Mengapa dibiarkan | Akibat bagi analisis |
|---|---|---|
| Duplikat spesifikasi + harga dengan rating/review berbeda: 15 kelompok, 16 baris kelebihan di luar 21 duplikat penuh | Dapat merepresentasikan listing atau waktu pengambilan berbeda; rating/review yang berbeda menunjukkan baris bukan salinan identik; tanpa ID listing tidak dapat dipastikan duplikat | Bobot kombinasi spesifikasi tersebut sedikit lebih besar (16 dari 1.079 baris = 1,5%); analisis harga memakai statistik robust dan keterbatasan ini dilaporkan. |
| Nilai ekstrem `Price`: 60 baris di atas pagar IQR atas 154.760 (z maksimum 8,21) | Bukan nilai mustahil — laptop premium yang sah (mis. ASUS Core i9 16 GB + SSD 3.072 GB seharga 441.990; APPLE M1 32 GB seharga 309.990); menghapusnya akan memotong populasi kelas atas | Sebaran menjulur ke kanan (rata-rata 75.930 > median 63.990); M3 memakai median/IQR atau transformasi log dan memeriksa sensitivitas tanpa outlier. |
| Anomali domain: 50 baris generasi ke-11 ber-`os_bit` 32-bit, 2 Core i9 32-bit, 1 baris generasi ke-8 ber-RAM DDR5 | Tidak ada dasar untuk memutuskan kolom mana yang salah; data sumber tidak menyediakan pembanding | Dapat sedikit menggeser tabulasi silang generasi × `os_bit` dan generasi × `ram_type`; dilaporkan sebagai keterbatasan, tidak dikoreksi. |
| 4 listing `Core i5` (ACER) dengan generasi `"Not Available"` | Sudah termasuk placeholder yang dijadikan `NaN` pada Langkah 3; tidak ada dasar untuk menebak generasi | Generasi diketahui untuk 374 dari 378 Core i5; analisis generasi memakai 734 baris yang generasinya diketahui. |
| Nol pada `ssd` (163), `hdd` (820), `graphic_card_gb` setelah dedup | Nol struktural: komponen memang tidak ada (tidak ada baris yang `ssd = 0` dan `hdd = 0` sekaligus), bukan data hilang | Tetap 0, bukan `NaN`; `storage_total_gb` dihitung dari `ssd + hdd` dan selalu ≥ 128 GB. |
| Label `ThinNlight` pada `weight` | Tidak ada varian penulisan lain (338 baris setelah dedup; satu-satunya label segmen tipis-ringan); kemungkinan singkatan "Thin & Light" dicatat di kamus data | Kategori tetap terbaca; tidak ada kategori pecah. |
| `processor_brand = M1` | Mencampur pembuat prosesor dan nama chip, tetapi konsisten dengan `processor_name = M1` dan `brand = APPLE` (27/27 baris setelah dedup) | Dipertahankan agar sama dengan sumber; dijelaskan di kamus data. |
| Baris sintetis (`is_synthetic = 1`, 277 baris; 98 di antaranya bergenerasi kosong, 74 tanpa rating) | Bagian sah dari dataset yang disiapkan untuk memenuhi syarat ukuran minimal; profil harga dan kategori mirip baris asli (median 62.880 vs 63.990), tetapi bukan pengamatan lapangan | Semua analisis M3 wajib melaporkan hasil dengan dan tanpa baris sintetis sebagai pemeriksaan kepekaan. |
| 1.007 sel `NaN` setelah pembersihan (345 `processor_gnrtn`, 317 `rating`, 345 `processor_gen_num`) | `NaN` adalah representasi jujur untuk nilai yang tidak tercatat; imputasi akan mengarang generasi Intel untuk AMD/M1 dan rating untuk listing tanpa penilai | Analisis memakai complete-case per pertanyaan dan melaporkan n (762 untuk rating, 734 untuk generasi, 522 untuk keduanya); `NaN` tidak boleh diperlakukan sebagai nol atau rating 3. |

---

## Pertanyaan yang belum terjawab

- [ ] Apakah satuan `Price` rupee India (INR)? Berkas tidak mencantumkan mata uang; perlu konfirmasi sebelum interpretasi nominal harga ditulis di M3.
- [ ] Bagaimana prosedur rinci pembuatan 277 baris `is_synthetic = 1` (aturan, seed, apakah memakai AI generatif)? Belum terdokumentasi di repositori.
- [ ] Apakah 50 baris generasi ke-11 ber-`os_bit` 32-bit, 2 Core i9 32-bit, dan 1 baris generasi ke-8 ber-DDR5 merupakan kesalahan pencatatan sumber atau kombinasi yang sah? Tidak ada sumber eksternal pembanding.
- [ ] Apakah 21 duplikat penuh dan 16 baris spesifikasi+harga dengan rating berbeda berasal dari listing ganda atau pengambilan data berulang? Tidak ada ID listing maupun tanggal pengambilan.
- [ ] Apakah `graphic_card_gb = 0 GB` benar berarti tanpa kartu grafis terpisah (bukan GPU terintegrasi)? Masih asumsi.
- [ ] Template resmi `TEMPLATE_Data_Quality_Report.docx` dan skrip `cek_m2.py` tidak tersedia di folder proyek maupun FileFilenua saat pengerjaan; perlu konfirmasi dosen apakah struktur laporan dan verifikasi manual (assert di notebook 02) sudah memadai.

---

## Dampak keseluruhan

| Ukuran | Sebelum | Sesudah | Catatan |
|---|---|---|---|
| Jumlah baris | 1.100 | 1.079 | −21 duplikat penuh dihapus; 802 baris asli + 277 baris sintetis |
| Jumlah kolom | 20 | 22 | + `processor_gen_num`, + `storage_total_gb` |
| Total sel kosong | 0 | 1.007 | 645 sel placeholder dijadikan `NaN` di Langkah 3; setelah dedup tersisa 631 sel (314 `processor_gnrtn` + 317 `rating`), lalu +31 label generasi non-Core di Langkah 6 = 662 sel di 20 kolom asli; ditambah 345 sel `processor_gen_num` yang mewarisi `NaN` = 1.007 sel; kolom lain 0 |
| Baris duplikat | 21 | 0 | seluruhnya baris asli (`is_synthetic = 0`); 16 kelompok (14×2, 1×3, 1×6); duplikat sintetis 0 |
| Kategori pada kolom kunci | `brand`: 8 nilai, 3 di antaranya tidak kapital (`Lenovo`, `acer`, `Avita`); `processor_gnrtn`: 8 nilai termasuk `"Not Available"`; `rating`: 5 label teks + placeholder `"3 stars"` | `brand`: 8 kategori huruf besar; `processor_gnrtn`: 7 label generasi valid + `NaN`; `rating`: ordinal 1–5 + `NaN` | 265 sel `brand` diseragamkan; 315 placeholder generasi + 31 label non-Core → 345 `NaN`; 330 placeholder rating → 317 `NaN` setelah dedup; rata-rata rating valid 3,814 (dari 3,570 bila placeholder dihitung) |
| `Price` rata-rata / median | 76.033 / 63.990 | 75.930 / 63.990 | distribusi hampir tidak bergeser setelah dedup (Q1 45.990 → 45.960; Q3 89.580 → 89.480; maks tetap 441.990) |

> **Nilai kosong bertambah** dari 0 menjadi 1.007 sel karena placeholder yang tadinya menyamar sebagai angka (`"Not Available"`, `"3 stars"` saat `Ratings = 0`) kini jujur mengaku kosong, ditambah kolom turunan `processor_gen_num` yang mewarisi kekosongan generasi. Ini adalah hasil yang diharapkan, bukan kehilangan data.

---

## Reproduktibilitas

- [x] Notebook berjalan dari awal sampai akhir setelah *Restart and run all* — `01_quality.ipynb` (40 sel, 0 galat) dan `02_cleaning.ipynb` (35 sel, 0 galat), 20 Desember 2026.
- [x] Pembersihan dibungkus dalam satu fungsi, bukan tersebar di banyak sel — `bersihkan(df_raw)` di `02_cleaning.ipynb`; hasilnya diuji identik dengan `df` langkah 1–8 (`df.equals(bersihkan(df_raw))`).
- [x] `data/raw/` tidak berubah — SHA-256 `5408f5ff616797a25269a83e469779b27efd3e9253d77645bd6510b9f2f1d028` diverifikasi di awal dan akhir kedua notebook; berkas tidak disertakan dalam paket unggah LMS (tetap di repositori sebagai bukti keterlacakan).
- [x] Hasil tersimpan di `data/processed/laptopPrice_1100_bersih.csv` — 1.079 baris × 22 kolom, 109.355 byte, akhir baris LF; dibaca ulang dan identik dengan `df`.
- [ ] `python cek_m2.py` berjalan tanpa status GAGAL — **skrip tidak tersedia** di folder proyek maupun FileFilenua saat pengerjaan; validasi pengganti dilakukan dengan blok `assert` di `02_cleaning.ipynb` (seluruhnya lolos) dan pemeriksaan manual atas checklist PANDUAN M2. Perlu konfirmasi dosen.
