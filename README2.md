# Price Tracker

Aplikasi terminal berbasis Python untuk mencatat dan membandingkan harga barang di beberapa toko. Project UAS praktikum Dasar Pemrograman.

## Deskripsi

Data contoh berisi harga kebutuhan sehari-hari di toko dan pasar wilayah Kota Bogor (Dramaga, Pasar Anyar, dan sekitarnya). Pengguna dapat menyimpan harga barang dari berbagai toko, lalu aplikasi menampilkan toko termurah, selisih harga, persen penghematan, riwayat kenaikan atau penurunan harga, dan peringkat toko yang paling hemat. Seluruh data disimpan di file teks.

## Struktur Folder

```
price-tracker/
├── price_tracker.py     
├── data_harga.txt       
├── laporan_harga.txt    
└── README.md            
```

| File | Keterangan |
|------|------------|
| `price_tracker.py` | Kode utama aplikasi |
| `data_harga.txt` | Penyimpanan data harga barang |
| `laporan_harga.txt` | Hasil ekspor laporan perbandingan harga (menu 9) |
| `README.md` | Dokumentasi project |

## Cara Menjalankan

1. Pastikan Python 3 sudah terpasang.
   ```
   python --version
   ```
2. Letakkan `price_tracker.py` dan `data_harga.txt` di folder yang sama.
3. Buka terminal di folder tersebut, lalu jalankan:
   ```
   python price_tracker.py
   ```

Tidak perlu menginstal library tambahan.

## Menu

| No | Menu | Keterangan |
|----|------|------------|
| 1 | Tambah data | Menambah harga barang di suatu toko (Create) |
| 2 | Lihat data | Menampilkan semua data dengan 6 pilihan pengurutan (Read) |
| 3 | Cari data | Pencarian berdasarkan kata kunci atau ID |
| 4 | Ubah data | Mengubah kategori, barang, toko, atau harga (Update) |
| 5 | Hapus data | Menghapus data berdasarkan ID (Delete) |
| 6 | Bandingkan harga antar toko | Menampilkan toko termurah dan jumlah penghematan |
| 7 | Riwayat harga | Perubahan harga suatu barang di satu toko |
| 8 | Statistik toko | Peringkat toko yang paling sering termurah |
| 9 | Ekspor laporan | Membuat file `laporan_harga.txt` |
| 0 | Keluar | Menutup program |

## Format Data

Setiap baris di `data_harga.txt` berisi satu data dengan pemisah `|`:

```
id|kategori|barang|toko|harga
```

Contoh:

```
1|Mie Instan|Indomie Goreng|Indomaret|3500
```

## Penerapan Materi Praktikum

| Materi | Penerapan |
|--------|-----------|
| Tipe data koleksi | List of dictionary untuk data, dictionary untuk pengelompokan harga dan skor toko, set untuk kategori dan toko unik, tuple untuk hasil perulangan |
| Fungsi | Program dipecah menjadi fungsi untuk file, input, sorting, searching, dan setiap menu |
| Searching | Linear search untuk kata kunci dan binary search untuk ID |
| Sorting | Insertion sort pada fungsi `urutkan` |
| String | Parsing baris file dengan `split`, normalisasi dengan `lower`, `title`, dan `strip`, serta format tampilan dengan f-string |

## Anggota dan Pembagian Tugas

| Nama | NIM | Tugas |
|------|-----|-------|
|      |     |       |
|      |     |       |
|      |     |       |
