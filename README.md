# TUGAS BESAR PRAKTIKUM ALGORITMA DAN PEMROGRAMAN

**Nama / NPM:** Jafki Okta Pinaldo / 4526210079
**Kelas:** A
**Lab:** Software Engineer
**Soal:** No. 7 (79) - SI Penjualan Toko JAFKI

## Deskripsi Program

Sistem Informasi Penjualan Toko JAFKI adalah program konsol berbahasa C++ untuk mencatat data penjualan barang, menghitung total penjualan, mengurutkan data, dan menyimpannya ke file teks.

## Fitur

- Input data barang (kode, nama, harga, jumlah), maksimal 100 barang
- Hitung otomatis total per barang dan total seluruh penjualan
- Tampilkan data penjualan dalam bentuk tabel
- Urutkan data berdasarkan total, dari terbesar ke terkecil (Insertion Sort Descending)
- Simpan data ke file `JOP_Data_Penjualan.txt`
- Menu Tentang Program

## Materi yang Digunakan

| Materi | Penerapan |
|---|---|
| Selection | `if-else` dan `switch-case` untuk validasi dan menu |
| Repetition | `for`, `while`, dan `do-while` |
| Array 1D | Harga, jumlah, dan total |
| Array 2D | Kode barang dan nama barang |
| Function | `JOP_HitungTotal`, `JOP_InputData`, `JOP_TampilData`, `JOP_InsertionSort`, `JOP_SimpanFile` |
| String | `cin.getline` dan `strcpy` |
| File | `ofstream` |
| Sorting | Insertion Sort Descending |

## Cara Menjalankan

```bash
g++ tubesprak.cpp -o tubesprak
./tubesprak
```

Di Windows (MinGW), jalankan dengan `tubesprak.exe`.

## Alur Menu

**Menu Awal**

1. Mulai Program Penjualan
2. Tentang Program
3. Keluar

**Menu Penjualan** (muncul setelah data barang diinput)

1. Tampilkan Data Penjualan
2. Insertion Sort Descending
3. Simpan Data ke File
4. Kembali ke Menu Awal

## Contoh Data

| Kode | Nama Barang | Harga | Jumlah | Total |
|---|---|---|---|---|
| B01 | Pensil | 3000 | 5 | 15000 |
| B02 | Buku Tulis | 5000 | 10 | 50000 |
| B03 | Penghapus | 2000 | 4 | 8000 |

Setelah diurutkan: **Buku Tulis (50000), Pensil (15000), Penghapus (8000)**.
Total penjualan: **73000**.

## Catatan

- Kode barang maksimal 14 karakter dan nama barang maksimal 49 karakter.
- Masukkan angka pada pilihan menu, jumlah barang, harga, dan jumlah.
