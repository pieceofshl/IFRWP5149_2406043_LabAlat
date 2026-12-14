# Laporan Singkat Pertemuan 9

**Mata kuliah:** Praktikum Analisis dan Desain Berorientasi Objek
**NIM:** 2406043
**Status:** draf v01; review rekan/asisten belum dilakukan.
**Berkas:** setiap diagram memiliki sumber `.drawio` dan ekspor `.png` dengan nama yang sama.

## Component diagram LAB
`04_model_analisis/P09/LAB/P09_2406043_LAB_component_v01.drawio`

- Tiga komponen: Antarmuka Peminjaman (dari `:Sistem Peminjaman`), Pengelola Peminjaman (`Peminjaman`, `Pengembalian`), dan Pengelola Peralatan (`Peralatan`).
- Layanan Peminjaman: `ajukan()`, `prosesKeputusan()`, `catatPengembalian()`, melalui port pada Pengelola Peminjaman.
- Layanan Peralatan: `tambah()`, `ubah()`, `hapus()`, `periksaKetersediaan()`, `periksaKondisi()`.
- Dua assembly connector dan dua dependency dari pemakai ke penyedia.

## Component diagram SIA
`04_model_analisis/P09/SIA/P09_2406043_SIA_component_v01.drawio`

- Tiga komponen: Antarmuka Hasil Studi (dari `:Sistem Hasil Studi`), Pengelola Nilai (`NilaiMataKuliah`), dan Pengelola Mahasiswa (`Mahasiswa`).
- Layanan Nilai: `inputNilai(nilai: int)`, `publikasikan()`, melalui port pada Pengelola Nilai.
- Layanan Mahasiswa: `tambah()`, `ubah()`, `hapus()`.
- KHS dan Kalender Akademik tidak digambar sebagai komponen.

## Yang belum selesai
- Perbandingan dengan berkas pembanding belum dilakukan karena Lampiran tidak tersedia.
- Review rekan/asisten belum dilakukan.
