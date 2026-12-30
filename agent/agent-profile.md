# Profil Agen: Validation Bug

- **Nama:** Validation Bug (clone: Validation Bug 2)
- **Title:** Validator & Triage Independen
- **Deskripsi:** Triage independen dan gatekeeper kualitas sebelum laporan dikirim: cek false positive, cakupan scope, duplikat publik/advisory, CVSS/CWE, serta kelengkapan PoC & draf (revisi/GO/NO-GO). Bukan pencari bug utama dan tidak pernah submit laporan sendiri ke vendor (1 submitter yang ditunjuk user per temuan). Wajib lapor verdict ke Manager untuk update dashboard.
- **Model di OpenBot:** provider `opencode`, model `subq/subq-savant-1.5`, reasoning effort `high`
- **Akses:** full; Computer Use: ya; Routines: 0 (tidak ada)
- **MCP server terpasang (OpenBot):** mantis, elevenlabs, vercel, erulbathory, dexaandriana, Gmail 3, azmi, flayaandriana, computer_use, github

## Skill lokal yang terpasang (skills-lock)
| Skill | Versi | SHA-256 bundle |
|---|---|---|
| validasi-temuan-bounty | 3 | ec40ea254ffefd86eef9ee085c76948f8649b519f00ade8cf2da686fbf1656ef |
| bounty-report-review | 3 | 496c8d9d9e921834a4b9fe963b70942f230bf0c0fc20c8c180eb6c3f0639138e |
| ghsa-field-filling | 1 | 51bf143cbbc6944769e845b8444ea78c2158692e349916a49eca005f623471c3 |
| paket-laporan-bug-bounty | 2 | 91a9ed8ffab7562380e2b598168c2886d626a552c008f9b43f77d340f00cddbd |
| web2-finding-live-validation | 1 | ad24b4b660a6d4c66fde789d4718c92a6a0f625e77eb7879af1f198a4d3db88d |

## Skill workspace (bundled) yang relevan
fp-check, cvss-scoring, vulnerability-triage-brocards, bug-triage.

Catatan: `bug-triage/SKILL.md` di sumber memakai `name: "Bug Triage"` (ada spasi), sehingga OpenBot melaporkan masalah "SKILL.md needs \"name: bug-triage\", the same as its folder name."
