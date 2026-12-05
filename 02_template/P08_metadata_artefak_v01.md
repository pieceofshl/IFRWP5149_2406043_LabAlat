# Metadata Artefak - Pertemuan 8

| Elemen | Keterangan |
|---|---|
| ID artefak | P08 |
| Judul | Class Diagram Desain: dari Kebutuhan dan Skenario ke Model Desain |
| Mata kuliah | Praktikum Analisis dan Desain Berorientasi Objek (IFRWP5149) |
| Repository | `IFRWP5149_2406043_LabAlat` |
| Pertemuan | P08 |
| NIM | 2406043 |
| Pembuat | Muhammad Luthfi Nabih |
| Versi dan tanggal | v01 / 05-12-2026 |
| Kakas | draw.io |
| Jenis/status | Class diagram desain / draf v01; review rekan/asisten belum dilakukan |
| Pemeriksaan | Checklist C.4; temuan konsistensi R1 dan R2 dicatat di logbook P08 |

## Berkas

Setiap berkas sumber memiliki ekspor `.png` dengan nama dasar yang sama.

| Berkas sumber | Package | Class | Enumeration | Relasi |
|---|---|---|---|---|
| `04_model_analisis/P08/LAB/P08_2406043_LAB_class_v01.drawio` | `LabAlat` | `Peralatan`, `Peminjaman`, `Pengembalian` | `StatusPeminjaman`, `KondisiPeralatan` | association `Peminjaman`-`Peralatan` (`0..*`-`1`); composition `Peminjaman`-`Pengembalian` (`1`-`0..1`) |
| `04_model_analisis/P08/SIA/P08_2406043_SIA_class_v01.drawio` | `Akademik` | `Mahasiswa`, `NilaiMataKuliah` | `StatusPublikasi` | association `NilaiMataKuliah`-`Mahasiswa` (`0..*`-`1`) |

## Sumber

- Tabel 8.4 sampai 8.7 jobsheet P08.
- Tabel 5.1 (LAB-UC03) dan Tabel 5.16 sampai 5.21 (SIA) jobsheet P05.
- Sequence diagram P07 untuk nama method.

## Kebijakan versi

- v01 adalah draf yang disiapkan untuk pemeriksaan.
- Perubahan isi setelah review disimpan sebagai v02 tanpa menimpa v01.
