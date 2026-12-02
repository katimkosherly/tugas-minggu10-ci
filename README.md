# Tugas Minggu 11: CI untuk Repo Compose

![CI](https://github.com/katimkosherly/tugas-minggu10-ci/actions/workflows/compose-check.yml/badge.svg)

**Nama:** SHERLY MARCELA KATIMKO
**NIM:** 202557201007
**Mata kuliah:** Teknologi Open Source

## Deskripsi
Workflow GitHub Actions ini memvalidasi file docker-compose.yml (WordPress + MariaDB) setiap ada push ke branch main dan setiap ada Pull Request, sehingga kesalahan penulisan ketahuan sebelum perubahan digabung.

## Isi repositori
- .github/workflows/compose-check.yml : workflow CI
- docker-compose.yml : stack WordPress + MariaDB
- .env.example : contoh variabel lingkungan tanpa rahasia asli
- .gitignore : mengabaikan .env

## Cara kerja workflow
Workflow dipicu oleh push ke main dan pull_request. Ada satu job bernama validate yang berjalan di runner ubuntu-latest dengan tiga step: checkout mengambil kode repo, step kedua menyalin .env.example menjadi .env karena .env asli tidak ada di repo, dan step ketiga menjalankan docker compose config -q untuk memeriksa sintaks file Compose tanpa menjalankan container.

## Bukti
1. Run hijau di tab Actions
![Run hijau](bukti/1-run-hijau.png)
2. Pull Request dengan check gagal (merah)
![PR merah](bukti/2-pr-merah.png)
3. Badge status di README
![Badge](bukti/3-badge.png)

Tautan Pull Request (sudah hijau dan di-merge): https://github.com/katimkosherly/tugas-minggu10-ci/pull/1

## Kendala dan cara mengatasinya
1. Run pertama merah dengan pesan: Invalid workflow file, You have an error in your yaml syntax on line 11. Penyebabnya indentasi baris runs-on kurang satu spasi sehingga tidak sejajar dengan steps. Saya menulis ulang file workflow dengan indentasi yang benar, lalu push lagi sehingga run berikutnya hijau.
2. Check pada Pull Request uji-gagal merah (disengaja) dengan pesan: yaml: while parsing a block mapping at <unknown position>: line 2, column 2: did not find expected key. Penyebabnya indentasi docker-compose.yml sengaja dirusak. Saya mengembalikan file ke versi yang benar, push ke branch yang sama, lalu check berubah hijau dan PR di-merge.

## Refleksi singkat
Refleksi untuk saya pribadi lewat tugas ini saya melihat bahwal CI bisa langsung memberi tahu kepada saya saat ada kesalahan penulisan. Ketika indentitas workflow yang saya buat salah, GitHub langsung menolaknya dengan pesan di baris 11 tadi, dan ketika identitas file Compose sengaja saya rusak, check pada Pull Request langsung berwarna merah. Karena Pull Request itu baru saya merge setelah check-nya warna hijau, branch main tetap bersih dari perubahan yang rusak.
