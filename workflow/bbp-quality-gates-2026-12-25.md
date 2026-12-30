# BBP Quality Gates & Evaluasi Tim (25 Des 2026)

Dokumen ini adalah hasil evaluasi Manager BBP atas kinerja tim dan aturan kerja baru yang berlaku mulai 25 Des 2026. Setiap bot wajib membaca bagian **Aturan Wajib Semua Bot** dan bagian bidangnya sendiri.

Konteks: kualitas teknis tim sudah tinggi (mekanisme jarang salah, bukti mentah jarang dipalsukan), tetapi akurasi finding bocor di tiga gerbang: prior-art/duplikat, precondition live, dan kerapian skill plus paket bukti.

## Snapshot data (dari `bbp_findings` dan `bbp_programs` per 25 Des 2026)

- 48 finding tercatat: 19 submitted/aktif, 16 duplicate, 5 declined/known/below threshold, 6 NO-GO/HOLD, 2 lainnya (out of scope, NEEDS-MORE-EVIDENCE).
- 440 program: 351 NO-GO/skip, 42 GO/shortlist.
- Reward terkonfirmasi: 1 (nostra-chain `GHSA-frjc-gff7-2q28`, 20.000 NOSTRA), 1 confirmed tanpa reward (dokwallet), 1 GHSA published (brainchain `GHSA-hcwq-3gw7-c9x4`), 1 acknowledged (abelian `GHSA-rqcp-wmmr-g8pm`).

## Bukti masalah yang berulang

1. **Duplikat / known issue ditemukan telat**
   - Meta Pool MP-NEAR-01, MP-ETH-01, MP-AUR-01/02/03: mekanisme valid, tetapi sudah publik di PR #5/#6/#8/#12 atau audit publik.
   - Anchor MEM-1: duplikat PR #5405 yang sudah approved; klaim reachability lewat `Account<T>` salah.
   - Unrig UNRIG-F1: known issue yang dideskripsikan di `main` sebelum report time.
   - 16 dari 48 finding berakhir duplicate.
2. **Precondition live belum dibuktikan sebelum report**
   - Zoho F2-03 diskor sementara 7.4 High, padahal semua flag SalesIQ/MA/resthook/PageSense di form live false.
   - Zoho F2-01 mekanisme CONFIRMED tetapi precondition "attacker bisa menaruh script di `*.zoho.com`" UNPROVEN.
   - Zoho F2-02/F2-04 static-only; F2-04 hanya local PoC forced download.
   - Upstash F-SSRF-1 REFUTED: QStash tidak mengikuti redirect ke `169.254.169.254`/`127.0.0.1`, berhenti di HTTP 302.
3. **Paket bukti dan angka tidak konsisten**
   - Birdeye F-006: file mentah yang dirujuk draft awalnya tidak ada di folder transfer; `report-draft.md` di dalam ZIP masih memuat CVSS lama 7.0/4.6 (seharusnya 6.5/4.3) dan "1-2 minutes" (real 86-108 detik).
   - Zoho F1: self-hash mismatch di `SHA256SUMS.txt`, satu file bukti belum tercantum, isi raw tidak sesuai label.
   - Upstash F-SSRF-1: paket mentah awal hilang, validator harus menulis laporan statis dulu.
4. **Skill tidak sinkron**
   - Validation Bug tidak punya `bug-triage` (punya `vulnerability-triage-brocards`, `fp-check`, `cvss-scoring`, `validasi-temuan-bounty`).
   - Recon tidak punya `web2-api-security-audit`.
   - Bounty Hunter2, Bug Hunting Script, Bug Hunting Web2 tidak punya `bug-bounty-report-drafts`.
5. **Feasibility kurang di depan**
   - Banyak target GO lalu blocked-by-access: Gifty menolak alias Gmail (422, wajib email bisnis), Fluix menolak Gmail (400 `freeDomain`), Passwd butuh Google Workspace, Porkbun berhenti di Veriff ID Verification, Smackdab punya 740 known issues (434 open).
   - Swarm Web2 24 Des: 16 target, sebagian besar 0 temuan, hanya AuditBase BFLA-01 yang dikirim.
   - Zoho wave 2: 0 kandidat GO baru.
6. **Tracking dan proses**
   - `BIRDEYE-F-006` baru masuk `bbp_findings` setelah user mengabarkan email sudah dikirim.
   - Beberapa baris tidak punya `submitted_at`, `reward_amount`, atau `sla_due_at`.
   - `bbp_programs.status` dipakai untuk catatan panjang, bukan status pendek.
   - Provider subagent `zoho-marketplace-postmessage` dibatalkan dua kali sebelum menulis report.

---

## Aturan Wajib Semua Bot (berlaku 25 Des 2026)

1. **Skill Confirmation Line di setiap laporan**
   - Mulai laporan dengan baris: `Skill: <nama skill persis>`, `Fase covered: ...`, `Blocked-by-policy: ...`, dan konfirmasi `skill diload sebelum request/aksi pertama: ya`.
   - Kalau tool `skill` gagal, tulis error persisnya, path `SKILL.md` fallback, dan sha256-nya.
2. **Prior-Art Gate sebelum deep dive, severity, atau drafting**
   - Wajib cek: PR GitHub open/closed/merged di semua branch, issue, changelog, audit publik, GitHub Advisory, dan klausul ineligibility vendor.
   - Simpan command dan output mentahnya di evidence.
   - Kalau mekanisme yang sama sudah publik atau sudah dikecualikan policy: NO-GO, jangan lanjut PoC atau report.
3. **Live Precondition Gate sebelum report**
   - Buktikan precondition attacker secara live: origin nyata, fitur/flag aktif, 2 akun sendiri, API key/izin yang sah, UI reachable.
   - Kalau belum bisa dibuktikan: label `STATIC-ONLY / PRECONDITION UNPROVEN`, tanpa angka severity High/Critical, dan jangan rekomendasikan submit.
   - Jangan pakai host-resolver atau `--ignore-certificate-errors` sebagai bukti exploit origin.
4. **Severity-last dan satu angka kanonik**
   - Severity sementara wajib ditulis `provisional`.
   - Tidak ada High/Critical tanpa bukti live.
   - Hitung CVSS dengan `cvss-scoring` (Validator) atau tunjukkan vector dan perhitungannya.
   - Eksploitasi tidak boleh memakai angka berbeda antar file (title, draft, email, ZIP).
   - Kutip band program persis dari halaman policy.
   - Pisahkan `NO-GO (tidak eligible)` dari `CONFIRMED-LOW (valid, expected value rendah)`.
5. **Evidence Pack Standard**
   - Raw log asli, request log, `SHA256SUMS.txt`, manifest terverifikasi, dan semua file yang dirujuk benar-benar ada di folder transfer.
   - Tidak ada internal draft lama di lampiran final; tidak ada secret/password/API key di file shared.
   - Verifikasi manifest sebelum handoff dan tulislah hasilnya di laporan (contoh: `entries 24 OK 24 BAD []`).
6. **Feasibility First**
   - Sebelum audit penuh: cek signup dengan `dexaandriana@gmail.com` atau `azminaranda@gmail.com` (jangan `erulbathory@gmail.com` untuk akun tester), apakah butuh email bisnis, KYC, CAPTCHA, app approval, atau feature gate.
   - Kalau blocked, stop dan tulis `blocked-by-access` plus apa yang dibutuhkan.
7. **Larangan tetap**
   - Jangan submit laporan, kirim email ke vendor, publikasi, atau transaksi/aksi mutatif live tanpa izin eksplisit user.
   - Jangan akses data tenant/akun lain.
   - Jangan edit kode target.
8. **Format serah terima**
   - Folder di `/Users/dexa/OpenBot/Shared/` berisi `REPORT.md`, `evidence/`, dan `logs/SHA256SUMS.txt`.
   - Tulis path absolut file utama di laporan.
   - Tulis "belum diuji" untuk yang belum diuji, "blocked" untuk yang terblokir.
   - Jangan mengklaim hasil tanpa tool result.

---

## Mandat Per Bot

### Researcher BBP (Riset & Screening Program)
- **Kuat:** screening 440 program, 351 NO-GO/skip dengan alasan spesifik; laporan Zoho wave 2 39 KB dengan 10 hipotesis dan bukti payout publik.
- **Perbaiki:** tambahkan **feasibility score** sebelum GO: bisa signup pakai email tester? butuh email bisnis/KYC/CAPTCHA? bisa 2 akun? fitur inti terbuka di trial? berapa known issue publik?
- **Perbaiki:** GO berdasarkan "time-to-first-valid-request" rendah, bukan hanya freshness/tier.
- **Perbaiki:** untuk tiap hipotesis, tulis precondition yang bisa diuji; kalau mustahil diuji dengan akun kita, turunkan prioritas atau tandai blocked.

### Recon (Recon & Pemetaan Target)
- **Kuat:** Zoho wave 2 100 GET, 34 host, 198 raw file, 30+ produk, 16 lead dan top-10 test list; artefak lengkap.
- **Perbaiki:** setiap lead wajib punya kartu uji: host/endpoint, method, auth, akun yang dibutuhkan, precondition check, expected response, nilai kira-kira, dan status blocker.
- **Perbaiki:** lakukan prior-art scan awal (PR/issue/changelog/audit) untuk lead Web3 sebelum masuk antrean deep dive.
- **Perbaiki:** batasi daftar lead ke yang benar-benar bisa diuji dengan akun tester kita dan prioritas yang tersedia.

### Bug Hunting Web2 (Auditor Web2, API & SaaS)
- **Kuat:** satu-satunya agen dengan `web2-api-security-audit`; menghasilkan AuditBase BFLA-01 yang sudah dikirim; cleanup Zoho wave 2 bersih (1 Note uji dibuat lalu dihapus, diverifikasi 204).
- **Perbaiki:** aturan 15 menit pertama: cek signup, buat 2 akun, buat objek inti. Kalau gagal, stop dan lapor `blocked-by-access`.
- **Perbaiki:** setiap kandidat wajib live replay 2 akun dengan bukti perubahan state; laporkan negative space (vektor yang diuji dan tidak diuji).
- **Perbaiki:** setiap kandidat harus melewati Prior-Art Gate sebelum ditulis sebagai finding.

### Bounty Hunter2 (Auditor Smart Contract & Web3)
- **Kuat:** pembuktian mekanisme terkuat di tim (Meta Pool cargo test panic di `distribute.rs:184`, Foundry fork 4/4 PASS, SHA256SUMS 96/96 OK); jujur menolak temuan sendiri saat duplikat.
- **Perbaiki:** Prior-Art Gate wajib sebelum PoC: PR open/closed/merged semua branch, issue, changelog, audit publik, URL anonim. Simpan command + output. Cantumkan semua PR relevan, bukan hanya yang terakhir.
- **Perbaiki:** Policy Eligibility Check sebelum menyusun severity.
- **Perbaiki:** timebox kandidat: duplicate check lulus dulu, baru deep dive.

### Bug Hunting Script (Wallet, CLI, MCP & Tooling)
- **Kuat:** Zoho F2 wave 134 entri SHA256SUMS, PoC lokal 39 PASS, live test Brave headless; jujur menolak F2-05/F2-06 dan menutup F2-02 dengan STOP.
- **Perbaiki:** tidak ada angka severity atau klaim High untuk static-only. Label `STATIC-ONLY / UNPROVEN` dan tulis test precondition yang eksplisit.
- **Perbaiki:** untuk postMessage, buktikan attacker origin nyata; host-resolver + ignore-cert bukan bukti.
- **Perbaiki:** tulis report panjang hanya setelah precondition check lulus.

### Validation Bug (Validator & Triage Independen)
- **Kuat:** menangkap Upstash REFUTED, Unrig known issue, Meta Pool PR #8, Anchor PR #5405, Birdeye CVSS salah, Zoho F2-03 overclaim.
- **Perbaiki:** pakai skill `bug-triage` yang kini sudah dipasang; kalau gagal, tulis error persisnya.
- **Perbaiki:** preflight checklist sebelum review. Kalau pack tidak lengkap (file mentah, manifest, referensi), balik satu baris berisi daftar yang kurang, jangan mulai review.
- **Perbaiki:** pisahkan verdict: `CONFIRMED-GO`, `CONFIRMED-LOW (vendor discretion)`, `REFUTED`, `NEEDS-EVIDENCE (item)`, `NO-GO (policy/duplikat)`.
- **Perbaiki:** hitung CVSS dengan `cvss-scoring` dan tunjukkan perhitungan; konsisten dengan band vendor.
- **Perbaiki:** jangan membuat baris DB sendiri tanpa memberi tahu Manager; laporkan gap record.
- **Catatan:** Zoho F1 dinilai NO-GO (excluded/low impact), tetapi user submit dan vendor membuka ZVE-2026-24860 (Open / Bounty Pending). Ini bukan reward; jangan disamakan dengan ineligible pasti.

### Manager BBP
- Perbaiki registry skill per agen dan validasi sebelum brief.
- Satu template brief dengan checklist deliverable, done criteria, larangan, dan format path.
- Evidence pack builder + checklist pra-submit.
- Update `bbp_findings` saat finding dibuat dan saat dikirim; pisahkan status pendek dari `notes`.
- Cek kredit MCP Gmail sebelum menjanjikan pengiriman email.
- Minta worker menulis artefak bertahap.

---

## Checklist Serah Terima Cepat (sebelum handoff ke Manager/Validation)

- [ ] Skill diload sebelum request pertama, dicatat nama + error (bila ada) + fallback sha256.
- [ ] Prior-art check selesai dan tercatat (PR/issue/policy clauses + raw output).
- [ ] Precondition live terbukti atau label `STATIC-ONLY / UNPROVEN`.
- [ ] Severity provisional dan konsisten di semua file; CVSS dihitung, bukan dikira.
- [ ] Semua file yang dirujuk ada di folder; SHA256SUMS terverifikasi; tidak ada internal draft/secret di ZIP.
- [ ] Request log dan negative space ada.
- [ ] Tidak ada submit/email/aksi mutatif tanpa izin.

---

## Status Konfirmasi Bot (25 Des 2026)

Semua bot sudah membalas konfirmasi, membaca `AGENTS.md` dan dokumen ini, serta mencatat skill diload sebelum langkah pertama tanpa error:

| Bot | Skill dikonfirmasi | Status |
|---|---|---|
| Recon | `web2-api-security-audit` | Konfirmasi diterima |
| Researcher BBP | `bug-bounty-screening` | Konfirmasi diterima |
| Bounty Hunter2 | `bug-triage` | Konfirmasi diterima |
| Bug Hunting Script | `bug-triage` | Konfirmasi diterima |
| Validation Bug | `bug-triage` | Konfirmasi diterima |
| Bug Hunting Web2 | `web2-api-security-audit` | Konfirmasi diterima |

Tidak ada request target atau aksi mutatif yang dijalankan selama proses konfirmasi.

---

## Pipeline probe → recon → audit → slice/swarm (aturan user, 27 Des 2026)

- Urutan wajib: **Access Probe** (Access Prober: cek policy/scope, signup/trial gratis dengan email tester, 2 akun, 1 objek inti; blocker = park) → **Recon** hanya untuk target `PASS`/`PASS-1-ACCOUNT` → **Audit Web2** (Bug Hunting Web2 / Agent 2) → **slice/swarm per lead** di dalam tahap audit.
- Kalau Recon memberi `GO`, target dioper ke auditor pemilik; auditor memecah lead menjadi slice independen (satu slice = satu permukaan/lead, mis. auth/OAuth, BOLA/BFLA core API, upload/import, XSS admin, SSRF/webhook, MCP/agent tools) lalu menjalankan slice paralel sebagai swarm.
- Setiap brief slice/swarm wajib dibuka `WAJIB LOAD SKILL: <nama skill terpasang>` (default Web2: `web2-api-security-audit`; koordinasi swarm memakai `bug-bounty-swarm-coordination` / `pstack-swarm` bila terpasang) dan memuat larangan, deliverable, path evidence, serta baris wajib laporan (`Skill: ...`, fase covered/blocked-by-policy, konfirmasi skill diload sebelum request pertama).
- Satu auditor owner mengonsolidasikan semua slice, menjaga **satu submitter per temuan**, dan melapor ke Manager. Swarm adalah bagian pekerjaan auditor, bukan tahap baru sebelum audit.
- Manager mengecek manifest SHA256 dan baris `bbp_programs`/`bbp_findings` sebelum hasil swarm dianggap final; target `BLOCKED-BY-*` dari probe diparkir tanpa recon.
- Brief audit wajib swarm (aturan user, 30 Des 2026): lead 4 atau lebih tidak boleh ditulis "bila perlu" / "bila sesuai". Satu lead satu pekerja paralel; tiap lead wajib hasil `confirmed`, `killed`, atau `blocked` plus bukti. Di bawah 4 lead, satu agen boleh, tetap catat slice dan owner.
- Brief Web2 memuat `WAJIB LOAD SKILL: bug-bounty-swarm-coordination` (atau skill swarm terpasang yang setara, nama dicatat) sebelum request pertama, dan `web2-api-security-audit` di tiap brief slice. Brief Web3 ikut aturan pecah lead yang sama, dengan skill Web3 yang terpasang di auditor; kalau tidak ada, brief menulis itu eksplisit.
- Laporan belum final bila bagian slice kosong, tertulis "tidak ada subagent", atau lead 4+ dikerjakan satu agen berurutan. Manager kirim follow-up sebelum hasil dianggap selesai. Satu owner menggabungkan; satu temuan satu submitter.

---

## Standar laporan 0xKonde (aturan user, 30 Des 2026)

Dokumen lengkap: `/Users/dexa/OpenBot/Shared/bbp-report-standard-0xkonde-2026-12-30.md` (sumber: workflow 0xKonde v2 Phase 9 §11.1-11.7, `/Users/dexa/OpenBot/Shared/Transfers/6b211f5c-8614-4889-815c-69f2a11f867a/bb-workflow-0xkonde-v2 -2-.md`, sha256 `2fc0b1aa17e3a919e794350f81d27cc91ff794f433f18417d8904b484013d03f`).

- Judul formula: `[Class] in [endpoint] allows [actor] to [impact] [scope]`.
- Urutan wajib: `Title`, `## Summary` (2-3 kalimat, kalimat pertama = impact, first-person), `## Steps To Reproduce` (bernomor, raw request/command + output verbatim), `## Supporting Material`, `## Impact` (terukur), `## Severity` (angka CVSS numerik + vector, provisional, band vendor persis), `## Suggested Fix` (1 kalimat).
- `report.md` dan body email < 600 kata (`wc -w`); detail lengkap di `poc-reproduction.md` + `attachments/`.
- Dilarang: em-dash (`—`), kata `leverage`, `seamless`, `ensure`, `robust`, `cutting-edge`, basa-basi pembuka, emoji, banner ASCII, tanda tangan panjang.
- Angka CVSS dihitung tool (mis. `@pandatix/js-cvss` 0.4.4), bukan dikira; satu angka kanonik di report.md, email.txt, README, DB.
- Brief drafting wajib menyebut dokumen ini dan `WAJIB LOAD SKILL: bug-bounty-report-drafts`. Approval kirim hanya diajukan setelah checklist §13 standar lulus.
- Berlaku untuk draft dan pengiriman berikutnya; laporan yang sudah terkirim tidak ditarik.
- Tambahan 30 Des 2026: sebelum menulis/merevisi laporan, baca aturan resmi program masing-masing (policy/scope, "How to submit", template/form resmi, panduan PoC, klausul AI). Simpan salinan mentah + URL + tanggal + sha256 dan petakan setiap item wajib program ke field laporan di `verification.md`. Bila ada konflik, aturan resmi program menang untuk kanal/field/format/bahasa/versi CVSS/AI disclosure; standar 0xKonde berlaku untuk struktur penulisan, urutan section, panjang < 600 kata, dan gaya bahasa.
