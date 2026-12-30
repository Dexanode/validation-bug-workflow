# Standar Laporan BBP Tim — format 0xKonde (30 Des 2026)

Aturan user 30 Des 2026: laporan tim belum mengikuti standar 0xKonde. Mulai
sekarang setiap laporan vendor (email, form web, GHSA/advisory) mengikuti
dokumen ini. Laporan yang sudah terkirim tidak ditarik; standar berlaku untuk
setiap draft, revisi draft, dan pengiriman berikutnya.

Tambahan aturan user 30 Des 2026: **sebelum menulis atau merevisi laporan,
baca dulu aturan resmi program masing-masing** (bagian 0). Standar 0xKonde
mengatur cara menulis; aturan program mengatur apa yang wajib dikirim dan ke mana.

## Sumber acuan (salinan persis)

| Sumber | Path | SHA-256 |
|---|---|---|
| Workflow 0xKonde v2 (Phase 9 Report, §11.1-11.7, §13 anti-pattern) | `/Users/dexa/OpenBot/Shared/Transfers/6b211f5c-8614-4889-815c-69f2a11f867a/bb-workflow-0xkonde-v2 -2-.md` | `2fc0b1aa17e3a919e794350f81d27cc91ff794f433f18417d8904b484013d03f` |
| Contoh laporan Web3 (560 kata) | `/Users/dexa/Downloads/REPORT_L1-0xkonde.md` | `043e46b0ef53a3235927c42c04a2abec46d4475bc70d46c33e3812ffc44b6676` |
| Contoh laporan Web2 (475 kata) | `/Users/dexa/Downloads/P001_REPORT_0xkonde.txt` | `2cfa9829039cbb1f3bcb47c2556fa10f127ec4e59f14c2b6c948083a2e713acf` |

## 0. Wajib baca aturan resmi program dulu (aturan user, 30 Des 2026)

Jangan menulis atau merevisi laporan sebelum membaca aturan program target.
Program bisa punya aturan khusus untuk isi/format/kanal laporan yang tidak
sama dengan 0xKonde.

1. **Baca sumber resmi program** sebelum drafting:
   - halaman policy/scope/reward (contoh: KyberSwap `https://docs.kyberswap.com/security/bug-bounty-program.md`, Conflux README `https://github.com/Conflux-Chain/bug-bounty-program`),
   - bagian "How to submit a report" / "Participation Methods" / "Report Quality",
   - template/form resmi (contoh: GitHub security advisory form, `.github/VULNERABILITY_REPORT.yml`),
   - panduan PoC resmi (contoh Conflux `bug-poc.md`), dan klausul ineligibility.
2. **Simpan salinan mentah** policy + URL + tanggal + SHA-256 di folder evidence
   (mis. `evidence/policy/`), lalu catat path dan sha256-nya di
   `verification.md`.
3. **Petakan tiap item wajib program ke field laporan** (checklist eksplisit:
   item aturan -> ada di section/file mana). Contoh KyberSwap "Include:" -> title,
   summary, affected asset, step-by-step, impact + value at risk, contact
   details.
4. **Urutan prioritas saat ada konflik:**
   - (1) Aturan resmi program: kanal, template/form, field wajib, bahasa,
     versi CVSS/skala severity, syarat PoC, batas embargo,
     disclosure AI, aturan "one issue per report".
   - (2) Standar 0xKonde (dokumen ini): struktur `Title`/`Summary`/`Steps To
     Reproduce`/`Supporting Material`/`Impact`/`Severity`/`Suggested Fix`,
     panjang < 600 kata, gaya bahasa, larangan em-dash dan kata terlarang.
   - (3) Quality gates tim (`bbp-quality-gates-2026-12-25.md`): bukti mentah,
     severity konsisten, manifest, larangan submit sebelum approval.
5. **Kalau program memakai form bersekat** (mis. GitHub advisory: Title,
   Summary, Details, Proof of concept, Impact): isi tiap field sesuai
   aturan program; tetap sediakan `report.md` versi 0xKonde utuh di lampiran
   sebagai ringkasan manusia, dan tulis pemetaan field di `form-fields.md`.
6. **Kalau program melarang email atau mewajibkan kanal tertentu** (Conflux:
   "Please submit vulnerability reports through GitHub, not by email"): ikuti
   kanal resmi itu. Pengecualian hanya bila user memerintahkan kanal lain
   secara eksplisit; catat instruksi user + alasan + risikonya di
   `verification.md`.
7. **Kalau program melarang/ membatasi AI**: tulis persis klausulnya di
   laporan internal dan minta review manual user sebelum submit (KyberSwap:
   "Fully AI-generated reports are not considered"; Conflux: "You may use AI
   tools, but you must verify the result yourself before submitting.").
8. **Kalau program mewajibkan PoC/commit/impact**: pastikan item itu ada dan
   sebut path bukti mentahnya. Jangan hanya merujuk 0xKonde tanpa memenuhi item
   wajib program.

### Snapshot aturan program yang sudah dicek (30 Des 2026)

| Program | Policy lokal (sha256) | Aturan laporan kunci |
|---|---|---|
| KyberSwap | `/Users/dexa/OpenBot/Shared/kyberswap-001-validation-2026-12-30/evidence/priorart/kyber_bug_bounty_program.md` (`e089549b06819f1b17fd31471bf3f3418824f3da43776617c776da0fceaa5b7d`) | Kanal email `security@kyber.network`. Wajib "Include: A short title and summary of the issue; The affected asset, such as a contract address and chain, a URL or a system; Step-by-step instructions to reproduce the issue; The impact, including what an attacker could do and how much value is at risk; Your contact details". "For High and Critical findings, include a runnable Foundry proof of concept (PoC)." "Fully AI-generated reports are not considered." Test hanya local fork/testnet. |
| Conflux (Confura) | `/Users/dexa/OpenBot/Shared/confura-001-validation-2026-12-29/evidence/policy/policy_readme.txt` (`e23d73f46e1be7e511028ac15e5d4944860118e793fc276658da0bc9b228cbe4`) | Kanal resmi GitHub private vulnerability reporting (`Conflux-Chain/confura/security/advisories/new`); "Please submit vulnerability reports through GitHub, not by email." "One Issue per Report". "Every report must include a PoC that you have run yourself, the affected version or commit, and the actual impact." "You may use AI tools, but you must verify the result yourself before submitting." Mulai 1 Jan 2027 pindah ke `bounty.conflux123.xyz`. |

## 1. Template wajib laporan utama (`report.md` / body email)

Urutan field persis, satu field sekali jalan, tanpa basa-basi pembuka:

```markdown
Title: [Class] in [endpoint] allows [actor] to [impact] [scope]

## Summary
2-3 kalimat, orang pertama ("I found ..."), kalimat pertama = impact.

## Steps To Reproduce
1. Langkah bernomor, request/command verbatim, output mentah verbatim.
2. ...
3. ...

## Supporting Material
- File bukti + path + sha256, control test, artefak pendukung.

## Impact
Dampak terukur (angka, jumlah, nilai). Jujur untuk batas produksi.

## Severity
CVSS 4.0 <skor numerik> (<vector>). Provisional. Kutip band vendor persis.

## Suggested Fix
1 kalimat, spesifik dan bisa langsung diterapkan.
```

## 2. Judul

Formula: `[Class] in [endpoint] allows [actor] to [impact] [scope]`.

- Contoh baik (0xKonde): `[Sensitive data exposure] in sell.peddle.com server-rendered HTML allows a reader of one page to take over a seller account persistently`.
- Contoh jelek: `IDOR vulnerability found`.
- Wajib memuat kelas bug, endpoint, aktor, dampak, dan cakupan. Hindari tanda kurung siku kosong/generik.

## 3. Summary

- 2-3 kalimat.
- Orang pertama, kalimat pertama langsung impact: "I found that ...", "I was able to ...".
- Sebut akar penyebab singkat dan batas nyata (kalau ada precondition), jangan menyembunyikannya.
- Larangan: basa-basi ("I hope this helps"), "possibly/maybe", klaim tanpa ukuran.

## 4. Steps To Reproduce

- Langkah bernomor, bisa diikuti orang lain tanpa menebak.
- Raw request/response, command, dan output ditempel **verbatim** (bukan diringkas, bukan parafrase).
- Web2: minimal 2 akun sendiri (attacker + victim) atau bukti state perubahan; control-test wajib.
- Web3/smart contract: command read-only RPC, block, chainId, tx hash / output exact; Foundry command + output mentah; control-test (caller lain revert, deadline lewat revert, dsb).
- Kalau output panjang, kinclong kunci verbatim di laporan utama dan simpan file mentah lengkap di `attachments/` + `poc-reproduction.md`; sebut path dan sha256.

## 5. Supporting Material

- Daftar file bukti nyata yang ada di lampiran, dengan path relatif dan sha256 untuk file utama.
- Control-test (perilaku default / pembanding yang membuktikan bukan by-design).
- Manifest `SHA256SUMS.txt` yang sudah diverifikasi (contoh: `entries 106 OK 106 BAD []`).
- Jangan mencantumkan file yang tidak ada di paket.

## 6. Impact

- Terukur: berapa user, jenis data, jumlah uang, persentase, atau angka PoC.
- Pisahkan dampak mekanisme (layer router/kontrak) dari dampak produksi yang terbukti.
- Jangan overclaim. Kalau precondition hanya bisa dicapai operator/vendor, tulis eksplisit dan turunkan severity.
- Untuk Web3: bedakan `CONFIRMED-GO` (mekanisme), `CONFIRMED-LOW (vendor discretion)`, `NEEDS-EVIDENCE`, `REFUTED`.

## 7. Severity

- Wajib ada **angka numerik CVSS** (bukan hanya vector), dihitung dengan tool/library (mis. `@pandatix/js-cvss` 0.4.4 di `/private/var/folders/93/yn8h0ylj4tn60nmq57hqmvrm0000gn/T/opencode/cvss-work`), lalu tulis vector lengkap.
- Tulis `provisional` dan alasan band.
- Satu angka kanonik di semua file (report, email, README, DB/notes). Tidak boleh beda antar file.
- Kutip band reward vendor persis dari halaman policy.
- CVSS 4.0: tulis skor base (`CVSS-B`) dan skor dengan Exploit Maturity (`CVSS-BT` dengan `/E:P`) bila metrik itu dipakai.
- Tanpa bukti live untuk precondition, label `STATIC-ONLY / PRECONDITION UNPROVEN` dan jangan pasang High/Critical.

## 8. Suggested Fix

- 1 kalimat, spesifik, langsung bisa diterapkan (fungsi/parameter/lokasi).
- Untuk smart contract boleh menyebut alternatif implementasi singkat dalam satu kalimat.

## 9. Gaya bahasa (0xKonde §11.7)

- Humanize, first-person, active voice: "I found", "I was able to".
- Larangan kata: em-dash (`—`), `leverage`, `seamless`, `ensure`, `robust`, `cutting-edge`. Kalau ada, hapus.
- Tanpa basa-basi pembuka, tanpa emoji, tanpa banner ASCII, tanpa tanda tangan panjang.
- Tulis angka, alamat, hash, dan path apa adanya.
- Bahasa Inggris untuk laporan vendor (kecuali vendor berbahasa lain).

## 10. Panjang

- Target laporan utama (report.md dan body email): **< 600 kata** (dihitung `wc -w`), mengikuti contoh 0xKonde (560 dan 475 kata).
- Detail panjang (semua test, raw output lengkap, tabel metrik, prior-art, batasan) masuk `poc-reproduction.md` dan `attachments/`; laporan utama menunjuk ke file itu.
- Kalau tetap lebih dari 600 kata karena template vendor (mis. GHSA form dengan field terpisah), pangkas Summary/Impact ke bahasa 0xKonde dan catat alasan di `verification.md`.

## 11. Struktur paket draft

```
reports/<Finding>/
  report.md            <-- laporan utama, format 0xKonde, < 600 kata
  email.txt            <-- body email dengan struktur 0xKonde (To/Subject di 2 baris pertama)
  poc-reproduction.md <-- reproduksi lengkap + raw output + honesty notes
  attachments/        <-- raw log, script, source, output (verbatim)
verification.md       <-- baris Skill/Fase/Blocked-by-policy + bukti verifikasi
README.md             <-- status, hash, mapping
SHA256SUMS.txt        <-- manifest semua file paket, diverifikasi
zip/<finding>-attachment.zip
```

- `report.md`, `email.txt`, dan `poc-reproduction.md` disinkronkan: angka, sha256, output, severity identik.
- Setelah mengubah file, pakai ulang `zip`, lalu perbarui `SHA256SUMS.txt` dan baris hash di `README.md`.

## 12. Tambahan tim yang tetap berlaku (quality gates 25 Des 2026)

Dokumen ini melengkapi `/Users/dexa/OpenBot/Shared/bbp-quality-gates-2026-12-25.md`, bukan menggantikannya:

- `verification.md` / laporan internal tetap diawali `Skill: <nama persis>`, `Fase covered: ...`, `Blocked-by-policy: ...`, `skill diload sebelum aksi pertama: ya`.
- Prior-Art Gate: PR open/closed/merged semua branch, issue, changelog, audit publik, GHSA, klausul ineligibility vendor; simpan command + output mentah.
- Live Precondition Gate: bukti precondition attacker nyata; kalau belum, `STATIC-ONLY / PRECONDITION UNPROVEN` tanpa High/Critical.
- Evidence Pack: raw log asli, request log, `SHA256SUMS.txt` terverifikasi, semua file yang dirujuk ada, tanpa internal draft lama, tanpa secret/placeholder.
- Larangan: tidak ada submit/email ke vendor sebelum approval eksplisit user via `openbot.ask_ui`.
- Email laporan memakai pengirim `erulbathory@gmail.com`; akun tester memakai `dexaandriana@gmail.com` / `azminaranda@gmail.com`.
- Lampiran PoC/transkrip mentah diverifikasi tidak terpotong (ukuran, hash, baris akhir) sebelum email dikirim.
- Policy KyberSwap: "Fully AI-generated reports are not considered" — laporan tetap perlu review manual user.

## 13. Checklist 60 detik sebelum approval

- [ ] Aturan resmi program sudah dibaca, salinan mentah + URL + tanggal + sha256 tersimpan, semua item "Include"/field wajib program tercakup (tabel pemetaan di verification.md)
- [ ] Judul memakai formula `[Class] in [endpoint] allows [actor] to [impact] [scope]`
- [ ] Summary 2-3 kalimat, kalimat pertama = impact, first-person
- [ ] Steps To Reproduce bernomor, request/command + output verbatim
- [ ] Supporting Material: semua file yang dirujuk ada + sha256 + control test
- [ ] Impact terukur, batas produksi jujur
- [ ] Severity: angka CVSS numerik + vector, provisional, band vendor dikutip persis
- [ ] Suggested Fix 1 kalimat
- [ ] Total kata report.md < 600 (atau alasan tertulis di verification.md)
- [ ] Tanpa em-dash, `leverage`, `seamless`, `ensure`, `robust`, `cutting-edge`, emoji, banner
- [ ] Angka/hash/severity sama di report.md, email.txt, README, DB
- [ ] `SHA256SUMS.txt` diverifikasi (`OK` semua, exit 0)
- [ ] Zip dibangun ulang dan isinya cocok dengan file di disk
- [ ] Belum ada submit/email sebelum approval user

## 14. Contoh penerapan pertama

F1 KyberSwap `KSBridgeRouter.ksExecute()` di `/Users/dexa/OpenBot/Shared/kyberswap-001-report-2026-12-30/reports/F1_KSBridgeRouterReplay/` direvisi ke format ini pada 30 Des 2026 (draft, belum dikirim). CVSS v4.0 F1 = 2.3 (`CVSS-B`) / 1.3 (`CVSS-BT` dengan `E:P`), vector `CVSS:4.0/AV:N/AC:L/AT:P/PR:L/UI:N/VC:L/VI:L/VA:N/SC:N/SI:N/SA:N/E:P`.
