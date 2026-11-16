# Catatan Validasi

## Versi 0.2.0 — 30 Oktober 2026

| Pemeriksaan yang dijalankan | Hasil | Batas |
| --- | --- | --- |
| `quick_validate.py` dari skill-creator | Lulus | Metadata dan struktur dasar |
| `validate_package.py` | Lulus | Tautan lokal, keterjangkauan referensi, portabilitas, metadata, lisensi |
| `update_indexes.py --check` | Lulus | Indeks modul/perintah sesuai sumber yang dipelihara |
| Pengujian unit | 20 dijalankan: 19 lulus, 1 dilewati | Pembuatan symlink ditolak oleh hak akses Windows; pengujian symlink tidak dinyatakan lulus |
| Adapter perintah | Kedua adapter menyalin seluruh skill identik dan menghasilkan semua 89 perintah pada direktori uji | Pengujian berkas, bukan pemanggilan UI/inferensi Claude Code atau OpenCode |
| Keselamatan pemasang | Uji benturan berkas/direktori/parent, traversal, katalog tidak valid, dry-run, pemasangan ulang, dan perlindungan berkas lain lulus | Bukan jaminan absolut terhadap perubahan sistem berkas serentak atau lingkungan bermasalah |
| Instalasi lokal melalui Skills CLI 1.7.4, Node.js 24.22.1 | Satu skill ditemukan dan dipasang untuk Codex secara terisolasi; 144 berkas cocok menurut SHA-256 | Tidak ada pemasangan global; bukan evaluasi kualitas model Codex |
| Telaah fungsi bagian | Seluruh 34 modul memiliki definisi bagi pembaca dan pengembangan isi | Telaah editorial, bukan pengujian empiris semua keluaran agen |
| Asal bahan | 29 gambar dan 5 berkas teks awal/tambahan disimpan lokal; 9 berkas tambahan beserta hash dicatat | Sumber mentah diabaikan Git; hak pihak ketiga tidak dialihkan |
| Profil institusi | Lima profil versi dan satu arsip draf ditelaah; UB dilewati | Status sumber terbatas dan kemutakhiran dicatat per profil |

Paket memuat **141 berkas referensi Markdown, termasuk indeks/pengarah**, serta SKILL.md, profil institusi umum, dan LICENSE. Jumlah berkas bukan ukuran mutu; agen diarahkan membaca modul yang relevan saja.

Perbaikan nyata dari pengujian: pemasang kini menolak parent tujuan yang berupa berkas sebelum menulis perintah apa pun. Catatan sumber membedakan metadata, isi yang dibaca, kecocokan salinan, dan keberlakuan versi.

**Belum dibuktikan:** mutu respons seluruh model/agen, pemanggilan native semua perintah pada UI agen, kesesuaian semua kasus gaya sitasi, serta keterindeksan di skills.sh. Skenario pada [tests/scenarios.md](../tests/scenarios.md) adalah bahan evaluasi perilaku dan tidak dilaporkan sebagai pengujian otomatis yang sudah lulus. PDF/DOCX pengguna kelak tetap memerlukan pembaca, data, dan pemeriksaan sesuai tugas.

## Riwayat: versi 0.1.0

Tanggal: 30 Oktober 2026 (Asia/Jakarta).

## Pemeriksaan yang telah dilakukan

| Pemeriksaan | Hasil | Batas |
| --- | --- | --- |
| Validator bawaan skill-creator (`quick_validate.py`) | Lulus | Metadata dan struktur dasar; bukan pengujian mutu respons |
| Validator paket proyek | Lulus | Metadata sederhana, lisensi, tautan berkas, keterjangkauan referensi, portabilitas |
| Pengujian unit validator | 9 pengujian lulus | Termasuk tautan rusak, referensi di luar paket, path mesin, dan modul yang tidak dirujuk |
| Penemuan lokal melalui Skills CLI 1.7.4 | Satu skill ditemukan | Nama `indonesian-academic-writing` |
| Instalasi lokal melalui Skills CLI 1.7.4 | Berhasil dengan pilihan Codex, Claude Code, OpenCode, dan Cursor | Instalasi lingkup proyek terisolasi, mode salin; bukan pengujian inferensi keempat agen |
| Kelengkapan berkas terpasang | 20 berkas pada setiap salinan cocok dengan sumber menurut SHA-256 | Termasuk 17 modul referensi, profil pedoman, SKILL.md, dan LICENSE |
| Instalasi dari GitHub melalui Skills CLI 1.7.4 | Berhasil dari repositori publik dengan pilihan Codex | Salinan 20 berkas cocok dengan sumber menurut SHA-256; instalasi proyek terisolasi |
| Logo SVG | XML terbaca, tanpa skrip atau dependensi gambar eksternal; hash sama dengan berkas pengguna | Logo tidak diubah |

Uji CLI memakai Node.js 24.22.1. Salinan untuk agen yang berbagi direktori universal berada pada `.agents/skills/`; salinan Claude Code berada pada `.claude/skills/`. Tidak ada instalasi global yang dilakukan untuk pengujian ini.

## Yang belum dibuktikan oleh pengujian ini

- Mutu respons setiap agen/model pada seluruh jenis tugas akademik.
- Kelengkapan atau keberlakuan setiap pedoman kampus pada masa mendatang.
- Kebenaran sumber ilmiah yang kelak dimasukkan pengguna.
- Kepatuhan format DOCX/PDF tertentu; paket ini menyediakan pedoman, bukan mesin tata letak.
- Kemunculan dan peringkat pada direktori skills.sh.

Repositori telah dipublikasikan di [GitHub](https://github.com/azkadani214/indonesian-academic-writing). Pembukaan halaman skill di skills.sh melalui alat penelusuran belum berhasil, sehingga status indeksnya belum dikonfirmasi. Instalasi dari GitHub sudah berhasil tanpa bergantung pada status halaman direktori tersebut.

Gunakan [skenario perilaku](../tests/scenarios.md) untuk penilaian lanjutan. Pemeriksaan manual isi memastikan ketentuan kampus dapat menggantikan kerangka umum, contoh data diberi label, dan bahan gambar tidak diperlakukan sebagai aturan universal; pemeriksaan manual tersebut bukan pengganti pengujian perilaku model.
