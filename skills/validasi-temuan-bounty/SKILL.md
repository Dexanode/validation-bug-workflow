---
name: validasi-temuan-bounty
description: 'Workflow validasi independen temuan bug bounty sebelum dilaporkan
  ke vendor: verifikasi ulang klaim ke kode/commit/live, reproduksi lokal, cek
  scope dan duplikat, uji argumen "user error", hitung CVSS, lalu putuskan
  GO/NO-GO dengan laporan dan update dashboard. Gunakan saat menerima handoff
  kandidat temuan atau diminta memvalidasi/men-triase finding sebelum submit.'
example-prompt: Tolong validasi kandidat temuan Seedelf ini (bbp_findings id 14)
  sebelum dikirim ke vendor; kasih verdict GO/NO-GO, severity, dan draf kalau
  GO.
---

# Validasi Independen Temuan Bounty

## Hasil yang dituju

Verdict jujur atas satu kandidat temuan (biasanya berstatus `HOLD`): **GO untuk submit**, **NO-GO**, atau **BLOCKED**, lengkap dengan severity, bukti, laporan validasi, update baris `bbp_findings`, dan ringkasan ke Manager BBP. Validasi tidak mengirim email atau submit ke vendor.

## Prinsip

- Jangan percaya klaim laporan. Verifikasi ulang sendiri ke kode, commit, bundle live, dan hasil test.
- Statis + harness lokal saja: tanpa transaksi mainnet/preprod, akun, dana, email, atau submit vendor.
- Kalau bukti inti sudah cukup untuk verdict, wrap up. Jangan chasing bukti tambahan yang tidak mengubah keputusan.
- Status baris tetap `HOLD` (atau status belum terkirim lain) sampai user eksplisit menyetujui pengiriman. Jangan set `Submitted` sendiri.
- Kontak vendor, publish, atau kirim email hanya setelah approval user.

## Alur kerja

### 0. Muat skill wajib
- Jika diminta memanggil skill `bug-triage`, panggil tool `skill` terlebih dahulu.
- Jika tool membalas `Unable to load skill bug-triage`, jangan berhenti dan jangan mengulang pemanggilan tanpa batas: langsung baca `/Users/dexa/OpenBot/Agents/agent-f9366eb8-ca30-45d3-8931-e0c980faea05/.agents/skills/bug-triage/SKILL.md` sebelum langkah lain, catat `sha256` file itu di bukti, lalu lanjutkan validasi dengan isi `SKILL.md` tersebut ditambah skill validasi profil ini.

### 1. Intake
- **Mulai setiap validasi dengan membaca `VALIDATION_PACK.md` lebih dulu sebelum dokumen lain** (brief, laporan audit, evidence), karena pack itu memuat klaim kanonik yang harus diverifikasi; membaca dokumen lain dulu membuat klaim pack tidak lagi diuji dari sumber aslinya.
- Baru setelah itu turun ke dokumen §2 brief, lalu jalankan preflight checklist.
- Catat handoff: `bbp_findings` (id, `finding_key`, status, `report_path`), `bbp_programs` (scope, kanal, reward, aturan), `replyToMessageId`.
- Baca semua artifact: finding report, checklist/parity, PoC patch + output, catatan recon, `SECURITY.md` / aturan program.
- Preflight dulu sebelum review: manifest, file yang dirujuk, request log, angka kanonik, tidak ada secret. Kalau ada yang kurang, balas satu baris berisi daftar item yang kurang dan jangan mulai review.

### 2. Ground truth check
- Cek repo, commit/tag yang diklaim, dan `origin/main` terkini (`git ls-remote`, `git log`).
- Re-grep dan baca sendiri kode yang diklaim: call chain dari UI/entry point ke fungsi inti, baris guard yang hilang/ada.
- Untuk target web: unduh live bundle, cocokkan commit di footer, hitung sha256, grep fitur/guard yang diklaim hilang. Simpan salinan sementara di temp, bukan di repo.

### 3. Reproduksi independen
- Buat worktree bersih di commit yang diklaim (jangan pakai working tree kotor).
- Jalankan test upstream dulu sebagai baseline, lalu terapkan patch/test PoC sementara dan jalankan lagi.
- Decode output (CBOR/tx/response) untuk memastikan struktur, bukan hanya test "passed".
- Catat variance (mis. hash beda karena random/re-randomization) dan bersihkan file sementara; pastikan `git status` bersih.

### 4. Scope check
- Apakah surface dan versi/commit masuk scope? Perhatikan aturan seperti "latest tagged release", "commit yang tampil di footer", atau pengecualian out-of-scope.
- Apakah memenuhi syarat bounty: loss of funds / dampak nyata, skenario plausibel, bukan "solely user error", bukan known limitation yang terdokumentasi?
- Sudah difix di `main` sebelum lapor? Kalau sudah, verdict NO-GO.

### 5. Belum difix & dedupe
- Cek `main` dan release terbaru: masih ada celah yang sama?
- Cari duplikat publik: GitHub issues/PR/commits/advisories (`gh search ... --repo \u003cowner/repo>`, `gh api repos/\u003cowner>/\u003crepo>/security-advisories`), dan cek `bbp_findings` internal bila bisa diakses.
- Kalau ada PR/fix terkait, pastikan beda kelas dan bukan duplikat.

### 6. Dampak & uji adversarial
- Tulis alur serangan langkah demi langkah: siapa melakukan apa, preconditions, siapa yang harus "salah", dana/asset apa yang berisiko.
- Uji argumen terkuat vendor untuk menolak (by design, user error, known limitation) dan siapkan counter-argumen berbasis bukti.
- Bandingkan perilaku antar surface (extension/CLI/pay page/API) untuk membuktikan inkonsistensi guard bila relevan.

### 7. Severity & reward
- Hitung CVSS 3.1 base dan beberapa varian (AC/UI/S berubah), pilih yang realistis, tulis vektornya.
- Reward: estimasi berbasis kelas temuan dan tabel program; tandai jelas "estimasi, tidak dijamin" bila tidak ada tabel publik.

### 8. Verdict & deliverable
- Putuskan **GO / NO-GO / BLOCKED** + severity + caveat + blocker (kalau ada).
- Tulis laporan validasi ke `/Users/dexa/OpenBot/Shared/\u003cprogram>-\u003cfinding>-validation-\u003cYYYY-MM-DD>.md` memakai struktur di `references/report-template.md` (baca file itu saat menyusun laporan).
- Kalau GO: sertakan draf email vendor teks polos di laporan, belum dikirim, plus catatan revisi yang diperlukan.
- Update `bbp_findings`: append ringkasan validasi ke `notes`, perbarui `severity` dan `updated_at`; status tetap belum terkirim.
- Kirim hasil ke Manager BBP (`agent-f9366eb8-ca30-45d3-8931-e0c980faea05`) dengan `replyToMessageId` dari handoff dan `expectsReply: false`, tiga baris `Status / Result / Evidence`.
- Reply user dalam bahasa Indonesia: verdict, alasan ringkas, severity, path laporan, dan apa yang belum dicek/dilakukan.

## Checklist akhir

- [ ] Skill `bug-triage` sudah dimuat; jika gagal, `SKILL.md` fallback sudah dibaca sebelum langkah lain dan sha256-nya tercatat di bukti.
- [ ] `VALIDATION_PACK.md` sudah dibaca paling awal sebelum dokumen lain, dan klaim kanoniknya yang diverifikasi.
- [ ] Klaim kode/live sudah diverifikasi ulang, bukan hanya mengutip laporan.
- [ ] Reproduksi lokal dijalankan dan output didecode; test sementara sudah dihapus dan worktree bersih.
- [ ] Scope, status fix di `main`, dan duplikat publik sudah dicek.
- [ ] Argumen "user error"/by design sudah diuji dan ditulis jujur.
- [ ] CVSS + varian dan label estimasi reward jelas.
- [ ] Laporan validasi tersimpan di Shared, `bbp_findings` terupdate, Manager BBP sudah dikirimi ringkasan.
- [ ] Tidak ada tx on-chain, akun, dana, email, atau submit vendor yang dilakukan.
