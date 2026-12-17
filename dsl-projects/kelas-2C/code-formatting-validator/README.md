# Code Formatting Validator DSL

## 1. Deskripsi Proyek

Code Formatting Validator DSL adalah proyek pembuatan bahasa khusus (Domain-Specific Language) yang digunakan untuk menentukan aturan pemeriksaan format penulisan kode Python.

Melalui DSL ini, pengguna dapat menentukan aturan formatting yang ingin diterapkan. Program nantinya akan membaca konfigurasi tersebut dan memeriksa apakah source code Python sudah sesuai dengan aturan yang ditentukan.

## 2. Tujuan Proyek

Proyek ini bertujuan untuk:
- Membuat DSL sederhana untuk mengatur aturan formatting kode Python.
- Membuat grammar untuk mengenali sintaks DSL.
- Mengembangkan program yang dapat membaca konfigurasi DSL dan memvalidasi source code Python.

## 3. Referensi Standar

Rancangan awal menggunakan PEP 8 sebagai acuan gaya penulisan kode Python.

## 4. Aturan Formatting yang Dipilih

Ruang lingkup awal pemeriksaan terdiri dari:

1. **Indentation:** penggunaan 4 spasi untuk indentasi.
2. **Maximum Line Length:** panjang baris maksimal 79 karakter.
3. **Trailing Whitespace:** melarang spasi atau whitespace di akhir baris.

## 5. Teknologi yang Digunakan

- Python: bahasa pemrograman untuk implementasi validator.
- Lark: parser untuk membaca konfigurasi DSL.
- Tree-sitter: parser untuk membaca struktur sintaks source code Python.

## 6. Status Pengerjaan

Saat ini proyek berada pada tahap perancangan awal, meliputi penentuan referensi standar, aturan formatting, desain sintaks DSL, dan grammar.

## 7. Rencana Pengembangan

Tahap selanjutnya adalah menguji grammar DSL, mengembangkan proses validasi, mengintegrasikan Tree-sitter, serta membuat test cases untuk menguji hasil pemeriksaan.