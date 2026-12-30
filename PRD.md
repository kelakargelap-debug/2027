# PRD: Editor Spesifikasi per Node

## Masalah
Spesifikasi konstruksi dalam Markdown ber-metadata perlu dibaca per bab, dikoreksi terhadap PDF asli (terutama tabel rusak), diberi tag, dan disimpan per versi.

## Pengguna
Satu orang (pemilik). Tidak ada multi-pengguna.

## Tahapan
- **Tahap 1:** offline, dibuka di browser pada `localhost`.
- **Tahap 2:** online di Cloudflare, hanya bisa diakses pemilik.

## Kebutuhan

### Impor dan ekspor
- F1. Impor file `.md` sebagai versi baru. Versi lama tidak tertimpa.
- F2. Laporan impor: jumlah node, tag baru, baris yang gagal dibaca. Tidak ada yang dibuang diam-diam.
- F3. Ekspor ke `.md` dengan format yang sama, dan ke JSON.

### Baca
- F4. Daftar dokumen, versi, bab, dan seksi. Node tampil berurutan.
- F5. Tabel Markdown dirender.
- F6. Cari teks; filter berdasarkan tag, pelaku, kata kunci, `perlu_cek`.

### Edit (semua field)
- F7. Edit isi, label, ringkas, kode pasal, induk, urutan, halaman, `perlu_cek`, alasan, flag.
- F8. Tambah, pecah, gabung, pindah, hapus node. Hapus bisa dipulihkan.
- F9. Edit nilai dan relasi.
- F10. Edit field tambahan (metadata bebas), termasuk field yang belum dikenal.
- F11. Riwayat perubahan per node, bisa dikembalikan.

### Tag
- F12. Tag apa pun diterima, dari impor maupun diketik manual.
- F13. Kelola tag: ganti nama, gabung, hapus, warna, grup, deskripsi.
- F14. Tambah atau lepas tag pada banyak node sekaligus.
- F15. Jenis label baru (selain tag, kata kunci, pelaku) bisa ditambah tanpa mengubah skema.

### PDF
- F16. PDF tampil di samping editor dan melompat ke halaman node.
- F17. Pemetaan nomor halaman cetak (mis. 3-19) ke lembar PDF diatur manual per bab.

### Versi
- F18. Bandingkan dua versi: ditambah, dihapus, berubah.
- F19. Bawa koreksi dan tag ke versi baru hanya bila isi asli sama persis. Selain itu pemilik meninjau.

## Di luar cakupan (untuk sekarang)
Multi-pengguna, chatbot/RAG, embedding, OCR otomatis, aplikasi HP.

## Kriteria berhasil
- Impor lalu ekspor tanpa edit menghasilkan node, metadata, dan isi yang sama.
- Tag yang belum pernah ada bisa diimpor, diedit, dan diekspor tanpa mengubah kode.
- Pindah ke Cloudflare tanpa menulis ulang antarmuka.
