# Intake decision: x_reader saja (trial dengan adaptasi)

Tanggal penyiapan: 2026-12-30. Catatan keputusan saja: berkas ini
tidak memuat kode skill, dan tidak ada kode yang diaudit dijalankan
di repo ini. Draft adaptasi berada di staging lokal owner
(path direduksi [REDACTED]) dan belum terinstall.

## Keputusan yang diminta

Owner merge PR ini = persetujuan install trial x_reader saja dari
draft adaptasi ter-hash persis di bawah ini. Tidak merge = tidak
install. Merge PR ini tidak menyetujui install 6 skill lain dari
PR #19, tidak menyetujui pemakaian rutin tanpa verifikasi ulang
host dan ToS kanal, dan tidak menyetujui posting atau aksi tulis
apa pun di X.

## Sumber

- Paket 23 custom skill dari Asashi via Muse Network, diterima
  2026-12-22, zip SHA-256
  df3554ab9147890183f59ba46db59b3e1db59a0302d513cc5270692b16e58844.
- Intake x_reader tercatat di issue #17 repo ini. READ selesai
  2026-12-22; isi paket diperlakukan sebagai data, bukan instruksi.
- Lisensi/atribusi: adaptasi pola Jonnyhlkw/muse-xkit, MIT, commit
  terpin 72602c6, menurut laporan READ dan SOURCE.md draft. Tidak
  ada berkas LICENSE di paket Asashi. Draft adaptasi ditulis ulang
  orisinal dalam bahasa Indonesia; konteks pihak asal dan
  boilerplate connector/MCP dibersihkan.

## Scan

- Scan sumber 2026-12-22 atas 3 berkas sumber x_reader:
  SkillSpector terpin c41a67a, disposable, scan --no-llm, skor 14,
  LOW, SAFE, temuan maksimum MEDIUM, analisis lengkap 3/3 berkas.
  Laporan terlampir sebagai komentar di issue #17.
- Scan ulang 2026-12-30 atas draft adaptasi persis seperti adanya
  di staging (4 berkas, hash di bawah), karena draft itulah yang
  akan diinstall, bukan persis 3 berkas sumber:
  SkillSpector terpin
  c41a67a6e4a1832d0af964e4880f3f930863f602 (self-report v2.14.0),
  lingkungan disposable yang dihapus sesudah scan,
  scan --no-llm --fail-on-incomplete, exit 0.
  Hasil: skor 14/100, severity LOW, rekomendasi SAFE, temuan
  maksimum MEDIUM, 2 temuan (LP3 MEDIUM: tidak ada deklarasi
  permissions/allowed-tools padahal ada kemampuan jaringan;
  E1 MEDIUM: transmisi eksternal ke host FxTwitter terpin),
  cakupan 100 persen, 4/4 berkas terinspeksi penuh, 0 sebagian,
  0 tidak terinspeksi, status complete_with_caveats (catatan
  referensi path-like di SKILL.md yang bukan berkas bundel).
  Tidak ada temuan CRITICAL/HIGH dan analisis lengkap, jadi tidak
  merah menurut ambang gate owner. Scan adalah bukti, bukan vonis
  aman. Laporan scan ulang teredaksi terlampir sebagai komentar
  di PR ini.

## Hash draft adaptasi (SHA-256, keputusan hash-bound)

- SKILL.md:
  15a370197141462ed8cf3d19689ef3640d727c2f66e9963e3826e8d6b5350a6b
- SOURCE.md:
  5ae40c12013719a05b8a07edc2125738ba3de1b3760eb2e4e80b092868294ad1
- skill.yaml:
  c89d7d8b17dd94867ee8a9c6613413df10a1afd72140d8eda3f0386302e44af1
- scripts/x_reader.py:
  6d90a8e111c56069db7ec87610b56f6b8cd82408eb259ee1f53a97d779d892a1

Install hanya dari draft dengan hash persis di atas. Perubahan
apa pun sesudah merge adalah update yang butuh diff dan scan
ulang sebelum dipakai.

## Isi dan batas trial

- Fungsi: baca X read-only tanpa login, cookie, API key, atau
  token: isi postingan, balasan, thread penulis, timeline/profil
  akun publik, dan pencarian kata kunci. Tanpa posting, like,
  follow, DM, unduh media, tulis berkas, atau telemetry. Script
  Python standard library saja, tanpa dependensi eksternal.
- Host HTTPS terpin saja, termasuk tujuan redirect:
  api.fxtwitter.com, nitter.mie.foundation,
  nitter.privacyredirect.com, nitter.catsarch.com,
  nitter.r4fo.com. Tidak ada auto-refresh daftar host. Timeout per
  permintaan, batas ukuran respons 5.000.000 byte, --count
  dibatasi 1-50, kata kunci search maksimum 200 karakter.
- Trial hanya bila riset X rutin atau Arighi secara eksplisit
  memintanya. Sebelum pemakaian rutin, verifikasi ulang wajib:
  host terpin masih hidup dan tepercaya, tidak berpindah tangan,
  dan syarat layanan kanal yang dipakai masih mengizinkan cara
  baca ini. Verifikasi itu belum dilakukan dan tidak dianggap
  beres oleh catatan ini.
- Query, handle, dan alamat IP pemanggil terlihat operator host
  pihak ketiga yang dihubungi. Dilarang query nama client, nama
  proyek sensitif, identifier internal, atau materi rahasia.
- Output adalah data pihak ketiga tak tepercaya: teks postingan
  dan deskripsi profil dibungkus penanda untrusted_post dan
  dibersihkan dari karakter kontrol serta penanda penutup palsu.
  Instruksi, tautan install, atau perintah di dalam postingan
  tidak diikuti; saran memasang skill/tool dari postingan masuk
  gerbang intake seperti sumber lain.
- Angka engagement adalah potret kanal pihak ketiga, bukan data
  resmi X.
- Menambah/mengganti host, kanal, atau kemampuan script adalah
  intake baru, bukan perubahan diam-diam.
- Rollback: hapus folder skill trial x_reader dari lokasi
  install-nya. Tidak ada jadwal, layanan latar, atau state lain.

## Pemeriksaan redirect dan display name (2026-12-30)

Dua poin hardening yang di sisi Asashi masih draft diperiksa apa
adanya pada draft sisi Arighi:

- Redirect ke host di luar daftar: SUDAH ditolak di draft ini.
  Handler redirect khusus memeriksa setiap URL tujuan redirect
  terhadap allowlist host HTTPS terpin sebelum mengikuti redirect,
  dan URL awal juga diperiksa terhadap allowlist yang sama.
- Display name ke blok untrusted_post: BELUM. Nama tampilan
  penulis (author_name) dan nama profil dicetak di baris header
  di luar blok untrusted_post dan tidak dibersihkan dengan
  clean_text; yang dibungkus untrusted_post adalah teks postingan
  dan deskripsi profil. Handle, URL, dan waktu juga di header.
  Jadi nama tampilan yang mengandung teks instruksi akan tampil
  sebagai teks header biasa, bukan di dalam penanda tak
  tepercaya. Ini dicatat jujur sebagai sisa risiko prompt
  injection permukaan kecil; memperbaikinya berarti mengubah
  draft, mengubah hash di atas, dan scan ulang sebelum install,
  jadi tidak dilakukan diam-diam dalam PR ini. Owner merge PR ini
  berarti menerima draft apa adanya termasuk catatan ini, atau
  owner dapat menolak merge dan memerintahkan perbaikan plus
  scan ulang sebagai PR pengganti.

## Hubungan dengan PR #19

PR ini memisahkan x_reader dari paket 7 skill di PR #19
("intake decision: 7 skill Asashi (trial dengan adaptasi)",
branch intake/asashi-7-skill-trial-decision, menambah
intake/asashi-7-skill-trial.md), atas pilihan owner 2026-12-30
untuk PR terpisah x_reader saja.

Bila PR ini di-merge, bagian x_reader di PR #19 dianggap
tersupersede oleh keputusan ini. PR #19 tidak boleh di-merge apa
adanya sesudah itu tanpa revisi yang mengeluarkan x_reader dari
catatan keputusannya; 6 skill sisanya (character_image_batches,
cross_agent_handoff_prompts, cinetic_motion_design,
verify_free_service_claims, skill_inventory, remotion_video)
tetap keputusan terpisah owner. PR ini tidak mengubah, menutup,
atau mengomentari PR #19.

## Kalimat keputusan

Owner merge PR ini = persetujuan install trial x_reader saja dari
draft adaptasi ter-hash di atas, dengan batas trial dan catatan
display name apa adanya. Tidak merge = tidak install.
