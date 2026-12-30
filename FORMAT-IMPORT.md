# Format File Sumber

```
<!-- node: {"id":"3.2.1.1.a","label":"...","ringkas":"...","tag":["..."],"kata_kunci":[],"pelaku":[],"nilai":[],"relasi":[],"perlu_cek":false,"alasan":""} -->
<!-- FLAG: sel-tertukar -->      (opsional)
<!-- anchor: hal.3-19 -->        (opsional)
Isi Markdown sampai komentar node berikutnya.
```

## Pemetaan
| Sumber | Database |
|---|---|
| `id` | `node.kode` |
| `label`, `ringkas`, `perlu_cek`, `alasan` | kolom bernama sama |
| `tag`, `kata_kunci`, `pelaku` | `label` + `node_label` |
| `nilai[]` | `nilai.data` (objek utuh) |
| `relasi[]` `{jenis, ke, bukti}` | `relasi`; kunci lain ke `relasi.meta` |
| `FLAG:` | `node.flag` |
| `anchor: hal.X` | `node.halaman` node tersebut dan sesudahnya, sampai anchor berikutnya |
| kunci lain | `node.meta` |

## Aturan parser
1. Komentar `node` dibaca sebagai JSON. Jangan memotong berdasarkan baris saja.
2. Node sebelum anchor pertama: `halaman` kosong. Jangan ditebak.
3. JSON rusak: node tetap diimpor dengan teks aslinya, `perlu_cek=1`, dan dicatat di laporan.
4. Teks sebelum node pertama disimpan sebagai node pembuka.
5. Komentar HTML yang tidak dikenal dibiarkan di `isi`.
6. `urutan` mengikuti posisi di file (10, 20, 30, ...), bukan `kode`.
7. `induk_uid` diusulkan dari `kode`, tetapi bisa salah. Pemilik bisa memindahkannya.
8. Kunci `tag` berupa teks tunggal diperlakukan sebagai daftar berisi satu. Bentuk lain yang tidak sesuai disimpan di `meta` dan ditandai.

## Masalah yang sudah diketahui pada Seksi 3.2
- Tabel berflag `sel-tertukar` isinya teracak.
- `b.ii.p1`, `b.ii.p2`: kemungkinan bukan anak `b.ii` (Akselerometer).
- `b.iv` adalah butir daftar ICMV, bukan komponen ke-iv.
