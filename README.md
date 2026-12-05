# WarTech

Pengembangan Sistem Pencatatan Penjualan Berbasis Web untuk Warung Makan.

WarTech membantu warung makan mencatat data barang, pembelian, penjualan, dan stok, serta mencetak struk dan laporan.

## Anggota Kelompok

| No | Nama | NIM |
|----|------|-----|
| 1 | Howard Dominikov Oei | 535240014 |
| 2 | Mecky Alvin Tanuwidjaya | 535240157 |
| 3 | Rendy Matheu | 535240129 |
| 4 | Geraldine Raphael Sidauruk | 535240128 |
| 5 | Aldo Fernando | 535240029 |

**Dosen Pembimbing:** Irvan Lewenusa

## Fitur

- Login, logout, dan ganti password
- Dashboard
- Pengelolaan data barang, supplier, dan customer
- Transaksi pembelian (stok bertambah otomatis)
- Transaksi penjualan dengan barcode (stok berkurang otomatis)
- Cetak struk belanja dan barcode barang
- Laporan pembelian, penjualan, dan stok
- Pengelolaan user (khusus Pemilik)

## Hak Akses

| Level | Peran | Akses |
|-------|-------|-------|
| 1 | Pemilik | Semua fitur, termasuk pengelolaan user |
| 2 | Kasir | Semua fitur kecuali pengelolaan user |

## Teknologi

- PHP native (minimal 7.3) dan MySQL/MariaDB
- Bootstrap dan AdminLTE 3.2
- [FPDF](http://www.fpdf.org/) untuk laporan PDF
- [php-barcode-generator](https://github.com/picqer/php-barcode-generator) untuk barcode

## Instalasi Lokal (XAMPP)

1. Clone repository ke folder `htdocs` dengan nama folder `WarTech`
   ```bash
   cd C:/xampp/htdocs
   git clone https://github.com/alvintnw/WarTech.git WarTech
   ```
2. Jalankan Apache dan MySQL dari XAMPP Control Panel.
3. Buka `http://localhost/phpmyadmin`, buat database `dbpos`, lalu import file `dbpos.sql`.
4. Sesuaikan koneksi di `config/config.php` jika perlu
   ```php
   $main_url = "http://localhost/WarTech/";

   $host = "127.0.0.1";
   $user = "root";
   $pass = "";
   $db   = "dbpos";
   ```
5. Buka `http://localhost/WarTech/`.

Library pendukung sudah disertakan di folder `asset`, sehingga tidak perlu menjalankan `composer install`.

## Akun

Database contoh menyediakan akun `pemilik` dan `kasir`. Password tersimpan dalam bentuk hash; hubungi anggota kelompok untuk mendapatkannya.

## Struktur Folder

| Folder/File | Isi |
|-------------|-----|
| `auth/` | Login, logout, dan ganti password |
| `barang/`, `supplier/`, `customer/`, `user/` | Pengelolaan data master dan user |
| `pembelian/`, `penjualan/` | Transaksi |
| `laporan-pembelian/`, `laporan-penjualan/`, `stock/` | Halaman laporan |
| `report/` | Cetak PDF, struk, dan barcode |
| `module/` | Logika tiap modul |
| `config/` | Konfigurasi database dan fungsi umum |
| `template/` | Header, navbar, sidebar, dan footer |
| `asset/` | AdminLTE, library, dan gambar |
| `dbpos.sql` | Struktur dan data awal database |

## Alur Penggunaan

1. Login sebagai Pemilik atau Kasir.
2. Tambahkan data supplier, customer, dan barang.
3. Catat pembelian untuk menambah stok.
4. Catat penjualan, lalu cetak struk.
5. Lihat laporan pembelian, penjualan, dan stok.
