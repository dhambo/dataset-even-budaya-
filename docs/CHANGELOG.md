# CHANGELOG Dataset Event Budaya Bali

Format mengikuti Keep a Changelog; versi mengikuti Semantic Versioning (MAJOR.MINOR.PATCH).

## [1.0.1] - 2026-12-24
### Diperbaiki (Skenario PATCH)
- Menyeragamkan nilai kolom `jenis_tiket` (VIP, Reguler, Pelajar) dan `asal_pengunjung` (Domestik, Mancanegara) tanpa mengubah struktur skema kolom.

## [1.0.0] - 2026-12-24
### Ditambahkan
- Rilis awal dataset: 150 record, 10 kolom.
- Dokumentasi lengkap (`data_dictionary.csv`, `metadata.json`, `peta_nama_kolom.json`).

## [Belum Dirilis]
### Rencana Perubahan
- **Skenario MINOR (1.1.0):** Menambahkan kolom turunan `total_pendapatan` (`jumlah_tiket * harga_satuan`) atau menambah record transaksi bulan Desember 2026.
- **Skenario MAJOR (2.0.0):** Menghapus kolom `komentar` atau mengubah nama kolom `harga_satuan` menjadi `harga_tiket_idr` (perubahan skema tidak kompatibel).
