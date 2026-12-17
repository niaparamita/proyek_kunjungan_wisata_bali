[README.md](https://github.com/user-attachments/files/36506486/README.md)# Proyek Kunjungan Wisata Bali — dari Data Mentah sampai Dataset Final dan Dokumen JSON

Tugas praktikum **BIFP-243 Akuisisi dan Manajemen Data** · Program Studi Informatika, INSTIKI

| | |
|---|---|
| **Nama** | NI MADE NIA PARAMITA |
| **NIM** | 2501010376 |

> Seluruh data dalam proyek ini adalah **data contoh fiktif** untuk praktikum (tidak memuat data pribadi).

## Deskripsi

Proyek ini menelusuri perjalanan data kunjungan wisata Bali dari berkas mentah sampai siap dipakai, dalam lima tahap yang dikerjakan berurutan lewat notebook Jupyter:

1. **Cleaning**: membersihkan data transaksi yang kotor.
2. **Transformasi**: membuat kolom turunan dan bentuk tabel wide/long.
3. **Dataset final**: memberi versi, data dictionary, metadata, dan changelog.
4. **SQLite**: memuat dataset ke basis data relasional dengan constraint.
5. **NoSQL/JSON** (Pertemuan 12): menyimpan data semi-terstruktur sebagai dokumen JSON dan menggabungkannya dengan SQL (arsitektur hibrida).

## Struktur direktori

```
proyek_kunjungan_wisata_bali/
├── data/
│   ├── raw/        data mentah, READ-ONLY
│   │               transaksi_wisata_raw_2026-12-11.csv (+ .provenance.json)
│   │               destinasi.json, destinasi_contoh.xml (+ .provenance.json)
│   │               event_budaya_latihan.csv
│   ├── interim/    transaksi_bersih.csv
│   │               destinasi_kerja.json, destinasi_ref.json, ulasan_ref.json
│   ├── processed/  transaksi_transformed.csv / .parquet
│   │               kunjungan_destinasi_wide.csv, kunjungan_destinasi_long.csv
│   └── final/      dataset_kunjungan_wisata_v1.0.0.csv, v1.0.1.csv
│                   kunjungan_wisata.db
├── docs/           cleaning_log.csv, data_dictionary.csv, metadata.json,
│                   CHANGELOG.md, catatan_transformasi.json, mapping_kategori.json,
│                   scaler_params.json, peta_nama_kolom.json,
│                   hasil_uji_constraint.csv, ringkasan_rating_destinasi.csv,
│                   ringkasan_hibrida.csv, erd_contoh.png
├── src/            01_skema.sql, 02_muat_data.sql,
│                   03_uji_constraint.sql, 04_query_analitik.sql
├── notebooks/      08_cleaning → 09_transformasi → 10_dataset_final
│                   → 11_sqlite → 12_nosql_json
├── reports/
│   └── figures/
├── logs/           pipeline_2026-12-11.log
└── README.md
```

## Urutan menjalankan

Notebook harus dijalankan **berurutan**, karena keluaran satu notebook menjadi masukan notebook berikutnya.

| No | Notebook | Masukan | Keluaran utama |
|---|---|---|---|
| 1 | `08_cleaning.ipynb` | `data/raw/transaksi_wisata_raw_2026-12-11.csv` | `data/interim/transaksi_bersih.csv` (60 baris), `docs/cleaning_log.csv` |
| 2 | `09_transformasi.ipynb` | `data/interim/transaksi_bersih.csv` | `data/processed/transaksi_transformed.csv` (26 kolom), data wide/long, `docs/mapping_kategori.json`, `docs/scaler_params.json` |
| 3 | `10_dataset_final.ipynb` | `data/processed/transaksi_transformed.csv` | `data/final/dataset_kunjungan_wisata_v1.0.0.csv` dan `v1.0.1.csv`, `docs/data_dictionary.csv`, `docs/metadata.json`, `docs/CHANGELOG.md` |
| 4 | `11_sqlite.ipynb` | `data/final/dataset_kunjungan_wisata_v1.0.1.csv` | `data/final/kunjungan_wisata.db`, `docs/hasil_uji_constraint.csv` |
| 5 | `12_nosql_json.ipynb` | `data/raw/destinasi.json`, `data/raw/destinasi_contoh.xml`, `data/final/kunjungan_wisata.db` | `data/interim/destinasi_ref.json`, `ulasan_ref.json`, `destinasi_kerja.json`, `docs/ringkasan_rating_destinasi.csv`, `docs/ringkasan_hibrida.csv` |

## Ringkasan Pertemuan 12: NoSQL dan dokumen JSON

Notebook `12_nosql_json.ipynb` mengerjakan:

- **Matriks keputusan SQL vs NoSQL** berdasarkan pola akses data: transaksi harian dan laporan pendapatan cocok di SQL, sedangkan profil destinasi dan ulasan cocok di dokumen JSON.
- **Embedding vs referencing**: ulasan disimpan di dalam dokumen destinasi (embedding), lalu dibandingkan dengan versi terpisah yang merujuk `id_destinasi` (referencing).
- **CRUD** pada koleksi dokumen. Semua perubahan dikerjakan pada salinan, sehingga `data/raw/destinasi.json` tidak berubah (dibuktikan dengan checksum SHA-256).
- **Agregasi** dengan `pd.json_normalize` (padanan `$unwind` di MongoDB): rating per destinasi, rating per kategori dan bulan, tag foto terbanyak, dan padanan `$lookup`.
- **Validasi dokumen**: field wajib, kategori yang sah, rentang rating 1-5, dan `_id` unik.
- **Konversi XML ke JSON**, termasuk pengubahan tipe data.
- **Arsitektur hibrida**: transaksi dari SQLite digabung dengan rating dari dokumen JSON lewat kunci `id_destinasi` = `_id`. Alternatifnya, dokumen JSON disimpan dalam kolom SQLite dan di-query dengan fungsi JSON1.

## Menjalankan di Google Colab + Google Drive

1. Unggah folder proyek ke Google Drive, misalnya ke `My Drive/DAM_Data/proyek_kunjungan_wisata_bali`.
2. Buka notebook dari folder `notebooks/` dengan **Open with → Google Colaboratory**.
3. Pada sel **Langkah 0**, sesuaikan `FOLDER_PROYEK` dengan lokasi folder di Drive, lalu jalankan dan izinkan akses Drive.
4. Jalankan sel berikutnya secara berurutan. Hasil tersimpan langsung di Drive.

Jika memakai Jupyter, Anaconda, atau VS Code, buka notebook dari folder `notebooks/`. Sel Langkah 0 tidak berpengaruh di luar Colab.

**Kebutuhan:** Python 3, `pandas`, `numpy`, dan `pyarrow` (untuk berkas parquet). Modul `sqlite3`, `json`, dan `xml.etree` sudah bawaan Python.

## Aturan proyek

- `data/raw/` **tidak boleh diedit atau ditimpa**. Checksum di berkas provenance dipakai untuk membuktikannya.
- Tidak ada API key atau password di dalam notebook.
- Penamaan berkas: huruf kecil dengan garis bawah, tanggal `YYYY-MM-DD` untuk data mentah, dan nomor versi `vX.Y.Z` untuk dataset final.
- Dataset final memakai Semantic Versioning. Riwayat perubahan ada di `docs/CHANGELOG.md`.

## Dataset final

| Atribut | Nilai |
|---|---|
| Versi terbaru | 1.0.1 |
| Jumlah record | 60 |
| Jumlah kolom | 26 |
| Periode | 2026-01-01 s.d. 2026-03-01 |
| Format | CSV (dan SQLite `.db`) |
| Lisensi dataset | CC BY-NC 4.0 |
| Berisi data pribadi | Tidak (data fiktif) |

**Batasan:** data hanya mencakup Januari-Maret 2026, sehingga tidak dapat dipakai untuk menyimpulkan pola musiman tahunan.

**Cara sitasi:** NI MADE NIA PARAMITA (2026). *Dataset Kunjungan Wisata Praktikum BIFP-243*, versi 1.0.1. INSTIKI.
