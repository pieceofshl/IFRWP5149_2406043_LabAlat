# Metadata Artefak - Pertemuan 9

| Elemen | Keterangan |
|---|---|
| ID artefak | P09 |
| Judul | Component Diagram: dari Class dan Package ke Komponen Perangkat Lunak |
| Mata kuliah | Praktikum Analisis dan Desain Berorientasi Objek (IFRWP5149) |
| Repository | `IFRWP5149_2406043_LabAlat` |
| Pertemuan | P09 |
| NIM | 2406043 |
| Pembuat | Muhammad Luthfi Nabih |
| Versi dan tanggal | v01 / 14-12-2026 |
| Kakas | draw.io |
| Jenis/status | Component diagram / draf v01; review rekan/asisten belum dilakukan |
| Pemeriksaan | Checklist C.4; revisi R1 dan R2 dicatat di logbook P09 |

## Berkas

Setiap berkas sumber memiliki ekspor `.png` dengan nama dasar yang sama.

| Berkas sumber | Komponen | Interface | Dependency |
|---|---|---|---|
| `04_model_analisis/P09/LAB/P09_2406043_LAB_component_v01.drawio` | Antarmuka Peminjaman, Pengelola Peminjaman, Pengelola Peralatan | Layanan Peminjaman (dengan port), Layanan Peralatan | Antarmuka → Pengelola Peminjaman; Pengelola Peminjaman → Pengelola Peralatan |
| `04_model_analisis/P09/SIA/P09_2406043_SIA_component_v01.drawio` | Antarmuka Hasil Studi, Pengelola Nilai, Pengelola Mahasiswa | Layanan Nilai (dengan port), Layanan Mahasiswa | Antarmuka → Pengelola Nilai; Antarmuka → Pengelola Mahasiswa |

## Sumber

- Tabel 9.1 dan 9.2 jobsheet P09.
- Class diagram dan package P08.
- Objek antarmuka `:Sistem Peminjaman` dan `:Sistem Hasil Studi` pada sequence P07.

## Kebijakan versi

- v01 adalah draf yang disiapkan untuk pemeriksaan.
- Perubahan isi setelah review disimpan sebagai v02 tanpa menimpa v01.
