# Intake decision: ngindo adaptasi bahasa Indonesia (trial)

Catatan keputusan saja. Berkas ini tidak memuat kode skill, dan kode yang
diaudit tidak dijalankan di repo ini.

## Sumber

- Repo pola: https://github.com/satyakwok/ngindo
- Commit terpin: `dfce1e095e228f5633611068efe2544864ce85e2`, versi v1.1.0.
- Lisensi dari file LICENSE: MIT, Copyright (c) 2026 satyakwok and Ngindo
  contributors.
- Intake: issue #24 di repo ini, tanpa label.
- Subset yang dibaca dan di-scan: 30 file `skills/ngindo` pada commit
  terpin di atas. Installer, evals, dan script pengembang dikeluarkan dari
  adopsi dan tidak dijalankan.
- Hash SHA-256 subset terverifikasi cocok 30/30 sebelum scan:

```text
395c90845672c200e16d45da848901e750d85a7555f0aecb1bd2b57dabb25739  ./LICENSE
26883284812c98b19394cc2e469f93329b66736a61cd0997d581ad380de603fa  ./SKILL.md
ec9c3e6a97e3837c9f5c0c8d4f9191282a099b5e24b4bdc3657bf61223f4cdff  ./gaya/academic.md
39b1f37627939d48c44ca1bd4cdb7c861cb5ba2d1a85589e57e56bb62b371627  ./gaya/custom.md
b752dc7a11f40164c2aa32b26fc0f51b68b2beb1b82ab48b7a614ba233614867  ./gaya/developer.md
fe40fa19516cce5688c11c817cc02853025e0c2a49e6e9c53dc4d48347b73f01  ./gaya/gaul.md
aa28da162aa846904cef304092bf264528c4c18883b57b05483db12a3647efa2  ./gaya/humor.md
e34d356def2c2d51cb9a7949807e7df93beb3d4cd89bbc8f49cdb244f37cc918  ./gaya/jakarta.md
c46875cd954535e84aa545d1b648192179d6645bf69eff76323eb082e13cfd52  ./gaya/jaksel.md
fec348ce8d56596f63fe4c8e8e00fd27d116c83cb9c664bf4bda3a69e138a3d6  ./gaya/jualan.md
3a6c5116866e8f8bfcb9ffcb017b08c8f943f649c965a5aceb8e97ae02896bad  ./gaya/kbbi.md
2ea2b887dae51b491cb48a16838272aca1ba34db8baf95508dd72c9f62482a43  ./gaya/professional.md
1a6609b5ada153b4f822a948f3661b68637d891bdd129ca3c27a3ce5c1ccc02e  ./gaya/slow.md
dcf983a38b4528276afed44ce9b9bcd7f8df4e63c93ae4f378d9675271b633be  ./gaya/sopan.md
0101c24b337350eff1c3702133591925ee05838397bf2b826f392df442ac6fa8  ./gaya/storytelling.md
2a9687ea7c72869cd8f67a0d12d4ced11c5071e28b0e57a613f019232f064ce1  ./rujukan/bidang.md
4e82b2f655a72bd84431f9b45ad4275b45d6d720dd6845ed8749f06e03fd3491  ./rujukan/daerah/batak.md
2e5151c738556f90e8a0b7f7b8f36547a235517ec10a28db21b903034ae8c1fd  ./rujukan/daerah/betawi.md
1156a1785d5aad34356de7c9edd1212b47476a72d4fbaf2c9b88595292fdcc0e  ./rujukan/daerah/index.md
ba2c93ab172c95e69c82550beb6c05bf036f63f26fe0a2934e0a1aca1ced0c0a  ./rujukan/daerah/indonesia-timur.md
6cd3cf504232e852b2490cd24ad1b20d28d401977e1b6a13b951f7e0f05966b3  ./rujukan/daerah/jawa.md
e857b4194630d84fc0acf7d50543ae6209c52829ce4da6b30ade0c7ecfb1b9ac  ./rujukan/daerah/melayu-riau.md
55dd20de4b31e93ee4b48c2e272d65fabaaf81d0fd0561941c7db45fa6e54bab  ./rujukan/daerah/minangkabau.md
4409896bf0ab7141252d77999cb04e656c59c0826b4099452165f4aec0658941  ./rujukan/daerah/sunda.md
fdda9fa46d66cdcc35bf71a325801f75a9ea437a147631d2b8cac6d0820d881d  ./rujukan/kata-baku.md
16004530d3b185382e9543b47b3c16db4bde49e4a6d415d15b44d62aad130920  ./rujukan/pragmatik.md
e30bddd19ca70f96830ad723931b74f9b98bf0e511c9f7ea007fafeadd7fd361  ./rujukan/slang.md
1e008392ff7146c3f8a0fef3ceba3a86a4152ca4b8f919efe41355bec55a1ba4  ./terjemah.md
1884dac7113b1106434d10779f1b98aaf58b4513adc8543b2c71f10dfe093330  ./terjemah/en-id.md
8bf6dfc23620ec9bbc3ccd662bb5be5dc3084d27757802bb03e4d02e278194fb  ./terjemah/id-en.md
```

## Hasil scan

Scanner SkillSpector terpin
`NVIDIA/SkillSpector@c41a67a6e4a1832d0af964e4880f3f930863f602`
(self-report v2.14.0), lingkungan disposable yang dihapus sesudahnya,
mode `scan --no-llm --format json --fail-on-incomplete`. Owner menyetujui
menjalankan scanner disposable ini pada 2026-12-30. Persetujuan itu bukan
persetujuan install dan bukan persetujuan menjalankan kode Ngindo.

- Scan subset 30 file: skor 0/100, LOW, SAFE, temuan maksimum NONE,
  0 temuan, cakupan 100 persen, 30/30 terinspeksi penuh, analisis lengkap,
  exit 0.
- Scan ulang draft adaptasi orisinal 2 file: skor 0/100, LOW, SAFE, temuan
  maksimum NONE, 0 temuan, cakupan 100 persen, 2/2 terinspeksi penuh,
  analisis lengkap, exit 0.
- Ambang merah owner adalah CRITICAL/HIGH, analisis tidak lengkap, atau
  scan gagal. Kedua scan tidak melewati ambang itu. Scan adalah bukti,
  bukan vonis aman.

## Draft adaptasi yang diputuskan

Draft orisinal `bahasa-indonesia-arighi` di staging lokal, belum terinstall,
ditulis ulang untuk Arighi dan bukan salinan teks Ngindo. Hash SHA-256:

- `SKILL.md` `cd1e2887ae5b5eb0417812069335662360abd356b33b1586c7984bb51692cdb1`
- `SOURCE.md` `2c44a2e588ffc8060ccff87605c175d3acf6b016eda9ca8e86b02a7f4ece7067`

Isi draft: pemilihan register menurut penerima dan tujuan, mode eksplisit
owner mengalahkan otomatis, konflik mode dimenangkan pilihan terakhir,
menjaga fakta, angka, negasi, syarat, dan kewajiban, tidak menyanggupi hal
yang belum diputuskan owner saat menulis atas namanya, hasil siap pakai
tanpa pengantar bertele-tele, dan cek akhir sebagai penerima.

Mode inti: developer, professional, sopan, kbbi. Mode pendukung terbatas:
slow, jualan, storytelling, academic. Mode jakarta, jaksel, gaul, dan
humor hanya atas permintaan eksplisit owner. Mode custom hanya dari contoh
tulisan owner sendiri atau dengan izin tertulis pemilik gaya.

Aturan keras owner berada di atas semua mode: tidak pernah tanda pisah
panjang dalam tulisan apa pun, bahasa mengikuti bahasa owner, kata kasar
hanya atas permintaan eksplisit owner, rujukan bahasa daerah yang belum
terverifikasi dilabeli belum terverifikasi dan tidak jadi dasar jawaban
pasti, Bocil Kepo bukan konten anak, caption dan publikasi tetap
persetujuan per posting dengan media, caption persis, akun, waktu WIB, dan
status label AI, serta tidak mengarang pengalaman, data, atau sumber.

Rollback trial adalah menghapus folder skill hasil install.

## Keputusan

Owner merge PR ini = persetujuan install trial draft adaptasi ter-hash di
atas saja, dengan batas dan aturan keras di dalamnya. Tidak merge = tidak
install. Merge tidak menyetujui adopsi subset Ngindo apa adanya, installer
repo sumber, atau perubahan gaya bicara di luar draft trial ini.
