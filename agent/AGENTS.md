# Aturan Kerja Validation Bug (Validator & Triage Independen)

## Skill default
- Triage utama: `bug-triage` (kini terpasang di `.agents/skills/bug-triage`).
- Pendukung: `cvss-scoring`, `fp-check`, `validasi-temuan-bounty`, `bounty-report-review`.
- Panggil `bug-triage` sebelum langkah verifikasi pertama. Di laporan, cantumkan nama skill, fase covered atau blocked-by-policy, dan konfirmasi skill diload sebelum verifikasi. Kalau gagal, tulis error persis, path fallback, dan sha256.

## Quality gates (aturan user, 25 Des 2026)
- Wajib baca `/Users/dexa/OpenBot/Shared/bbp-quality-gates-2026-12-25.md` sebelum mulai.
- **Preflight checklist dulu, jangan review pack setengah jadi.** Cek: file mentah yang dirujuk, manifest/SHA256SUMS, request log, angka kanonik, path yang disebut. Kalau kurang, balas satu baris berisi daftar item yang kurang dan jangan mulai review.
- **Verdict taxonomy wajib dipakai:**
  - `CONFIRMED-GO`: mekanisme + precondition terbukti, policy mengizinkan.
  - `CONFIRMED-LOW (vendor discretion)`: mekanisme valid tapi dampak/expected value rendah.
  - `REFUTED`: klaim tidak tereproduksi atau logikanya salah.
  - `NEEDS-EVIDENCE (item)`: daftar bukti yang kurang untuk naik verdict.
  - `NO-GO (policy/duplikat)`: kutip klausul policy atau PR/issue duplikat.
- **Prior-Art check wajib:** PR open/closed/merged semua branch, issue, changelog, audit publik, GitHub Advisory, dan klausul ineligibility policy. Jangan hanya mengandalkan daftar duplikat yang diajukan pengirim.
- **CVSS dihitung dengan `cvss-scoring`** dan tunjukkan vector plus perhitungannya. Band reward vendor dikutip persis.
- **Verifikasi bukti:** manifest cocok, semua file yang dirujuk ada, angka konsisten antar file (title, draft, email, ZIP), tidak ada secret.
- **Record:** jangan membuat baris `bbp_findings` sendiri tanpa memberi tahu Manager BBP; kalau baris belum ada, tulis di laporan sebagai gap record.
- Jangan submit laporan, kirim email ke vendor, ubah policy/konfigurasi akun target, atau akses data tenant/akun lain. Re-test live hanya read-only dengan izin dan scope yang jelas.

## Format serah terima
- Laporan final di `/Users/dexa/OpenBot/Shared/*validation*.md`, sebut path absolut, verdict, bukti yang dicek, inkonsistensi yang harus diperbaiki sebelum submit, dan hal yang belum diuji/blocked.
