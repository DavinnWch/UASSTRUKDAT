# Campus Lost & Found Items

Program berbasis CLI (*Command Line Interface*) dalam bahasa C untuk mencatat, mengelola, mencari, dan menyimpan laporan barang hilang serta barang temuan di lingkungan kampus.

## Informasi Anggota Kelompok
* **Nama:** Alika Meidy Zahira (2610501068), Davin Hotrisson Situmeang (2610501047), Kesha Laudya Rizal (2610501041), Talitha Aurelia (2610501069)
* **Mata Kuliah:** Struktur Data
* **Dosen Pengampu:** Bayu

---

## Fitur Program
Program ini menyediakan menu interaktif berbasis terminal dengan kapabilitas penyimpanan hingga 100 data laporan:

1. **Tambah Barang Hilang:** Mencatat laporan barang hilang lengkap dengan ID, nama barang, kategori, deskripsi, lokasi, tanggal, dan nama pelapor (otomatis berstatus `Hilang`).
2. **Tambah Barang Ditemukan:** Mencatat laporan barang yang ditemukan di area kampus (otomatis berstatus `Ditemukan`).
3. **Tampilkan Semua Laporan:** Menampilkan daftar ringkas seluruh barang yang tercatat beserta ID dan status terkininya.
4. **Cari Barang:** Melakukan pencarian data barang berdasarkan nama barang.
5. **Urutkan Laporan:** Mengurutkan daftar laporan barang berdasarkan tanggal menggunakan algoritma *Bubble Sort*.
6. **Simpan Data ke File:** Mengekspor seluruh data laporan ke dalam file teks eksternal (`data_lostandfound.txt`) dengan format pemisah karakter `|`.

*(Catatan: Menu 5 "Cocokkan barang", Menu 6 "Ubah status barang", dan Menu 8 "Hapus laporan" tercantum pada tampilan menu utama sebagai bagian dari rancangan pengembangan program).*

## Catatan Penggunaan
* **Format Input:** Gunakan huruf kapital di awal kalimat saat mengisi data barang sesuai instruksi pada program.
* **Format Tanggal:** Disarankan menggunakan format `YYYY-MM-DD` (contoh: `2026-12-10`) agar fitur pengurutan laporan berdasarkan tanggal bekerja secara akurat.
* **Kapasitas Data:** Program menampung maksimal **100 data laporan** dalam satu sesi berjalan.

## Teknologi & Konsep yang Digunakan
* **Bahasa Pemrograman:** C (Standar C99/C11)
* **Library Standar:** `<stdio.h>` dan `<string.h>`
* **Konsep Pemrograman:**
  * `struct` & *Array of Struct* (`Barang dataBarang[100]`)
  * *File Handling* (`fopen`, `fprintf`, `fclose`) untuk penyimpanan permanen
  * Algoritma Pencarian (*Linear Search*) dan Pengurutan (*Bubble Sort*)

## Struktur File
```text
projectstrukdat/
├── main.c                  # Kode sumber utama program
├── data_lostandfound.txt   # File output hasil penyimpanan data (otomatis dibuat saat memilih menu 9)
└── README.md               # Dokumentasi proyek
```

## Prasyarat & Cara Menjalankan Program
Pastikan compiler bahasa C seperti **GCC** sudah terpasang di komputer Anda.

1. **Buka terminal / Command Prompt** dan arahkan ke folder tempat file kode disimpan.
2. **Compile kode sumber:**
   ```bash
   gcc main.c -o lostandfound
   ```
3. **Jalankan program:**
   * **Windows:**
     ```bash
     lostandfound.exe
     ```
   * **Linux / macOS:**
     ```bash
     ./lostandfound
     ```

## Contoh Tampilan & Output Program
```text
========================================
        CAMPUS LOST & FOUND ITEMS          
========================================
1. Tambah barang hilang
2. Tambah barang ditemukan
3. Tampilkan semua laporan
4. Cari barang
5. Cocokkan barang
6. Ubah status barang
7. Urutkan laporan
8. Hapus laporan
9. Simpan data
0. Keluar
----------------------------------------
Pilih menu: 3
----------------------------------------
 ID  | Nama Barang   | Status    |
 101 | Tumbler Biru  | Hilang    |
 102 | KTM Mahasiswa | Ditemukan |
