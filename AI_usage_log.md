# AI Usage Log

Wajib diisi sesuai kebijakan mata kuliah. Catat **setiap** penggunaan AI generatif selama proyek berlangsung, termasuk yang hasilnya akhirnya tidak dipakai.

Tiga hal yang perlu diingat:

1. AI **boleh** dipakai untuk membantu menulis dan men-debug kode, mencari referensi fungsi, serta memperbaiki bahasa laporan.
2. Setiap angka, grafik, dan klaim **wajib dapat direproduksi dari kode tim**. Kesalahan yang berasal dari keluaran AI tetap menjadi tanggung jawab tim.
3. AI **tidak boleh** dipakai saat kuis, tes UTS, dan oral defense.

---

| # | Tanggal | Anggota | Alat | Tujuan | Prompt utama (ringkas) | Bagian yang dihasilkan / diubah | Diverifikasi? |
|---|---------|---------|------|--------|------------------------|----------------------------------|---------------|
| 1 | 20 Des 2026 | Tim Kerasss | Claude (Anthropic) | Menyiapkan draf awal seluruh deliverable M1 (proposal, kamus data, README, bukti sumber) untuk dataset 1.100 baris | "Unggah panduan project dan `laptopPrice_1100 (1).csv`, minta proposal (maks. 5 halaman), kamus data, README, AI usage log, dan catatan bukti sumber data, gaya hitam-putih dan bahasa mahasiswa" | Draf awal `reports/Proposal_M1.pdf`, `reports/Bukti_Sumber_Lisensi_Data.pdf`, `data_dictionary.md`, `README.md`, `AI_usage_log.md`; pengamatan awal kualitas data dihitung dengan pandas | Sebagian — angka kunci (1.100 baris; 277 sintetis; 315 `Not Available`; 21 duplikat; 330 tanpa rating; 149 32-bit; 32 M1 `10th`) dihitung ulang dengan pandas pada 20 Des 2026 dan cocok. Teks disunting ulang pada entri 2. |
| 2 | 20 Des 2026 | Eka Nurviantoro | OpenCode (agen AI, model DeepSeek V4.1 Flash) | Memfinalkan deliverable M1: verifikasi sumber dan lisensi data, membersihkan berkas lama, menulis ulang dokumen, membuat PDF final | "oke eksekusi" — melanjutkan draf M1 dengan data nama/NIM tim dan menyelesaikan M1 | `README.md`, `data_dictionary.md`, `AI_usage_log.md`, `reports/Proposal_M1.pdf`, `reports/Bukti_Sumber_Lisensi_Data.pdf`, tangkapan layar halaman dataset Kaggle, `.gitattributes` (akhir baris CSV dipertahankan), pembersihan berkas dataset 823 baris yang sudah tidak dipakai, penyalinan template resmi starter kit (`notebooks/01`–`05`, `cleaning_log.md`, `requirements.txt`, `.gitignore`) | Ya — seluruh angka (termasuk semua sebaran nilai di kamus data) dihitung ulang dengan pandas; identitas sumber data diverifikasi dengan mengunduh ulang berkas `laptopPrice.csv` (93.007 byte; 823 × 19) dari dataset Kaggle dan membandingkannya sel per sel dengan baris `is_synthetic = 0`; PDF dirender, dibaca ulang, dan jumlah halamannya diperiksa (3 dan 2 halaman, 20 Des 2026). |

---

## Catatan verifikasi M1

- Angka dihitung ulang dari `data/raw/laptopPrice_1100.csv` (125.426 byte pada Git; SHA-256 `5408f5ff…f1d028`) memakai pandas, bukan disalin dari draf: 1.100 baris × 20 kolom; 0 sel kosong; 823 baris `is_synthetic = 0` dan 277 baris `is_synthetic = 1`; 21 duplikat penuh (semua di baris asli); 315 `Not Available`; 330 baris tanpa rating (semua `3 stars`); 149 baris 32-bit; 32 laptop berprosesor Apple M1 bergenerasi `10th`; `Price` 16.990–441.990 dengan median 63.990 dan rata-rata 76.033.
- Sumber data diverifikasi dengan mengunduh ulang dataset Kaggle *Laptop Prices Dataset* (`anubhavgoyal10/laptop-prices-dataset`, lisensi CC0: Public Domain) melalui API publik Kaggle pada 20 Des 2026: berkas `laptopPrice.csv` berisi 823 baris × 19 kolom (93.007 byte) dan seluruh nilainya identik dengan baris `is_synthetic = 0` pada data tim.
- Tautan notebook Kaggle `maicolab/laptop-price` yang menjadi rujukan awal diperiksa pada 20 Des 2026: notebook tersebut memakai dataset lain (`sagaraiarchitect/laptop-price-explorer-the-ml-model`, 1.000 × 11 kolom, lisensi MIT). Karena itu sumber data yang dicantumkan adalah dataset Kaggle yang isinya cocok dengan berkas tim.
- Tidak ada penggunaan AI untuk mengubah `data/raw/`; seluruh pemeriksaan dijalankan pada salinan di memori.
- **Perlu dilengkapi tim:** prosedur pembuatan 277 baris `is_synthetic = 1` belum terdokumentasi. Bila baris tersebut dibuat dengan bantuan AI generatif, tim wajib menambahkan entrinya pada tabel di atas. Setiap anggota juga wajib membaca dan memahami seluruh dokumen sebelum pengumpulan dan oral defense.
