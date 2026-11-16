<p align="center">
  <img src="assets/logo.svg" alt="Indonesian Scholarly Writing" width="640">
</p>

# Indonesian Academic Writing

Skill untuk **menulis dan menyunting isi akademik dalam bahasa Indonesia**: kalimat yang tepat, paragraf yang utuh, argumentasi berbukti, serta hubungan antarbagian yang jelas. Dapat dipakai hanya untuk parafrasa satu paragraf maupun pendampingan makalah, laporan, proposal, skripsi, tesis, disertasi, dan artikel dari bahan awal sampai revisi akhir.

Versi **0.2.0**. [GitHub Releases](https://github.com/azkadani214/indonesian-academic-writing/releases) · [Riwayat versi](CHANGELOG.md) · [Indeks panduan](skills/indonesian-academic-writing/references/INDEX.md)

Instruksi tetap berbahasa Indonesia agar mudah ditelaah. Struktur umum dan profil kampus mendukung penulisan isi; **templat serta ketentuan tugas pengguna menentukan format akhirnya**.

## Pasang skill

```bash
npx skills add azkadani214/indonesian-academic-writing --skill indonesian-academic-writing
```

Pilih agen melalui menu, atau tambahkan `-a codex`, misalnya. CLI [skills](https://github.com/vercel-labs/skills) memasang paket berformat [Agent Skills](https://agentskills.io/specification). Versi Node.js mengikuti persyaratan CLI. Kemampuan membuka dokumen, menelusuri sumber, menghitung, dan mengekspor berkas mengikuti alat agen yang digunakan.

## Pilih pekerjaan yang diperlukan

| Kebutuhan | Bantuan |
| --- | --- |
| Kalimat | Tata bahasa, predikasi, diksi, ambiguitas, kehematan, ejaan |
| Paragraf | Gagasan utama, bukti, penjelasan, pola deduktif/induktif/campuran, fungsi eksposisi atau argumentasi |
| Kohesi dan koherensi | Kata rujukan, istilah, penghubung, urutan gagasan, lompatan penalaran |
| Argumentasi | Klaim, bukti, alasan penghubung, pembanding, alternatif, batas, implikasi |
| Penyuntingan | Koreksi ejaan, kalimat, paragraf, alur, atau telaah substansi sesuai cakupan |
| Parafrasa, ringkasan, sintesis | Makna dan atribusi terjaga; tidak sekadar mengganti sinonim |
| Bagian naskah | 34 modul fungsi bagian, dari judul sampai lampiran; setiap bagian dapat dikerjakan sendiri |
| Buku dan dokumen sendiri | Pembacaan PDF, DOCX, pindai, atau format lain melalui pembaca yang tersedia; catat lokator dan keterbatasan |
| Data dan visual | Tabel, grafik, diagram, foto, persamaan, sumber, serta konsistensi angka |
| Sitasi dan pedoman | Verifikasi metadata/isi, pemformatan, penyesuaian lokal, serta profil institusi berdasarkan versi |

[Pilihan fitur](skills/indonesian-academic-writing/references/writing/task-options.md) menjelaskan parameter tindakan, unit, fungsi, pola, ragam, kedalaman, panjang, dan keluaran. Parameter ditulis dalam bahasa biasa; tidak perlu mengisi semuanya.

> Gunakan indonesian-academic-writing. Parafrasakan paragraf ini saja, formal akademik Indonesia, panjang setara. Pertahankan angka, sitasi, negasi, dan batas klaim.

> Buat dua paragraf pembahasan dari temuan ini. Jelaskan arti hasil, hubungannya dengan sumber yang saya lampirkan, dan keterbatasannya. Jangan menambah data.

> Perbaiki koherensi tiga paragraf latar belakang ini. Tunjukkan lompatan gagasan dan revisinya tanpa mengubah bagian lain.

> Bantu saya mulai menulis dari topik dan buku PDF ini. Susun fokus, kebutuhan bukti, dan draf bagian yang sudah dapat didukung sumber.

## Perintah terarah

Tersedia **89 perintah** dalam [katalog](skills/indonesian-academic-writing/references/commands.md), termasuk `/buat-paragraf`, `/sunting-kalimat`, `/sunting-paragraf`, `/cek-kohesi`, `/cek-koherensi`, `/parafrase-akademik`, `/susun-argumentasi`, `/sintesis-sumber`, `/buat-pembahasan`, `/buat-simpulan`, dan `/baca-sumber`.

Instalasi skill melalui `npx skills add` **tidak otomatis memasang seluruh pintasan**. Adapter native tersedia untuk Claude Code dan OpenCode. Unduh/klon repositori atau paket **toolkit** dari Releases, lalu jalankan dari akar toolkit:

```bash
python scripts/install_commands.py --agent claude-code --target "../proyek-tulisan" --dry-run
python scripts/install_commands.py --agent claude-code --target "../proyek-tulisan"
```

Ganti agen menjadi `opencode` jika diperlukan. Target harus direktori proyek yang sudah ada. Pemasang menyalin perintah dan skill secara lokal, tidak memakai jaringan, dan menolak benturan berkas berbeda secara bawaan. [Petunjuk pemasangan dan pembaruan](docs/COMMANDS.md).

Pada agen tanpa adapter native, gunakan nama skill dan instruksi dalam bahasa biasa. Tidak ada klaim semua agen mendukung slash command yang sama.

## Pedoman perguruan tinggi

[Profil versi](skills/indonesian-academic-writing/references/institutions/INDEX.md) tersedia untuk ITS 2022, UM 2017, FEB UGM 2016, UI 2017, dan Polinema D-III Teknik Listrik 2022. Draf ITS 2021 disimpan sebagai arsip pembanding. Profil mencantumkan sumber resmi, lokator halaman, cakupan, dan status verifikasi; jangan menganggap seluruhnya versi terbaru. UB dilewati sesuai keputusan pemilik.

Contoh: `/pilih-pedoman its-2022`, lalu “sunting pembahasan ini saja”. Ketentuan tugas/prodi yang relevan tetap diperhatikan. Jika pengguna hanya meminta tata bahasa, pemilihan kampus tidak harus menghambat pekerjaan.

## Prinsip mutu

- Formal dan lazim dalam bahasa Indonesia, tetap teknis, jelas, dan kontekstual.
- Perbaikan tulisan mempertahankan fakta, angka, satuan, makna, serta atribusi.
- Pembahasan menjelaskan temuan dan alasan penafsirannya; simpulan menjawab pertanyaan dengan dasar hasil.
- Tabel/gambar/referensi ditambahkan sesuai fungsi bukti, bukan untuk memenuhi kuota semu.
- `et al.` tidak otomatis menjadi `dkk.`; gaya, edisi, dan modifikasi institusi menentukan bentuknya.
- Data, kutipan, DOI, hasil uji, dan dokumentasi penelitian tidak boleh direka. Tidak menjanjikan kelolosan detektor AI.

## Struktur yang dapat dipelihara

```text
skills/indonesian-academic-writing/
  SKILL.md                     # Pengarah ringkas berdasarkan tugas
  references/
    writing/                   # Inti penulisan dan penyuntingan
    language/                  # Tata bahasa dan ragam Indonesia
    sections/                  # Modul per bagian, satu fungsi per berkas
    chapters/                  # Pengarah saat diminta satu bab
    workflows/                 # Cakupan, sumber, bukti, visual
    research/                  # Pemeriksaan penalaran penelitian
    citations/                 # Sumber, sitasi, gaya
    technical/                 # Data, tabel, grafik, gambar, rumus
    institutions/              # Profil kampus berdasarkan versi
    documents/                 # Jenis dokumen dan adaptasi templat
    integrity/ quality/ prompts/ sources/
  assets/institution-profile.md
commands/catalog.json          # Sumber tunggal perintah
scripts/                       # Indeks, validasi, pemasang, paket rilis
source-materials/              # Bahan mentah lokal; diabaikan Git
```

Bahan pengguna mencakup panduan gaya, 29 tangkapan layar, pedoman kampus, serta dua panduan kebahasaan/paragraf tambahan. Materi disusun ulang dan dikoreksi secara kritis. Lihat [peta gambar](skills/indonesian-academic-writing/references/sources/materials-map.md), [asal penguatan penulisan](skills/indonesian-academic-writing/references/sources/writing-materials.md), dan [pedoman tambahan](skills/indonesian-academic-writing/references/sources/additional-guides.md).

Berkas asli, ekstraksi, dan cache tidak ikut publikasi. Folder `references/` di dalam skill berisi panduan hasil olahan yang harus ikut instalasi. [Panduan pemeliharaan](docs/MAINTAINING.md).

## Pemeriksaan dan rilis

```bash
python scripts/update_indexes.py --check
python scripts/validate_package.py
python -m unittest discover -s tests -p "test_*.py"
python scripts/build_release.py
```

[Catatan validasi](docs/VALIDATION.md) membedakan pemeriksaan yang sudah dijalankan dari [skenario perilaku](tests/scenarios.md) yang masih perlu dievaluasi pada model tujuan. Publikasi GitHub dan status indeks skills.sh berbeda; kemunculan pada direktori belum dikonfirmasi. [Panduan publikasi](docs/PUBLISHING.md).

## Lisensi

Instruksi, contoh, dan skrip baru menggunakan [MIT License](LICENSE). Logo diberikan pengguna untuk README. Lisensi proyek tidak mengalihkan hak atas buku, gambar, logo, atau bahan pihak lain. Materi sumber mentah tidak dibundel dalam rilis.
