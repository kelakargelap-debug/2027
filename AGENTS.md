# AGENTS.md: Aturan Kerja untuk Agen/Asisten Koding

## Baca dulu, berurutan
1. `PRD.md`: apa yang dibuat dan apa yang tidak
2. `ARCHITECTURE.md`: cara membuatnya
3. `DATA-MODEL.md`: skema database
4. `FORMAT-IMPORT.md`: format file sumber
5. `DECISIONS.md`: keputusan yang sudah diambil
6. `TASKS.md`: urutan pekerjaan

## Aturan yang tidak boleh dilanggar
1. **Jangan kehilangan data.** Field, tag, atau komentar yang tidak dikenal disimpan, bukan dibuang.
2. **Tag bukan enum.** Dilarang menulis daftar tag di kode, skema, atau validasi.
3. **Semua data bisa diedit** lewat antarmuka.
4. **File sumber `.md` dan PDF tidak pernah diubah.** Hasil edit hanya masuk database.
5. **Isi spesifikasi tidak boleh dikoreksi otomatis.** Agen tidak menebak isi tabel rusak, angka, atau pasal. Tandai `perlu_cek`, pemilik yang memutuskan.
6. **Antarmuka hanya bicara lewat API**, tidak langsung ke database.
7. **Kode harus jalan di lokal dan Cloudflare** (Workers + D1). Di Worker: tanpa `fs`, tanpa modul native, tanpa path absolut.
8. **Perubahan skema lewat file migrasi** bernomor. Migrasi lama tidak diedit.

## Cara kerja
- Kerjakan satu tugas di `TASKS.md` sampai kriteria selesainya terpenuhi, baru lanjut.
- Di luar `PRD.md`? Jangan dikerjakan. Usulkan dulu ke pemilik.
- Mengubah keputusan? Tambahkan entri baru di `DECISIONS.md`, jangan menghapus yang lama.
- Setiap selesai, perbarui `TASKS.md` dan jalankan tes.
- Pakai bahasa Indonesia untuk antarmuka dan dokumen.
