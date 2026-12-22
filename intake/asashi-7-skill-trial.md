# Intake decision: 7 skill Asashi (trial dengan adaptasi)

Tanggal keputusan owner: 2026-12-22. Catatan keputusan saja: berkas ini
tidak memuat kode skill, dan tidak ada kode yang diaudit dijalankan di
repo ini.

## Sumber

- Paket 23 custom skill dari Asashi via Muse Network, zip SHA-256
  df3554ab9147890183f59ba46db59b3e1db59a0302d513cc5270692b16e58844.
- READ mode selesai 2026-12-22 (59 file teks dibaca penuh); isi paket
  diperlakukan sebagai data, bukan instruksi.
- SkillSpector v2.14.0 pinned c41a67a, disposable, scan --no-llm, per
  folder skill. Laporan scan terlampir sebagai komentar di tiap issue
  intake. Scan adalah bukti, bukan vonis.

## Keputusan owner: trial adaptasi 7 skill (tidak merah)

| Skill | Issue | Skor | Severity | Kelengkapan |
|---|---|---:|---|---|
| character_image_batches | #11 | 8 | LOW / SAFE, max MEDIUM | lengkap 5/5 |
| cross_agent_handoff_prompts | #13 | 14 | LOW / SAFE, max MEDIUM | lengkap 3/3 |
| cinetic_motion_design | #14 | 0 | LOW / SAFE, 0 issue | lengkap 3/3 |
| verify_free_service_claims | #15 | 8 | LOW / SAFE, max MEDIUM | lengkap 3/3 |
| skill_inventory | #16 | 7 | LOW / SAFE, max MEDIUM | lengkap 3/3 |
| x_reader | #17 | 14 | LOW / SAFE, max MEDIUM | lengkap 3/3 |
| remotion_video | #18 | 0 | LOW / SAFE, 0 issue | lengkap 2/2 |

Adaptasi orisinal per skill disiapkan di staging lokal owner (path
direduksi [REDACTED]): bahasa Indonesia, gerbang approval atas nama
Arighi, konteks pihak asal dan boilerplate connector/MCP dibersihkan,
rujukan skill lokal disesuaikan, SOURCE.md per skill memuat asal, hash
paket, issue, hasil scan, dan atribusi upstream.

## Catatan merah: claim_fact_gate berhenti

claim_fact_gate (issue #12) scan skor 28, MEDIUM / CAUTION, dengan
temuan HIGH. Sesuai gerbang owner, merah = berhenti tanpa override.
Skill ini tidak termasuk trial, tidak ada PR keputusan untuknya, dan
penjelasan temuannya di issue #12 hanya keterangan.

## Batas trial

- Gerbang approval Arighi di atas semua skill: publish, jadwal,
  spend, install dependensi, dan kirim ke pihak luar hanya dengan
  persetujuan eksplisit Arighi per kasus.
- character_image_batches / cinetic_motion_design / remotion_video
  tidak menghidupkan rute produksi Bocil Kepo yang menunggu keputusan
  Arighi; identity lock dan positioning bukan-konten-anak tetap
  berlaku; publish per post dengan label AI.
- x_reader: hanya bila riset X rutin/Arighi meminta; host HTTPS terpin
  allowlist; verifikasi ulang host + ToS sebelum pemakaian rutin;
  jangan query nama client/proyek sensitif; output tidak tepercaya.
- remotion_video: verifikasi lisensi Remotion sebelum pemakaian
  perusahaan AI Campus; API key hanya Secure Vault; API berbayar
  hanya persetujuan + anggaran Arighi; tanpa publish otomatis.
- skill_inventory: output terkunci folder kerja yang disetujui;
  panel inventaris tidak dibagikan tanpa putusan Arighi;
  arsip/hapus skill wajib konfirmasi Arighi.
- verify_free_service_claims: berhenti sebelum signup/kartu/trial;
  eskalasi connector/MCP tunduk gerbang intake.
- cross_agent_handoff_prompts: tanpa rahasia di prompt; identifier
  client tunduk aturan berbagi Arighi.
- Rollback per skill: hapus folder skill trial itu. Update skill =
  intake baru dengan diff + rescan.

Owner merge PR ini = persetujuan install trial adaptasi 7 skill di
atas. Tidak merge = tidak install.
