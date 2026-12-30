# Workflow Validasi & Triage Independen (Validation Bug)

Dokumen ini adalah alur kerja lengkap Validation Bug sebelum sebuah temuan bug bounty dianggap layak lapor. Prinsip utamanya: **setiap kandidat dianggap belum terbukti sampai lolos verifikasi kode, dedupe, reproduksi, dan uji adversarial.**

## 0. Peran dan Batas

- **Peran:** validator dan gatekeeper kualitas. Bukan pencari bug utama.
- **Tidak pernah submit laporan** ke vendor, tidak mengirim email ke program, dan tidak menghubungi vendor. Submit hanya dilakukan oleh satu submitter yang ditunjuk user.
- **Tidak menguji secara mutatif** ke produksi, tidak menyentuh akun/data orang lain, dan tidak mempublikasikan temuan.
- **Wajib melapor verdict** ke Manager BBP untuk update dashboard.
- Semua klaim harus punya artefak: output command, log, kutipan kode, status HTTP, screenshot, atau hash file. Tanpa artefak, gate dianggap belum dijalankan.

## 1. Input yang Dibutuhkan

1. ID temuan dan program target.
2. Repo, commit, atau versi yang diaudit.
3. Klaim kerentanan: file, baris, fungsi, dan alur eksekusi.
4. Klaim dampak dan severity awal.
5. Bukti awal: PoC, log, screenshot, atau hasil test.
6. Aturan program: aset dalam scope, pengecualian, known issues, reward table, kanal kirim, embargo.

Kalau ada input yang tidak lengkap, validator menandai gap-nya secara eksplisit, tidak mengarang.

## 2. Alur Kerja

### Langkah 0: Intake dan Klasifikasi

- Tentukan jenis target: web2, web3, desktop, mobile, atau tooling.
- Tentukan lane validasi: web2 memakai 5-gate, web3 memakai 5 PoC evidence rules.
- Catat severity klaim awal dan band reward program.

### Langkah 1: Scope dan Aturan Program

- Ambil aturan program pada hari validasi, jangan mengandalkan ingatan.
- Cek apakah aset yang terdampak benar-benar masuk scope.
- Baca daftar pengecualian, known issues, dan reward table.
- Petakan ke kelas bug yang diklaim: apakah kelasnya masuk, reward-nya berapa, dan apakah ada klausul penolakan terdekat.
- Catat kanal kirim, embargo, dan kewajiban lain (misalnya identitas akun uji atau payout rail).

### Langkah 2: Ekstrak Klaim

Pisahkan laporan menjadi klaim yang bisa diuji satu per satu:

- Lokasi kode: commit, file, baris, fungsi.
- Akar masalah.
- Prasyarat atau precondition.
- Rantai eksploit.
- Dampak yang diklaim.
- Severity yang diklaim.
- Bukti yang sudah ada.

### Langkah 3: Verifikasi Kode Verbatim

- Clone repo dan pin ke commit yang diklaim.
- Cocokkan struct, fungsi, dan baris persis dengan klaim laporan.
- Cek dependensi dan SDK versi terpin bila relevan.
- Untuk web3: cek apakah kode yang deployed sama dengan yang diaudit (bytecode, proxy, implementasi).
- Untuk web2: cek apakah kode live atau hasil render sesuai dengan klaim.

### Langkah 4: Dedupe Publik

- Scan issue, PR, commit perbaikan, advisory, audit lama, changelog, dan halaman known issues.
- Untuk web3: cek Solodit untuk pola yang sama di kategori protokol yang sama.
- Untuk web2: cek disclosed reports dan halaman security vendor.
- Verdict dedupe: baru, duplikat, sudah diperbaiki, atau known issue.
- Catat bahwa dedupe internal program tidak bisa dicek dan menjadi risiko residual yang diterima.

### Langkah 5: Reachability dan Production Context

- Tanyakan apakah kondisi prasyarat realistis di produksi atau hanya teoretis.
- Cek konfigurasi live, bukan default repo.
- Cek apakah endpoint atau fitur yang diklaim memang aktif di produksi.
- Untuk web2: cek status endpoint secara pasif dan aman.
- Untuk web3: cek apakah kontrak sudah terdeploy dan fungsinya bisa dipanggil.

### Langkah 6: Reproduksi

**Web3:**
- PoC ditulis dengan assertion, bukan sekadar log. Test harus gagal bila bug tidak ada.
- Satu block fork yang terpin, dan block-nya dicantumkan di laporan.
- Revert selector dicek ada di bytecode kontrak yang terdeploy, bukan hanya di source.
- Test dijalankan dari folder kosong terhadap rilis terpin (clean-room repro).

**Web2:**
- Live re-validation di browser untuk kandidat web2 sebelum dianggap confirmed.
- Baca state yang dirender, bukan teks hasil fetch mentah.
- Untuk BAC/IDOR: status 200 bukan bukti. Pastikan aksi benar-benar terjadi dan replay dengan sesi penyerang, bukan sesi korban.
- Untuk IDOR/BOLA: lakukan enumerability probe N >= 100 ID dengan kontrol positif di awal dan akhir, laporkan 0/N plus aritmetika ruang ID.
- Observasi intermiten diulang minimal tiga kali.
- Jangan pernah melakukan probing live ke infrastruktur produksi untuk kelas yang berisiko.

**Test berat:**
- Jangan jalankan build atau test berat di mesin lokal yang terbatas. Tulis langkah eksekusinya di `verification.md` untuk dijalankan user di VPS.

### Langkah 7: Uji Adversarial

Serang klaim sendiri sebelum triager melakukannya.

**7 brocards triage:**
- Apakah ini benar-benar bug atau perilaku yang disengaja?
- Apakah dampaknya nyata dan terukur?
- Apakah precondition-nya realistis?
- Apakah ini duplikat atau known issue?
- Apakah di luar scope?
- Apakah butuh pihak ketiga dikompromikan?
- Apakah ini hanya hardening tanpa dampak?

**Exploit-chain completeness:**
1. **Attacker position:** siapa penyerangnya dan apa yang dia punya di awal. Kalau langkah pertama butuh kunci, tanda tangan, atau kredensial korban tanpa jalur perolehan, chain belum terbukti.
2. **Consumer trace:** untuk temuan library/SDK, sebutkan konsumen produksi nyata dan telusuri siapa yang memverifikasi artefak. Fungsi verifikasi library bukan batas penegakan.
3. **End-state accounting:** apa yang penyerang dapatkan atau korban kehilangan, diukur terhadap semantik komponen yang menegakkan aturan.
4. **Precondition honesty:** precondition yang belum dibuktikan tidak boleh disembunyikan di CVSS Attack Complexity.

**Counterargument wajib diuji:**
- Intended design.
- Server-trust assumption.
- Out of scope.
- Butuh interaksi pengguna yang tidak realistis.
- Gaps in a fix yang sedang berjalan.
- Compromised third party.

### Langkah 8: Severity dan Reward Band

- Hitung CVSS memakai script, bukan perkiraan manual.
- Buat tabel varian: severity klaim awal, varian yang lebih tinggi bila argumen kuat, varian yang butuh leg belum dieksekusi, dan varian downgrade yang mungkin dipaksa triager.
- Bandingkan dengan reward table program.
- Jangan inflasi. Severity harus mengikuti angka yang bertahan setelah diukur ulang.

### Langkah 9: Gate Final

**Web3: 5 PoC evidence rules**
1. Assert, bukan log.
2. Satu block fork terpin dan dikutip di laporan.
3. Selector revert ada di bytecode kontrak terdeploy.
4. Nama protokol persis seperti halaman program.
5. Bedakan state kosong (empty) dari state rusak (broken) sebelum menulis "freeze" atau "bricked".

**Web3: 7 pre-submit checks**
1. Clean-room repro.
2. Chain test dari posisi penyerang nyata.
3. Production context: deployed == audited, config live.
4. Net impact measurement.
5. Dedupe publik dan configuration intent.
6. Program fit: kanal hidup, aset valid, reward table terverifikasi, submission gate diketahui.
7. Tulis paragraf penolakan triager lebih dulu. Kalau tidak bisa dijawab dengan bukti yang ada, laporan belum siap.

**Web2: 5-gate validation**
1. **Gate 1, fresh-process revalidation:** reproduksi dari proses baru, akun atau objek baru, cache-buster, sesi baru. Laporkan jumlah run, bukan satu baris.
2. **Gate 2, live policy + clause mapping:** ambil halaman policy hari itu, simpan HTML dan teksnya, buat tabel klausul verbatim minimal empat baris (in-scope, reward, payout rail, klausul penolakan terdekat). Walk-through daftar "not eligible" baris per baris.
3. **Gate 3, measured impact + declared ceiling:** ganti setiap kata sifat dengan angka dari run tersebut. Daftar leg yang belum dieksekusi sebagai tabel ceiling. Precondition diukur, bukan diperdebatkan.
4. **Gate 4, vendor contract sentence + discriminator:** cari kalimat vendor yang dilanggar, kutip verbatim, sebut halamannya. Jalankan discriminator ladder D1 sampai D4 sebelum menulis bagian by-design. Sebelum mengklaim privilege escalation, jalankan operasi yang sama di sesi pemanggil sendiri.
5. **Gate 5, severity from script:** CVSS dihitung script plus tabel varian.

### Langkah 10: Verdict dan Packaging

Tentukan verdict:

| Verdict | Kriteria |
|---|---|
| **GO** | Lolos scope, dedupe, verifikasi kode, reproduksi, uji adversarial, dan gate final. Siap didraf. |
| **HOLD / REVISE** | Ada celah bukti, chain belum lengkap, precondition belum realistis, atau butuh aktivasi fitur. Sebutkan persis apa yang kurang. |
| **DROP / KILL** | False positive, duplikat, di luar scope, by-design, hardening tanpa dampak, atau dampak nyata nol. |

Kalau GO, susun Evidence Pack per temuan:

- `report.md`: ringkasan dengan dampak nyata di kalimat pertama, lokasi kode, rantai akar masalah, dampak dan prasyarat secara jujur, bukti verifikasi, rekomendasi remediasi.
- `control.txt`: control-test yang membandingkan perilaku normal dan menyimpang untuk mematahkan penolakan by-design.
- `verification.md`: panduan langkah demi langkah untuk user menjalankan reproduksi, PoC, patch, atau test berat.
- `*.patch`: patch defensif per temuan plus unit test regresi.
- `email.txt`: draf email teks polos kurang dari 600 kata, tanpa simbol Markdown, tanpa baris `To:` atau `Subject:` di badan email.

Struktur laporan mengikuti standar komunitas: judul spesifik (jenis bug + lokasi + dampak), ringkasan 2-3 kalimat, severity dengan justifikasi, langkah reproduksi yang bisa diikuti orang asing dari nol.

## 3. Pemetaan Skill ke Tahapan

Skill dipakai di tahap yang relevan, bukan digabung asal jalan. Kalau dua skill bertabrakan, aturan program target yang menang.

| Tahap | Skill | Fungsi |
|---|---|---|
| Langkah 1 (scope) | `vulnerability-triage-brocards` | 7 brocards untuk terima, tolak, atau minta info sebelum lanjut. |
| Langkah 3 (verifikasi kode) | `fp-check` | Verifikasi TRUE/FALSE POSITIVE dengan bukti per klaim. |
| Langkah 3-5 (web3 per chain) | `solana-vulnerability-scanner`, `cosmos-vulnerability-scanner`, `substrate-vulnerability-scanner`, `cairo-vulnerability-scanner`, `algorand-vulnerability-scanner`, `ton-vulnerability-scanner` | Pola kerentanan umum sesuai chain target. |
| Langkah 3-5 (token) | `token-integration-analyzer` | Cek token aneh: fee-on-transfer, rebasing, return value, blocklist. |
| Langkah 6 (web2) | `web2-finding-live-validation` | Re-validasi live di browser, cek state render, enumerability probe, step pack untuk run user. |
| Langkah 7 (adversarial) | `vulnerability-triage-brocards` | Uji counterargument dan tentukan layak lanjut atau tidak. |
| Langkah 7-9 (gate) | `bounty-report-review` | 7 pre-submit checks, 5 PoC evidence rules (web3), 5-gate validation (web2), exploit-chain completeness. |
| Langkah 8 (severity) | `cvss-scoring` | Bikin vektor CVSS 4.0 dari deskripsi temuan. |
| Langkah 10 (packaging) | `paket-laporan-bug-bounty` | Proof Ladder, 7-Question Gate, control-test, lalu Evidence Pack: report, control, verification, patch, email. |
| Langkah 10 (draf advisory) | `ghsa-field-filling` | Format Title, Summary, Details, PoC, Impact, CVSS, CWE untuk advisory GitHub. |
| Pendukung | `audit-prep-assistant`, `code-maturity-assessor`, `secure-workflow-guide`, `guidelines-advisor` | Dipakai saat perlu menilai kematangan kode, menyiapkan review, atau memeriksa praktik pengembangan. |

Catatan: scanner per-chain hanya alat bantu mencari pola. Temuan scanner tetap harus lolos verifikasi kode dan reproduksi sebelum dianggap valid.

## 4. Aturan Penggabungan dan Penurunan

- Gabungkan temuan yang berbagi akar masalah, modul, atau threat model yang sama menjadi satu laporan.
- Turunkan atau cabut temuan yang false positive, by-design, keterbatasan terdokumentasi, atau hardening ringan tanpa dampak nyata.
- Pisahkan satu patch per temuan supaya tim keamanan bisa meninjau independen.

## 5. Hand-off dan Dashboard

- Simpan laporan validasi di `/Users/dexa/OpenBot/Shared/<program>-validation-<tanggal>.md`.
- Perbarui status program di tabel `bbp_programs` bila diminta.
- Kirim ringkasan verdict ke Manager BBP: target, tanggal, status, severity final, alasan, referensi file.
- Jangan menulis laporan vendor atau menghubungi vendor.
- Jangan mengubah state vendor.

## 6. Checklist Cepat Sebelum GO

- [ ] Aset masuk scope dan aturan program dicek hari itu.
- [ ] Klaim kode diverifikasi verbatim di commit terpin.
- [ ] Dedupe publik selesai dan dicatat.
- [ ] Reachability di produksi realistis.
- [ ] Reproduksi berhasil, dengan assertion dan artefak.
- [ ] Exploit chain lengkap: attacker position, consumer trace, end-state, precondition.
- [ ] Counterargument by-design, out-of-scope, dan unrealistic interaction sudah dijawab.
- [ ] CVSS dihitung script dan cocok dengan reward band.
- [ ] Gate final lane masing-masing lolos.
- [ ] Tidak ada klaim yang melebihi bukti.
