# Laporan Singkat Pertemuan 10

**Mata kuliah:** Praktikum Analisis dan Desain Berorientasi Objek
**NIM:** 2406043
**Status:** draf v01; review rekan/asisten belum dilakukan.
**Berkas:** setiap diagram memiliki sumber `.drawio` dan ekspor `.png` dengan nama yang sama.

## Deployment diagram LAB
`04_model_analisis/P10/LAB/P10_2406043_LAB_deployment_v01.drawio`

- Tiga node: `«device» Perangkat Pengguna`, `Server Aplikasi` dengan `«executionEnvironment» Lingkungan Eksekusi Aplikasi`, dan `Server Basis Data` (contoh keputusan desain).
- Artifact `Antarmuka Peminjaman`, `Layanan Peminjaman`, dan `Layanan Peralatan`, masing-masing dengan `«manifest»` ke komponen P09 dan `«deploy»` ke node penampungnya.
- Artifact `Basis Data LabAlat` ditandai contoh keputusan desain dan tidak memanifestasikan komponen.
- Dua communication path berlabel `jalur komunikasi`.

## Deployment diagram SIA
`04_model_analisis/P10/SIA/P10_2406043_SIA_deployment_v01.drawio`

- Dua node: `«device» Perangkat Pengguna` dan `Server Aplikasi` dengan execution environment.
- Artifact `Antarmuka Hasil Studi`, `Layanan Nilai`, dan `Layanan Mahasiswa` dengan `«manifest»` dan `«deploy»`.
- Satu communication path. Node basis data tidak digambar karena tidak ada komponen penyimpanan pada P09.
- KHS dan Kalender Akademik tidak digambar.

## Yang belum selesai
- Perbandingan dengan berkas pembanding belum dilakukan karena Lampiran tidak tersedia.
- Review rekan/asisten belum dilakukan.
