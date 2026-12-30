# Arsitektur

```
Browser (HTML + TypeScript)
      │ /api/...
Workers (TypeScript)
      ├── D1 (SQLite): node, tag, riwayat
      └── R2: file PDF
```

| Bagian | Tahap 1 (lokal) | Tahap 2 (online) |
|---|---|---|
| Menjalankan | `wrangler dev` | `wrangler deploy` |
| Database | D1 lokal (file SQLite) | D1 |
| PDF | R2 lokal | R2 |
| Login | tidak ada | Cloudflare Access, satu email |

## Struktur folder
```
src/api/         rute Workers
src/core/        parser, eksportir, pembanding versi (tanpa dependensi Cloudflare)
web/             antarmuka
migrations/      0001_awal.sql, ...
tests/
data/            file .md dan PDF asli (tidak diubah, tidak masuk git)
```

## API utama
| Rute | Fungsi |
|---|---|
| `GET/POST /api/versi` | daftar dan impor |
| `GET /api/versi/:id/node?bab=&tag=&q=` | baca dan cari |
| `POST/PATCH/DELETE /api/node/:uid` | edit |
| `GET/PATCH/DELETE /api/label`, `POST /api/label/gabung` | kelola tag |
| `GET /api/versi/:id/ekspor?format=md` | ekspor |

## Aturan teknis
- Impor berjalan dalam kelompok kecil: paket gratis Workers membatasi jumlah query per permintaan.
- Indeks pencarian (FTS5) bisa dibangun ulang kapan saja. Sebelum ekspor database D1, hapus tabel virtualnya, lalu buat lagi.
- PDF ditampilkan dengan PDF.js.
- Sumber utama setelah online adalah D1. Lokal hanya untuk pengembangan.

## Cadangan
Tombol ekspor JSON/MD, dan salinan folder `data/` serta database lokal secara berkala.
