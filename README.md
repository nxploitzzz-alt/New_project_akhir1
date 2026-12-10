# Novel Reader

Program sederhana berbasis terminal untuk membaca novel, mencatat riwayat bacaan, melihat statistik perpustakaan, dan menulis novel sendiri. Dibuat sebagai proyek akhir individu mata kuliah Dasar Pemrograman Python.

## Fitur

1. **Perpustakaan Novel**: memilih novel dan membaca bab per bab.
2. **Riwayat Membaca**: menampilkan bab-bab yang sudah dibuka, sesuai urutan membaca.
3. **Statistik Perpustakaan**: menampilkan jumlah novel, total bab, total bab yang dibaca, jumlah novel per genre, dan novel yang paling sering dibaca.
4. **Tulis & Edit Novel**: menulis novel baru (maksimal 3 bab) atau mengedit novel yang sudah ada. Novel baru langsung muncul di Perpustakaan Novel.
5. **Keluar**: menutup program.

## Cara Menjalankan

Pastikan Python 3 sudah terpasang, lalu jalankan:

```bash
python novel_reader.py
```

Jika `python` tidak dikenali, gunakan:

```bash
python3 novel_reader.py
```

## Contoh Penggunaan

```
==================================================
                  NOVEL READER
==================================================
[1] Perpustakaan Novel
[2] Riwayat Membaca
[3] Statistik Perpustakaan
[4] Tulis & Edit Novel
[5] Keluar
Pilih menu: 1
```

## Novel Bawaan

| No | Judul | Penulis | Genre |
|----|-------|---------|-------|
| 1 | Senja di Pelabuhan | Rina Aulia | Drama |
| 2 | Misteri Rumah Tua | Budi Santoso | Misteri |
| 3 | Jejak Sang Pemimpi | Sari Ananda | Petualangan |
| 4 | Bintang di Atas Desa | Agus Pratama | Fantasi |
| 5 | Cinta dalam Secangkir Kopi | Maya Putri | Romansa |

Setiap novel bawaan memiliki 3 bab. Semua judul, penulis, dan isi cerita adalah karya contoh.

## Aturan Program

- Setiap novel maksimal **3 bab**. Batas ini diatur oleh konstanta `MAKSIMAL_BAB` di dalam kode.
- Riwayat membaca dicatat saat sebuah bab dibuka.
- Data disimpan **sementara di memori**. Novel buatan sendiri dan riwayat membaca akan hilang saat program ditutup.

## Konsep Python yang Digunakan

| Materi | Penerapan |
|--------|-----------|
| Tipe data | `str`, `int`, `bool` |
| Input/Output | `input()` dan `print()` dengan format f-string |
| Operator | Aritmetika, pembanding, logika (`or` untuk nilai default saat edit) |
| Kondisi | `if`, `elif`, `else` |
| Perulangan | `while True` dan `for` |
| List | Daftar novel, daftar bab, dan riwayat membaca |
| Tuple | Setiap bab `(judul_bab, isi_bab)` dan setiap riwayat `(id_novel, nomor_bab)` |
| Dictionary | Data setiap novel, serta penghitung statistik per genre dan per novel |
| Function | Dipisah per fitur, misalnya `perpustakaan_novel()`, `statistik_perpustakaan()`, `tambah_novel()` |

## Struktur Kode

```
novel_reader_panjang.py
├── perpustakaan          # list berisi dictionary novel
├── MAKSIMAL_BAB          # batas bab per novel
├── riwayat               # list berisi tuple riwayat membaca
├── Fungsi bantuan        # garis(), input_angka(), input_teks(), cari_novel(), pilih_novel()
├── Fitur 1               # baca_bab(), perpustakaan_novel()
├── Fitur 2               # riwayat_membaca()
├── Fitur 3               # statistik_perpustakaan()
├── Fitur 4               # tambah_novel(), edit_novel(), kelola_novel()
└── main()                # menu utama
```

## Pengembangan Lanjutan

- Menyimpan novel dan riwayat ke file JSON agar data tetap ada setelah program ditutup.
- Menambahkan fitur hapus novel.
- Menampilkan waktu membaca pada riwayat.

## Penulis

Nanda Eka Nugraha, Manajemen Informatika Kelas 1B, NIM 263107030016.

