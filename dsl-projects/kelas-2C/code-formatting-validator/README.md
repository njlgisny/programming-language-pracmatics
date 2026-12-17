# Code Formatting Validator DSL

## 1. Identitas Proyek

- **Nama DSL:** Code Formatting Validator DSL
- **Nama Kelompok:** (Diisi nama kelompok)
- **Anggota Kelompok:** 
  1. Najla Gianneta
  2. Nida Atqiya
- **Kelas:** 2C
- **Topik DSL:** Validasi formatting source code Python.

## 2. Latar Belakang dan Tujuan

Penulisan kode program perlu memperhatikan konsistensi format agar kode lebih mudah dibaca dan dipahami. Dalam Python, terdapat panduan penulisan kode yang dikenal sebagai PEP 8 (*Style Guide for Python Code*).

Proyek ini dirancang untuk mengembangkan Domain-Specific Language (DSL) yang memungkinkan pengguna menentukan aturan formatting kode Python melalui konfigurasi khusus. Konfigurasi tersebut nantinya akan dibaca oleh program dan digunakan untuk memeriksa kesesuaian source code berdasarkan aturan yang telah ditentukan.

**Tujuan proyek:**

- Merancang DSL untuk mengatur aturan formatting kode Python.
- Membuat grammar untuk mengenali konfigurasi DSL.
- Mengembangkan validator untuk memeriksa source code berdasarkan aturan yang ditentukan.

## 3. Praktik atau Standar Acuan

- **Nama standar/praktik:** PEP 8 (Style Guide for Python Code).
- **Sumber referensi:** [PEP 8 – Style Guide for Python Code](https://peps.python.org/pep-0008/)
- **Ketentuan yang digunakan:**
  1. Indentation menggunakan 4 spasi untuk setiap tingkat indentasi.
  2. Panjang baris kode maksimal (Maximum line length) 79 karakter.
  3. Trailing whitespace tidak diperbolehkan.
- **Alasan pemilihan acuan:** PEP 8 merupakan panduan gaya penulisan kode Python yang relevan dengan tujuan proyek, yaitu membantu menjaga konsistensi formatting source code.

## 4. Rancangan DSL

DSL ini dirancang untuk digunakan oleh pengguna yang ingin menentukan aturan formatting pada source code Python.

**Karakteristik DSL:**
- Memiliki sintaks khusus untuk mendefinisikan aturan formatting.
- Memungkinkan pengguna menentukan aturan indentasi, batas panjang baris, dan penggunaan whitespace di akhir baris.
- Menggunakan PEP 8 sebagai acuan aturan formatting.

**Pengguna DSL:**
- Programmer Python.
- Mahasiswa yang sedang mempelajari pemrograman.
- Pengembang perangkat lunak yang ingin menjaga konsistensi format kode.

**Ruang lingkup DSL:**

1. Indentation.
2. Maximum Line Length.
3. Trailing Whitespace.

**Contoh rancangan sintaks:**

```
start: "format" LANGUAGE "{" rule+ "}"
 
?rule: indentation_rule
     | max_line_rule
     | trailing_rule
 
indentation_rule: "indentation" ":" "spaces" INT
 
max_line_rule: "max_line_length" ":" INT
 
trailing_rule: "trailing_whitespace" ":" BOOL
 
LANGUAGE: "python"
 
BOOL: "true" | "false"
 
%import common.INT
%import common.WS
%ignore WS
```

Konfigurasi tersebut merupakan contoh rancangan awal yang memungkinkan pengguna menentukan aturan formatting source code Python.

## 5. Grammar DSL

Bagian ini berisi grammar DSL menggunakan format Lark untuk menentukan struktur dan aturan sintaks konfigurasi DSL.

Grammar digunakan oleh parser untuk mengenali deklarasi bahasa pemrograman dan aturan formatting yang ditentukan oleh pengguna.

Pada tahap awal, grammar telah dibuat menggunakan Lark dan berhasil diuji untuk mem-parsing konfigurasi dengan deklarasi bahasa Python serta menolak deklarasi bahasa yang tidak sesuai.

Status: Grammar awal telah diimplementasikan dan berhasil diuji menggunakan parser Lark.

## 6. Rules dan Semantic Analysis

Bagian ini menjelaskan aturan validasi formatting serta pemeriksaan semantik pada konfigurasi DSL.

**Aturan validasi formatting:**

| No. | Aturan | Ketentuan |
|---|---|---|
| 1 | Indentation | Menggunakan 4 spasi untuk indentasi. |
| 2 | Maximum Line Length | Panjang baris maksimal 79 karakter. |
| 3 | Trailing Whitespace | Tidak diperbolehkan terdapat whitespace di akhir baris. |

**Semantic Analysis**

Pemeriksaan semantik pada konfigurasi DSL dirancang untuk memastikan bahwa aturan yang dituliskan memiliki nilai dan struktur yang sesuai.

Pemeriksaan yang direncanakan meliputi:
- Memeriksa nilai dari setiap aturan formatting.
- Memastikan tidak terdapat deklarasi aturan yang berulang.
- Memastikan aturan yang wajib tersedia sudah didefinisikan.
- Memeriksa kesesuaian nilai konfigurasi dengan ketentuan yang ditetapkan.

**Status:** Rancangan awal.

## 7. Implementasi

Implementasi direncanakan menggunakan:

- **Python:** Bahasa pemrograman untuk menjalankan proses validasi.
- **Lark:** Parser untuk membaca dan memproses konfigurasi DSL.
- **Tree-sitter Python:** Digunakan untuk membaca dan menganalisis struktur sintaks source code Python.

Secara umum, proses implementasi meliputi:
1. Membuat grammar DSL menggunakan Lark.
2. Membaca dan memproses konfigurasi DSL.
3. Melakukan semantic analysis terhadap konfigurasi.
4. Membaca struktur sintaks source code Python menggunakan Tree-sitter.
5. Menerapkan aturan formatting terhadap source code.
6. Menampilkan hasil validasi beserta informasi pelanggaran yang ditemukan.

**Status:** Implementasi awal menggunakan Python dan Lark telah berhasil dilakukan untuk membaca dan mem-parsing konfigurasi DSL. Validator formatting belum selesai diimplementasikan.

## 8. Pengujian

Pengujian akan menggunakan konfigurasi DSL dan source code Python dengan kondisi valid maupun tidak valid.

Pengujian mencakup dua jenis test case:

- **Test Case Valid:** Konfigurasi dan source code Python yang sudah sesuai dengan aturan formatting.
- **Test Case Invalid:** Konfigurasi atau source code Python yang memiliki pelanggaran terhadap aturan formatting.

Pada tahap awal, pengujian parser dilakukan menggunakan dua konfigurasi, yaitu konfigurasi dengan deklarasi bahasa Python dan konfigurasi dengan deklarasi bahasa Java.

Hasil pengujian awal menunjukkan bahwa konfigurasi Python berhasil diparsing, sedangkan konfigurasi Java ditolak karena tidak sesuai dengan grammar yang telah ditentukan.

**Status:** Rancangan test cases telah dibuat dan pengujian awal parser berhasil dilakukan. Pengujian semantic analysis dan formatting source code masih dalam tahap pengembangan.

## 9. Kesimpulan

Proyek ini dirancang untuk menghasilkan DSL yang dapat digunakan dalam pengaturan dan pemeriksaan formatting source code Python berdasarkan standar PEP 8.

Melalui penggunaan Python dan Lark, konfigurasi DSL dapat dirancang dan diproses menggunakan parser. Pada tahap awal, grammar telah berhasil diuji untuk mengenali konfigurasi dengan deklarasi bahasa Python dan menolak deklarasi bahasa yang tidak sesuai.

Keterbatasan awal DSL terletak pada ruang lingkup aturan formatting yang diterapkan, yaitu indentation, maximum line length, dan trailing whitespace. Pengembangan selanjutnya mencakup semantic analysis, implementasi validator, serta pengujian source code Python.

## 10. Referensi

1. Python Software Foundation. *PEP 8 – Style Guide for Python Code*. [https://peps.python.org/pep-0008/](https://peps.python.org/pep-0008/)