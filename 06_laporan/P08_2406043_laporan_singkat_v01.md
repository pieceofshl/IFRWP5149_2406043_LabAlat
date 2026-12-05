# Laporan Singkat Pertemuan 8

**Mata kuliah:** Praktikum Analisis dan Desain Berorientasi Objek
**NIM:** 2406043
**Status:** draf v01; review rekan/asisten belum dilakukan.
**Berkas:** setiap diagram memiliki sumber `.drawio` dan ekspor `.png` dengan nama yang sama.

## Class diagram LAB
`04_model_analisis/P08/LAB/P08_2406043_LAB_class_v01.drawio`

- Package `LabAlat` berisi `Peralatan` (3 atribut, 5 method), `Peminjaman` (2 atribut, 2 method, 1 aturan), dan `Pengembalian` (2 atribut, 1 method), serta enumeration `StatusPeminjaman` (4 nilai) dan `KondisiPeralatan` (3 nilai).
- Association `Peminjaman` ke `Peralatan` (`0..*` ke `1`) dan composition `Peminjaman` ke `Pengembalian` (`1` ke `0..1`), masing-masing dengan catatan alasan.
- Tidak ada aggregation dan generalization; alasannya tertulis pada diagram dan logbook.

## Class diagram SIA
`04_model_analisis/P08/SIA/P08_2406043_SIA_class_v01.drawio`

- Package `Akademik` berisi `Mahasiswa` dan `NilaiMataKuliah`, serta enumeration `StatusPublikasi` (2 nilai).
- Association `NilaiMataKuliah` ke `Mahasiswa` (`0..*` ke `1`) dengan alasan tertulis.
- KHS tidak digambar sebagai class; Kalender Akademik tetap keputusan terbuka.

## Yang belum selesai
- Dua temuan konsistensi dengan P07 (nama `NilaiMataKuliah` dan status `Disetujui`) dicatat sebagai keputusan di logbook.
- Review rekan/asisten belum dilakukan.
