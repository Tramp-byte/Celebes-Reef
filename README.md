# Celebes Reef Inventory Pro

Aplikasi web inventaris statis, tanpa peminjaman. HTML, CSS, JavaScript murni; tidak membutuhkan npm atau server database.

## GitHub Pages
1. Ekstrak ZIP. Upload **isi folder** (index.html, style.css, app.js, README.md, .nojekyll) ke root repository GitHub publik.
2. Settings > Pages > Deploy from a branch > main > /(root) > Save.
3. Buka URL yang ditampilkan oleh GitHub Pages.

## Penggunaan
- Tambahkan kategori, lokasi dan supplier (opsional), lalu master barang.
- Catat stok awal melalui Barang Masuk. Harga master digunakan untuk estimasi nilai stok, bukan metode akuntansi FIFO/average.
- Barang Keluar tidak boleh melebihi stok. Stok Opname mencatat selisih terhadap stok saat ini; tanggal hanya metadata, bukan perhitungan saldo historis.
- Filter dan ekspor CSV; cetak laporan melalui dialog browser untuk menyimpan PDF.
- Pengaturan menyediakan backup/restore JSON, tema gelap, data demo dan reset.
- Jika berpindah dari versi lama, buat backup JSON dahulu lalu restore pada versi baru. Migrasi otomatis hanya berlaku pada origin browser yang sama jika belum ada data versi Pro.

## Batasan
LocalStorage per browser/origin; tidak ada sinkronisasi, autentikasi, hak akses, audit tahan manipulasi, atau backend. Jangan simpan informasi rahasia. Backup berkala. Data dapat hilang jika browser dibersihkan. Jangan membuka aplikasi untuk mengedit data bersamaan pada banyak tab. Log aktivitas adalah catatan lokal, bukan audit keamanan. Data demo fiktif. Tidak ada fitur peminjaman.
