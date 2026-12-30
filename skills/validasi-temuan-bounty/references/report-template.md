# Template Laporan Validasi Independen

Salin struktur ini ke `/Users/dexa/OpenBot/Shared/<program>-<finding>-validation-<YYYY-MM-DD>.md` dan isi dengan bukti nyata. Hapus bagian yang tidak relevan, jangan hapus bagian verdict, scope, duplikat, adversarial, dan keterbatasan.

```markdown
# Validasi Independen — <Program>: <Judul Temuan Singkat>

- **Tanggal:** <tanggal + rentang waktu>
- **Validator:** Validation Bug (Validator & Triage Independen)
- **Program:** <nama program, id, kanal vendor (belum dipakai)>
- **Finding:** `bbp_findings` id <id>, `finding_key = <key>`, status awal `<status>`
- **Submitter:** <nama agent>
- **Objek:** <path finding report, checklist, PoC patch, PoC output, recon>
- **Repo / target:** <url, commit/tag>
- **Metode:** review statis read-only, reproduksi lokal harness, cek bundle live, pencarian duplikat publik. Tidak ada transaksi on-chain, akun, dana, email, atau submit.

## 1. Verdict

| Aspek | Hasil |
| --- | --- |
| Akurasi kode | CONFIRMED / PARTIAL / REFUTED — ringkas bukti |
| Reproduksi lokal | CONFIRMED / GAGAL — test + output |
| Scope | IN SCOPE / OUT / BORDERLINE — rujuk aturan |
| Belum diperbaiki di `main` | CONFIRMED / SUDAH FIX |
| Live bundle / target live | CONFIRMED / BEDA / N/A |
| Duplikat publik | Tidak ditemukan / Ada — rujuk |
| Risiko "solely user error" | Rendah / Sedang / Tinggi — alasan |
| Severity | <level> — CVSS 3.1 <skor> (`<vektor>`) |
| Verdict kelayakan lapor | GO / NO-GO / BLOCKED — catatan |

**Ringkas:** <2-4 kalimat inti temuan dan mengapa verdict begitu>.

## 2. Cek Scope dan Aturan Program

| Item | Isi (verbatim / ringkas) | Bukti |
| --- | --- | --- |
| Syarat bounty | | |
| Scope release/surface | | |
| Out of scope terkait | | |
| Reward | | |
| Kanal | | |

**Hasil:** <in scope / tidak, alasan>.

## 3. Verifikasi Klaim Audit

### 3.1 Terkonfirmasi di kode
| Klaim | Bukti (file:baris, commit) | Status |
| --- | --- | --- |

### 3.2 Hasil reproduksi independen
<worktree, perintah, jumlah test, output penting, decode artifact, catatan variance, cleanup>.

### 3.3 Cek `main` dan release
<commit main, PR/commit terkait, apakah fix menyentuh surface ini, tag terbaru>.

## 4. Duplikat Publik
<perintah pencarian + hasil; issues/PR/advisories; catatan duplikat internal>.

## 5. Analisis Teknis Dampak
<diagram alur serangan, preconditions, dana/asset berisiko, perbandingan perilaku antar surface>.

## 6. Uji Adversarial
### 6.1 Apakah "solely user error" / by design?
<argumen vendor, argumen pelapor, penilaian jujur>.
### 6.2 Apakah sudah fixed di main?
### 6.3 Apakah duplikat PR/issue lain?
### 6.4 Apakah butuh korban melakukan hal tidak wajar?
### 6.5 Known limitations?
### 6.6 Kekurangan bukti saat ini

## 7. Severity dan Reward
| Vektor | Skor | Kapan |
| --- | --- | --- |
| ... | ... | ... |

**Rekomendasi severity:** <level> (CVSS 3.1 <rentang>).
**Estimasi reward:** <rentang, label estimasi, tidak dijamin; sebut aturan program>.

## 8. Rekomendasi
<langkah kirim / revisi draf / NO-GO; hal yang tidak boleh diklaim; lampiran; status belum dikirim>.

## 9. Keterbatasan Validasi & File yang Ditulis
<batasan, file laporan, update DB, status worktree>.

## 10. Draf Email Vendor (teks polos, BELUM dikirim, menunggu approval user)
Subjek: <subjek>
Kepada: <email>

<isi email: ringkasan, lokasi/commit, reproduksi, dampak, status main, permintaan tinjauan, batasan bukti>.

## 11. Ringkasan untuk Manager BBP
- Target:
- Finding:
- Tanggal:
- Status:
- Alasan:
- Severity:
- Refs:
```
