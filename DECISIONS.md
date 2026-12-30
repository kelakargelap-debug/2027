# Catatan Keputusan

| # | Keputusan | Alasan |
|---|---|---|
| 1 | Pengguna tunggal | Kebutuhan pemilik |
| 2 | Offline dulu, siap online | Murah, mudah diuji |
| 3 | SQLite lokal, lalu Cloudflare D1. Menggantikan opsi Firestore | Skema sama di dua tahap |
| 4 | TypeScript + Workers, bukan Python | Kode sama lokal dan online |
| 5 | Tag bebas di tabel `label`, field asing di `meta` | Tag akan beragam |
| 6 | Banyak versi dokumen, disimpan terpisah | Revisi spesifikasi |
| 7 | PDF asli tampil di samping editor | Koreksi tabel rusak |

## Belum diputuskan
- Windows atau Mac?
- Jumlah halaman dan ukuran PDF
- Satu file `.md` per seksi, per divisi, atau per buku?
