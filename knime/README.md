# Workflow KNIME M4

- **Berkas yang dikumpulkan:** `Kerasss_EDA_M4.knwf` (KNIME Analytics Platform 5.12.1).
- **Folder pendamping:** `Kerasss_EDA_M4/` adalah isi workflow yang sama, dibuka apa adanya, lengkap dengan data masukan dan 11 tabel hasil eksekusi terakhir.

## Cara membuka dan menjalankan

1. Buka KNIME Analytics Platform 5.12.1.
2. **File → Import KNIME Workflow**, pilih `Kerasss_EDA_M4.knwf` (atau tarik berkasnya ke jendela KNIME).
3. Klik **Execute All**. Workflow berjalan tanpa galat dan menulis hasilnya ke `data/hasil_knime/` di dalam workflow (11 berkas CSV).
4. Untuk menguji dari nol: **Reset All** lalu **Execute All**.

Workflow yang diserahkan menyimpan hasil eksekusi terakhir, jadi tabel dapat dibaca langsung tanpa menjalankan ulang.

## Isi workflow

| Metanode | Node | Fungsi |
|----------|------|--------|
| Persiapan Data (#1) | 3 | CSV Reader (data bersih) → Math Formula (`log10_price`) → Rule Engine (`kelompok_harga`) |
| Statistik Deskriptif (#2) | 10 | Statistics (median ikut) + GroupBy per `brand`, `weight`, `processor_brand`, `kelompok_harga` → CSV 01–05 |
| Korelasi (#3) | 25 | Pearson (2 node Linear Correlation), Spearman (4 cabang Rank Correlation + 2 Rule-based Row Filter + 3 Concatenate), Cramér's V (Linear Correlation), matriks Spearman (Column Renamer, Column Filter, Table Creator, Pivot) → CSV 06–11 |
| Visualisasi (#4) | 8 | Histogram (2), Scatter Plot (2), Box Plot, Bar Chart, Heatmap, Sorter |

## Keluaran (`data/hasil_knime/`)

| Berkas | Isi |
|--------|-----|
| `01_statistik_deskriptif.csv` | Statistics 12 kolom numerik |
| `02_harga_per_merek.csv` | Mean, Median, Count `Price` per `brand` |
| `03_harga_per_segmen.csv` | per `weight` |
| `04_harga_per_processor_brand.csv` | per `processor_brand` |
| `05_harga_per_kelompok_harga.csv` | per `kelompok_harga` |
| `06_korelasi_pearson_pasangan.csv` | 45 pasangan Pearson (r, p, df) |
| `07_korelasi_pearson_matriks.csv` | Matriks Pearson 10×10 |
| `08_korelasi_spearman_pasangan.csv` | 45 pasangan Spearman (pairwise) |
| `09_korelasi_spearman_matriks.csv` | Matriks Spearman 10×10 |
| `10_korelasi_kategorikal_pasangan.csv` | 45 pasangan Cramér's V |
| `11_korelasi_kategorikal_matriks.csv` | Matriks Cramér's V 10×10 |

## Catatan

- Semua path node relatif terhadap workflow (`knime.workflow.data`), tidak ada path absolut, sehingga workflow dapat dipindahkan ke komputer lain.
- Data masukan `data/laptopPrice_1100_bersih.csv` di folder workflow adalah salinan byte-identik `data/processed/laptopPrice_1100_bersih.csv` di repositori (SHA-256 `ee8a7cf540371b68168b076a3d4a6beff1755385d943282319c38563e0170320`).
- Perbandingan angka dengan Python ada di [`../reports/Catatan_Perbandingan_Python_vs_KNIME_M4.pdf`](../reports/Catatan_Perbandingan_Python_vs_KNIME_M4.pdf).
