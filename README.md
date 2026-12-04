# Quest Belajar

Tools belajar apa saja bergaya RPG: satu karakter = satu topik, belajar bab demi bab, hafalan pakai spaced repetition, ujian di dungeon, kumpulin XP dan lencana.

**Main langsung:** https://nurfatoni-beep.github.io/quest-belajar/

## Fitur
- Kursus per bab: materi bergambar (diagram alur, layer, tabel, topologi, diagram urutan, kalkulator subnet), hafalan kartu, ujian bab
- Latihan kartu dengan spaced repetition
- Dungeon ujian, soalnya cuma dari materi yang udah diselesaikan
- Paket materi siap pakai: **Networking CCNA Dasar** (24 materi, 157 kartu)
- Tulis materi dan kartu sendiri, ekspor/impor progres

Di versi GitHub Pages, progres tersimpan di browser. Fitur AI (upload file → materi otomatis, soal ujian buatan AI) dan sinkron akun cuma jalan kalau dibuka sebagai artifact di Claude.

## Struktur
- `index.html`: seluruh aplikasi (satu file, tanpa build)
- `packs/index.json`: daftar paket materi
- `packs/<id>.json`: isi paket. Tiap item punya `id` tetap; untuk update, edit isinya dan naikkan `version` di paket dan di `index.json`. Progres pengguna digabung berdasarkan `id`.

## Jalanin lokal
```
python -m http.server 8000
```
lalu buka http://localhost:8000
