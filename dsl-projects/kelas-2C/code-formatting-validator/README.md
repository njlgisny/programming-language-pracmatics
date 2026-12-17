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

```plaintext
format python {
    indentation: spaces 4
    max_line_length: 79
    trailing_whitespace: false
}
```

Konfigurasi tersebut merupakan contoh rancangan awal yang memungkinkan pengguna menentukan aturan formatting source code Python.

## 5. Grammar DSL

Bagian ini berisi grammar DSL menggunakan format Lark untuk menentukan struktur dan aturan sintaks konfigurasi DSL.

Grammar akan digunakan oleh parser untuk mengenali deklarasi bahasa pemrograman dan aturan formatting yang ditentukan oleh pengguna.

**Status:** Draft grammar akan disusun dan diuji pada tahap perancangan.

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

**Status:** Belum memasuki implementasi validator final.

## 8. Pengujian

Pengujian akan menggunakan konfigurasi DSL dan source code Python dengan kondisi valid maupun tidak valid.

Pengujian mencakup dua jenis test case:

- **Test Case Valid:** Konfigurasi dan source code Python yang sudah sesuai dengan aturan formatting.
- **Test Case Invalid:** Konfigurasi atau source code Python yang memiliki pelanggaran terhadap aturan formatting.

Hasil pengujian nantinya akan mencakup konfigurasi DSL, source code yang diuji, hasil validasi, dan keterangan kesalahan yang ditemukan.

**Status:** Test cases dan hasil pengujian akan disusun setelah implementasi awal tersedia.

## 9. Kesimpulan

Proyek ini dirancang untuk menghasilkan DSL yang dapat digunakan dalam pengaturan dan pemeriksaan formatting source code Python berdasarkan standar PEP 8.

Melalui penggunaan Python, Lark, dan Tree-sitter, proyek ini diharapkan dapat membantu pengguna menentukan aturan formatting melalui konfigurasi khusus dan memeriksa kesesuaian source code berdasarkan aturan tersebut.

Pengembangan selanjutnya mencakup penyelesaian grammar, semantic analysis, implementasi validator, dan pengujian.

Keterbatasan awal DSL terletak pada ruang lingkup aturan formatting yang diterapkan, yaitu indentation, maximum line length, dan trailing whitespace. Aturan lainnya dapat dikembangkan lebih lanjut sesuai kebutuhan.

## 10. Referensi

1. Python Software Foundation. *PEP 8 – Style Guide for Python Code*. [https://peps.python.org/pep-0008/](https://peps.python.org/pep-0008/)