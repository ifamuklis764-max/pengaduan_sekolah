# RuangSuara

RuangSuara adalah aplikasi pengaduan dan aspirasi sekolah berbasis PHP dan MySQL. Aplikasi ini menyediakan alur pengaduan untuk pelapor, peninjauan status oleh petugas, serta pengelolaan akun dan laporan oleh administrator.

## Fitur

- Halaman utama dan ringkasan statistik pengaduan.
- Login berbasis session dan pembagian akses `admin`, `petugas`, dan `pelapor`.
- Pelapor dapat membuat pengaduan dan memantau statusnya.
- Petugas dapat meninjau serta mengubah status pengaduan.
- Admin dapat mengelola akun pengguna dan mereset password.
- Laporan dapat difilter berdasarkan tanggal dan status, kemudian diunduh dalam format CSV.
- Nomor pengaduan otomatis dengan format `ADU-YYYYMMDD-XXXX`.

## Status Pengaduan

| Status | Keterangan |
| --- | --- |
| Baru | Pengaduan baru masuk dan belum ditinjau |
| Diproses | Pengaduan sedang ditindaklanjuti |
| Selesai | Pengaduan telah ditangani |

## Teknologi

- PHP 7.4 atau lebih baru
- MySQL/MariaDB
- MySQLi
- Bootstrap 5.3 CDN
- Apache (direkomendasikan melalui XAMPP)

## Struktur Direktori

```text
pengaduan_sekolah/
|-- admin/              Dashboard, data pengaduan, dan kelola akun admin
|-- auth/               Login, logout, dan pemeriksaan role
|-- assets/css/         Stylesheet aplikasi
|-- config/koneksi.php  Konfigurasi koneksi database
|-- pelapor/            Dashboard dan fitur pengaduan pelapor
|-- petugas/            Dashboard dan pengelolaan pengaduan petugas
|-- database.sql        Struktur tabel dan kategori awal
|-- index.php           Halaman utama
`-- laporan.php         Rekap dan ekspor laporan CSV
```

## Instalasi

### 1. Siapkan XAMPP

Aktifkan Apache dan MySQL dari XAMPP Control Panel.

Pastikan folder proyek berada di:

```text
C:\xampp\htdocs\pengaduan_sekolah
```

### 2. Buat Database

Opsi pertama: impor file `database.sql` melalui phpMyAdmin.

Opsi kedua: buka terminal PowerShell di folder proyek, lalu jalankan:

```powershell
mysql -u root -p < database.sql
```

Untuk instalasi XAMPP lokal, pengguna MySQL biasanya adalah `root` dengan password kosong.

### 3. Periksa Konfigurasi Database

Pengaturan koneksi di [config/koneksi.php](config/koneksi.php) adalah:

```php
$host = 'localhost';
$user = 'root';
$pass = '';
$db   = 'pengaduan_sekolah';
```

Sesuaikan nilai tersebut jika konfigurasi MySQL pada instalasi Anda berbeda.

### 4. Buat Akun Pertama

Database belum menyertakan akun pengguna bawaan. Buat akun admin pertama melalui phpMyAdmin atau MySQL dengan password yang sudah dibuat menjadi hash PHP.

Contoh membuat hash password di PowerShell:

```powershell
& "C:\xampp\php\php.exe" -r "echo password_hash('GantiPassword123!', PASSWORD_DEFAULT);"
```

Salin hasil hash, lalu jalankan SQL berikut di phpMyAdmin (ganti nama dan hasil hash):

```sql
USE pengaduan_sekolah;

INSERT INTO users (nama, username, password, role)
VALUES ('Administrator', 'admin', 'HASIL_HASH_PASSWORD', 'admin');
```

Setelah login sebagai admin, akun petugas dan pelapor dapat ditambahkan melalui menu **Kelola akun**.

## Menjalankan Aplikasi

Buka browser dan akses:

```text
http://localhost/pengaduan_sekolah/
```

Masuk menggunakan akun yang telah dibuat. Sesuai peran, pengguna akan diarahkan ke dashboard yang bersangkutan.

## Penggunaan

1. Login sebagai pelapor.
2. Pilih kategori, isi judul, dan tuliskan detail pengaduan.
3. Kirim pengaduan dan catat nomor pengaduan yang dihasilkan.
4. Pantau status pada menu **Pengaduan saya**.
5. Login sebagai petugas untuk meninjau daftar pengaduan dan mengubah status.
6. Login sebagai admin untuk mengelola akun pengguna dan melihat laporan.

## Catatan Keamanan

- Password pengguna disimpan menggunakan `password_hash()` dan diperiksa dengan `password_verify()`.
- Ganti password bawaan atau contoh sebelum aplikasi digunakan dalam lingkungan produksi.
- Jangan commit konfigurasi database yang berisi kredensial nyata.
- Jalankan pada server yang mendukung PHP dan MySQL/MariaDB.
