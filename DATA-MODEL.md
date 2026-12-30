# Model Data

## Prinsip
- `uid` adalah identitas internal. `kode` (mis. `3.2.1.1.a`) hanya data: boleh diedit, boleh ganda.
- Tag, kata kunci, dan pelaku memakai satu tabel `label` dengan kolom `jenis`.
- Field yang tidak dikenal masuk `meta` (JSON).

## Skema (`migrations/0001_awal.sql`)

```sql
CREATE TABLE versi (
  id INTEGER PRIMARY KEY,
  dokumen TEXT NOT NULL,
  nama TEXT NOT NULL,
  dibuat_pada TEXT NOT NULL DEFAULT (datetime('now')),
  file_md TEXT,
  file_pdf TEXT,
  UNIQUE (dokumen, nama)
);

CREATE TABLE peta_halaman (
  versi_id INTEGER NOT NULL REFERENCES versi(id),
  bab TEXT NOT NULL,              -- "3"
  lembar_awal INTEGER NOT NULL,   -- lembar PDF untuk halaman 3-1
  PRIMARY KEY (versi_id, bab)
);

CREATE TABLE node (
  uid INTEGER PRIMARY KEY,
  versi_id INTEGER NOT NULL REFERENCES versi(id),
  kode TEXT,
  induk_uid INTEGER REFERENCES node(uid),
  urutan REAL NOT NULL,
  label TEXT,
  ringkas TEXT,
  isi TEXT NOT NULL DEFAULT '',
  hash_asli TEXT,                 -- hash isi saat impor, untuk antarversi
  halaman TEXT,                   -- "3-19"; kosong jika tidak diketahui
  perlu_cek INTEGER NOT NULL DEFAULT 0,
  alasan TEXT NOT NULL DEFAULT '',
  flag TEXT NOT NULL DEFAULT '[]' CHECK (json_valid(flag)),
  meta TEXT NOT NULL DEFAULT '{}' CHECK (json_valid(meta)),
  diubah_pada TEXT NOT NULL DEFAULT (datetime('now')),
  dihapus_pada TEXT
);
CREATE INDEX idx_node_urut ON node (versi_id, urutan);

CREATE TABLE label (
  id INTEGER PRIMARY KEY,
  jenis TEXT NOT NULL,            -- 'tag', 'kata_kunci', 'pelaku', atau apa pun
  kunci TEXT NOT NULL,            -- bentuk normal untuk mencocokkan
  nama TEXT NOT NULL,             -- bentuk tampilan
  grup TEXT,
  warna TEXT,
  deskripsi TEXT,
  UNIQUE (jenis, kunci)
);

CREATE TABLE node_label (
  node_uid INTEGER NOT NULL REFERENCES node(uid),
  label_id INTEGER NOT NULL REFERENCES label(id),
  asli TEXT NOT NULL,             -- ejaan seperti di sumber
  urutan INTEGER NOT NULL DEFAULT 0,
  PRIMARY KEY (node_uid, label_id)
);
CREATE INDEX idx_node_label ON node_label (label_id);

CREATE TABLE nilai (
  id INTEGER PRIMARY KEY,
  node_uid INTEGER NOT NULL REFERENCES node(uid),
  data TEXT NOT NULL CHECK (json_valid(data))  -- {"nilai":..,"konteks":..}
);

CREATE TABLE relasi (
  id INTEGER PRIMARY KEY,
  node_uid INTEGER NOT NULL REFERENCES node(uid),
  jenis TEXT,
  ke_teks TEXT,                   -- boleh bukan node, mis. "SSKK"
  ke_uid INTEGER REFERENCES node(uid),
  bukti TEXT,
  meta TEXT NOT NULL DEFAULT '{}' CHECK (json_valid(meta))
);

CREATE TABLE riwayat (
  id INTEGER PRIMARY KEY,
  node_uid INTEGER NOT NULL REFERENCES node(uid),
  waktu TEXT NOT NULL DEFAULT (datetime('now')),
  sebelum TEXT NOT NULL CHECK (json_valid(sebelum))  -- node lengkap + label, nilai, relasi
);

CREATE VIRTUAL TABLE node_fts USING fts5(
  label, ringkas, isi, content='node', content_rowid='uid'
);
CREATE TRIGGER node_ai AFTER INSERT ON node BEGIN
  INSERT INTO node_fts(rowid,label,ringkas,isi) VALUES (new.uid,new.label,new.ringkas,new.isi);
END;
CREATE TRIGGER node_ad AFTER DELETE ON node BEGIN
  INSERT INTO node_fts(node_fts,rowid,label,ringkas,isi) VALUES ('delete',old.uid,old.label,old.ringkas,old.isi);
END;
CREATE TRIGGER node_au AFTER UPDATE ON node BEGIN
  INSERT INTO node_fts(node_fts,rowid,label,ringkas,isi) VALUES ('delete',old.uid,old.label,old.ringkas,old.isi);
  INSERT INTO node_fts(rowid,label,ringkas,isi) VALUES (new.uid,new.label,new.ringkas,new.isi);
END;
```

## Aturan tag
- `kunci` = huruf kecil, spasi di ujung dibuang, spasi ganda dirapikan. Tanda baca dan simbol dipertahankan.
- `timbunan`, `Timbunan` menjadi satu tag. `tim-bunan` tetap terpisah. Penggabungan dilakukan manual.
- Gabung tag: pindahkan `node_label` ke tag tujuan, cegah duplikat, ganti `asli` dengan nama tujuan, catat riwayat.
- Ganti nama tag: perbarui `nama`, `kunci`, dan `asli` pada semua node terkait.
