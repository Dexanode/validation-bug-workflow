---
name: Paket laporan bug bounty
description: Menyaring temuan audit kode white-box dengan Proof Ladder,
  7-Question Gate, dan Control-test lalu mengemasnya menjadi Evidence Pack siap
  kirim (report.md, control.txt, verification.md, patch defensif .patch, dan
  draf email teks polos < 600 kata). Gunakan saat temuan audit kode siap
  diverifikasi akhir dan dilaporkan ke tim keamanan atau program bug bounty.
---

# Prosedur Menyiapkan Paket Laporan Bug Bounty

## 1. Verifikasi dan Saring Temuan
1. Telusuri kode sumber target dan kode dependensi/SDK versi yang terpin untuk memastikan akar masalah benar-benar terjadi di runtime.
2. Saring setiap temuan menggunakan **Proof Ladder**, **7-Question Gate**, dan **Control-test** (perbandingan perilaku normal vs menyimpang) sebelum mengemas laporan:
   - **Aturan:** Gabungkan temuan yang berbagi akar masalah, modul, atau *threat model* yang sama menjadi satu laporan agar tidak ditolak sebagai duplikat.
   - **Aturan:** Cabut atau turunkan tingkat keparahan temuan yang merupakan *false positive*, *by-design*, keterbatasan terdokumentasi eksplisit, atau *hardening* ringan tanpa dampak nyata, karena menurunkan kredibilitas laporan.
   - **Aturan:** Jangan melakukan probing *live* ke infrastruktur produksi; gunakan verifikasi lokal berbasis tinjauan kode dan unit test/mock in-process agar tetap aman dan sesuai aturan program.
3. Jalankan unit test lokal ringan pada paket terdampak untuk mengonfirmasi perilaku saat ini.
   - **Aturan:** Untuk kode reproduksi exploit, PoC crash, atau build/tes berat, jangan jalankan langsung di mesin lokal yang terbatas; buatkan panduan eksekusinya di `verification.md` agar pengguna dapat menjalankannya sendiri di server miliknya.

## 2. Buat Patch Perbaikan Defensif dan Unit Test Regresi (`.patch`)
1. Terapkan perbaikan defensif yang terfokus pada satu temuan di kloning repositori lokal.
2. Tambahkan unit test regresi menggunakan input fiktif yang aman (mis. domain `.invalid`) atau mock handler in-process untuk membuktikan input berbahaya ditolak dan fungsionalitas normal tetap berjalan.
3. Jalankan unit test pada paket yang diubah beserta paket induk/integrasi ringan (mis. `go test -short ./...` atau perintah uji standar proyek) hingga semua tes lama dan baru lulus; jika build terlalu berat untuk mesin lokal, pastikan patch bersih dengan `git apply --check` dan catat perintah ujinya di `verification.md`.
4. Ekspor perubahan menjadi file `.patch` terpisah (mis. via `git diff` khusus file terkait).
   - **Aturan:** Pisahkan satu file `.patch` per temuan agar tim keamanan dapat meninjau dan menerapkan perbaikan secara independen tanpa konflik dengan temuan lain.

## 3. Susun Evidence Pack (`report.md`, `control.txt`, `verification.md`)
1. Buat folder Evidence Pack terpisah untuk setiap temuan valid berisi:
   - `report.md`: Ringkasan temuan dengan dampak nyata di kalimat pertama, ruang lingkup verifikasi lokal, lokasi kode terdampak (path file dan rentang baris) serta rantai akar masalah termasuk perilaku SDK jika relevan, dampak keamanan beserta batasan/prasyaratnya secara jujur, bukti verifikasi lokal, dan rekomendasi remediasi konkret.
   - `control.txt`: Hasil *Control-test* yang membandingkan perilaku normal terhadap perilaku menyimpang untuk mematahkan potensi penolakan *by-design*.
   - `verification.md`: Panduan eksekusi langkah demi langkah untuk menjalankan reproduksi exploit, PoC crash, penerapan `.patch`, atau build/unit test berat (mis. `go test`, `cargo test`, `forge test`) di server milik pengguna.

## 4. Siapkan Draf Email Teks Polos (`.txt`)
1. Buat file draf email dalam format teks polos (`.txt`) yang ringkas (**kurang dari 600 kata**) merangkum laporan dan merujuk pada lampiran Evidence Pack (`.md`, `.patch`, dan file pendukung).
   - **Aturan:** Hapus seluruh simbol Markdown (`#`, `**`, `` ` ``, tabel pipa) dan gunakan judul bagian huruf kapital (seperti `SUMMARY`, `AFFECTED CODE & ROOT CAUSE`, `SECURITY IMPACT`, `RECOMMENDED REMEDIATION`) serta daftar bernomor/tanda hubung biasa agar rapi saat disalin ke klien email.
   - **Aturan:** Jangan masukkan baris `To:` atau `Subject:` ke dalam teks badan email yang siap salin agar tidak ikut ter-paste ke bagian atas isi email.
2. Sesuaikan metadata pengiriman (alamat tujuan, larangan CC, format subjek, dan syarat enrollment akun uji) dengan aturan program bug bounty target.

# Format Hasil yang Diharapkan Pengguna
- Sediakan satu folder **Evidence Pack** per temuan valid yang berisi:
  1. `report.md` (laporan teknis lengkap).
  2. `control.txt` (*Control-test* anti *by-design*).
  3. `verification.md` (panduan eksekusi reproduksi/PoC/build berat untuk dijalankan pengguna di servernya).
  4. Patch perbaikan defensif + unit test regresi (`.patch`).
  5. Draf email teks polos ringkas `< 600 kata` (`.txt`).
- Tampilkan ringkasan terstruktur berisi:
  - Hasil penyaringan (temuan yang lolos, digabung, diturunkan, atau dicabut) beserta level bukti (mis. verifikasi kode vs eksekusi unit test).
  - Tabel ringkasan isi file Evidence Pack dan hasil eksekusi unit test lokal (status lulus dan cakupan tes).
  - Metadata pengiriman terpisah (`To`, `Subject`, daftar lampiran) serta checklist singkat sebelum kirim.
  - Isi draf email teks polos dalam blok kode `text` disertai pengingat untuk menempel dengan *paste plain text* (`Cmd+Shift+V` / mode teks polos) agar teks *wrap* rapi di klien email.
  - Bagian singkat yang menjelaskan apa yang sudah terverifikasi dan apa yang perlu dijalankan pengguna di servernya.

# Cara Memeriksa Hasil
- Pastikan setiap temuan sudah disaring dengan Proof Ladder, 7-Question Gate, dan memiliki `control.txt`, serta temuan satu akar sudah digabung.
- Pastikan unit test lokal yang dijalankan berstatus **PASS** dan file `.patch` bersih (lolos `git apply --check`) serta hanya mencakup satu temuan.
- Pastikan reproduksi exploit, PoC crash, atau tes berat sudah terdokumentasi lengkap di `verification.md`.
- Pastikan file `.txt` di bawah 600 kata, tidak mengandung simbol Markdown, dan bebas header `To:`/`Subject:` di badan email.
- Pastikan tidak ada kredensial, rahasia, atau data pribadi sensitif yang terbawa di seluruh isi Evidence Pack.
