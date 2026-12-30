# Backup Workflow Bot Validasi (Validation Bug) — 30 Des 2026

Arsip lengkap workflow, aturan, dan skill milik agen **Validation Bug** (Validator & Triage Independen) di OpenBot, dikemas supaya bisa dipasang di agen lain, termasuk di luar OpenBot (Claude Code, Codex, Cursor, Gemini CLI, atau LLM agent generik).

- **Repo GitHub:** https://github.com/Dexanode/validation-bug-workflow (private, branch `main`)
- **Tanggal backup:** 2026-12-30
- **Sumber:** agen `Validation Bug` (`agent-7821d619-2a76-47e4-8d64-20822913b1da`) dan clone `Validation Bug 2` (`agent-2bcc281c-b0d5-4862-96d1-0abd4feeba20`)
- **Integritas:** jalankan `shasum -a 256 -c MANIFEST.sha256` dari folder root arsip

## Isi arsip

```
validation-bot-workflow-backup-2026-12-30/
├── README.md                  ← dokumen ini
├── MANIFEST.sha256            ← SHA-256 semua file
├── agent/
│   ├── AGENTS.md              ← aturan kerja Validation Bug (salinan dari workspace agen)
│   ├── agent-profile.json     ← profil agen (nama, title, deskripsi, model, skill)
│   └── agent-profile.md       ← profil agen versi ringkas + daftar skill & versi
├── workflow/
│   ├── validation-workflow-2026-12-20.md      ← alur validasi lengkap (peran, 5-gate Web2, 5 aturan PoC Web3, verdict)
│   ├── bbp-quality-gates-2026-12-25.md        ← quality gates tim BBP (aturan wajib semua bot + bagian Validation Bug)
│   ├── bbp-report-standard-0xkonde-2026-12-30.md ← standar format laporan 0xKonde (bagian 0: wajib baca aturan program)
│   └── references/
│       ├── bb-workflow-0xkonde-v2.md          ← workflow 0xKonde v2 (sumber standar, Phase 9 Report)
│       ├── REPORT_L1-0xkonde.md               ← contoh laporan Web3 (560 kata)
│       └── P001_REPORT_0xkonde.txt            ← contoh laporan Web2 (475 kata)
├── skills/                     ← 9 skill (format universal SKILL.md + references)
│   ├── validasi-temuan-bounty/        ← skill inti workflow validasi (lokal, v3)
│   ├── bounty-report-review/          ← review draf laporan sebelum submit (lokal, v3)
│   ├── paket-laporan-bug-bounty/      ← Evidence Pack: report.md, control.txt, verification.md, patch, email (lokal, v2)
│   ├── ghsa-field-filling/            ← format field GHSA/GitHub Advisory (lokal, v1)
│   ├── web2-finding-live-validation/  ← validasi live temuan Web2 di browser (lokal, v1)
│   ├── fp-check/                      ← cek false positive (Trail of Bits, CC BY-SA 4.0)
│   ├── cvss-scoring/                  ← hitung vektor CVSS v4.0 (Trail of Bits, CC BY-SA 4.0)
│   ├── vulnerability-triage-brocards/ ← 7 brocard triase laporan kerentanan (Trail of Bits, CC BY-SA 4.0)
│   └── bug-triage/                    ← reproduksi, ranking penyebab, fix terkecil (OpenBot, PolyForm Noncommercial 1.0.0)
└── openbot-bundles/            ← bundel .zip asli OpenBot untuk 5 skill lokal + revisi skill
```

## Daftar skill dan perannya

| Skill | Asal / Lisensi | Kapan dipakai |
|---|---|---|
| `validasi-temuan-bounty` | Tim BBP (lokal, v3) | **Skill inti.** Saat menerima handoff kandidat temuan: verifikasi ulang klaim ke kode/commit/live, reproduksi lokal, cek scope & duplikat, uji argumen "user error", hitung CVSS, putuskan GO/NO-GO/BLOCKED, tulis laporan validasi, update dashboard. |
| `bounty-report-review` | Tim BBP (lokal, v3) | Pre-submission review draf: triage independen, kelengkapan rantai eksploit, 7 pre-submit checks, TC-0 lima aturan bukti PoC (Web3), 5-gate validasi + aturan serah terima (Web2). |
| `paket-laporan-bug-bounty` | Tim BBP (lokal, v2) | Menyaring temuan white-box (Proof Ladder, 7-Question Gate, control-test) dan mengemas Evidence Pack siap kirim + draf email < 600 kata. |
| `ghsa-field-filling` | Tim BBP (lokal, v1) | Mengisi field GitHub Private Vulnerability Reporting (GHSA) per kotak: Title ≤ 120 karakter, Summary, Details, PoC, Impact, CVSS v3.1, CWE. |
| `web2-finding-live-validation` | Tim BBP (lokal, v1) | Re-validasi temuan Web2 live di browser sebelum dinyatakan CONFIRMED, termasuk probe enumerability. |
| `fp-check` | [Trail of Bits](https://github.com/trailofbits/skills) (CC BY-SA 4.0) | Verifikasi sistematis dugaan bug: verdict TRUE POSITIVE / FALSE POSITIVE dengan bukti. |
| `cvss-scoring` | [Trail of Bits](https://github.com/trailofbits/skills) (CC BY-SA 4.0) | Menyusun vektor CVSS v4.0 + link kalkulator FIRST.org (skor numerik diambil dari kalkulator). |
| `vulnerability-triage-brocards` | [Trail of Bits](https://github.com/trailofbits/skills) (CC BY-SA 4.0) | 7 brocard untuk menerima, menolak, atau meminta klarifikasi laporan kerentanan. |
| `bug-triage` | OpenBot (PolyForm Noncommercial 1.0.0, lihat `LICENSE.txt`/`NOTICE.txt`) | Turn the failure into a reproduction, ranked causes, one separating diagnostic step, smallest fix, verified result. Dipanggil sebelum langkah verifikasi pertama. |

Lisensi ketiga skill Trail of Bits: CC BY-SA 4.0 (lihat `SOURCE.txt` di tiap folder untuk URL commit persisnya). `bug-triage` membawa `LICENSE.txt` dan `NOTICE.txt` sendiri, jangan dihapus bila didistribusikan ulang.

Aturan tim menetapkan skill default Validation Bug: `bug-triage` (utama), didukung `cvss-scoring`, `fp-check`, `validasi-temuan-bounty`, `bounty-report-review`.

## Cara pasang di luar OpenBot

Skill berupa folder dengan `SKILL.md` (frontmatter `name` + `description`) dan opsional `references/`, sehingga bisa dipakai oleh agent apa pun yang membaca Markdown.

### 1. Agen generik / LLM agent apa pun
1. Ekstrak zip.
2. Salin seluruh isi `skills/` ke folder skill agen (atau ke repo proyek).
3. Masukkan `agent/AGENTS.md` ke system prompt / file aturan proyek, atau gabungkan dengan `workflow/validation-workflow-2026-12-20.md`.
4. Lampirkan `workflow/bbp-quality-gates-2026-12-25.md` dan `workflow/bbp-report-standard-0xkonde-2026-12-30.md` sebagai dokumen referensi yang wajib dibaca sebelum validasi.
5. Sesuaikan path dan nama tool OpenBot (lihat bagian "Hal khusus OpenBot").

### 2. Claude Code
- Global (semua proyek): salin tiap folder dari `skills/` ke `~/.claude/skills/<nama-skill>/`
- Per proyek: salin ke `.claude/skills/<nama-skill>/` di root repo.
- Taruh `agent/AGENTS.md` sebagai `CLAUDE.md` proyek, atau tambahkan dengan `@import` ke `CLAUDE.md`.
- Verifikasi: Claude Code otomatis mendeteksi `SKILL.md` dan memuatnya saat deskripsi cocok dengan permintaan.

### 3. Codex / agen berbasis AGENTS.md
- Salin `agent/AGENTS.md` ke root repo sebagai `AGENTS.md` (gabungkan bila sudah ada).
- Salin `skills/` ke folder yang bisa dibaca agen, mis. `.agents/skills/` (Codex/OpenCode) atau `skills/` di repo.
- Tambahkan satu baris di `AGENTS.md`: "Sebelum validasi, baca `skills/validasi-temuan-bounty/SKILL.md` dan skill pendukung di folder `skills/`."

### 4. Cursor / Gemini CLI / lainnya
- Cursor: taruh aturan di `.cursor/rules/validation-bot.mdc` (isi `agent/AGENTS.md`) dan folder `skills/` di `.cursor/skills/` atau docs repo.
- Gemini CLI: `GEMINI.md` (isi `agent/AGENTS.md`) + folder `skills/`.
- Pastikan agen tahu cara memanggil skill: tambahkan kalimat "Baca `skills/<nama>/SKILL.md` sebelum menjalankan tahap terkait."

### 5. Memasang kembali di OpenBot
- Salin folder di `skills/` ke `<workspace-agen>/.agents/skills/<nama>/` dan `.claude/skills/<nama>/`.
- Atau impor bundel asli di `openbot-bundles/*.bundle.zip` bila agen mendukung impor skill lokal dari arsip.
- Daftar skill lokal + versi terpasang di Validation Bug ada di `agent/agent-profile.md`.

## Hal khusus OpenBot yang perlu disesuaikan

Di luar OpenBot, beberapa istilah ini harus diganti dengan tool/konfigurasi agen baru:

- **Path OpenBot:** `/Users/dexa/OpenBot/Shared/...` dan `/Users/dexa/OpenBot/Agents/...` adalah folder lokal di mesin asal. Ganti dengan folder kerja/laporan Anda. Fallback `bug-triage` di `SKILL.md` menunjuk ke path agen Manager BBP (`agent-f9366eb8-...`); ganti dengan path skill `bug-triage` setempat.
- **Tool OpenBot:** `openbot.*` (mis. `openbot.send_message` untuk lapor ke Manager BBP, `openbot.tool_call`, `openbot.history_search`, `openbot.dashboard`), tabel `bbp_findings` dan `bbp_programs`, serta ID agen `Manager BBP` (`agent-f9366eb8-ca30-45d3-8931-e0c980faea05`). Di agen lain, ganti dengan mekanisme pelaporan (file laporan, chat, issue tracker, dsb.).
- **MCP server:** arsip tidak berisi kredensial atau konfigurasi MCP. Di OpenBot Validation Bug memakai mantis, elevenlabs, vercel, erulbathory, dexaandriana, Gmail 3, azmi, flayaandriana, computer_use, github.
- **Format khusus OpenBot:** `agents/openai.yaml`, `.calcifier/recipe.py`, `SOURCE.txt`, `LICENSE.txt`, `NOTICE.txt` di dalam skill adalah metadata asli pembuat skill; tidak mengganggu agen lain.
- **Tidak ikut dibackup:** laporan kasus/bukti bounty (data klien), riwayat chat, memori, API key, kredensial, dan isi tabel shared database.

## Catatan penting

- **`bug-triage`:** `SKILL.md` aslinya memakai `name: "Bug Triage"` (pakai spasi), sehingga OpenBot melaporkan masalah `SKILL.md needs "name: bug-triage", the same as its folder name.` Untuk agen yang menuntut `name` sama dengan nama folder, ubah baris itu menjadi `name: bug-triage`. File asli sengaja tidak diubah agar sha256 cocok dengan sumber.
- **`bounty-report-review`:** file `openbot-bundles/skill-revisions/bounty-report-review-SKILL.md` identik dengan skill terpasang (v3, sha256 `eed85ac61418c0560b4e4508e2d48bbad9ca725816514a47740aff46028a52de`).
- **Sumber acuan standar 0xKonde:** sha256 ketiga file di `workflow/references/` cocok dengan tabel "Sumber acuan" di `bbp-report-standard-0xkonde-2026-12-30.md` (tercatat di MANIFEST.sha256).
- **No submit:** profil dan aturan menegaskan validator tidak pernah submit/email ke vendor; hanya satu submitter yang ditunjuk user per temuan.

## Verifikasi integritas

```bash
shasum -a 256 -c MANIFEST.sha256
```
