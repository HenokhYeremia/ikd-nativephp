# WebIKD - Sistem Informasi Identifikasi Kependudukan Digital

WebIKD adalah aplikasi web berbasis PHP native dan MySQL untuk simulasi layanan Identifikasi Kependudukan Digital (IKD). Sistem ini menyediakan halaman publik, autentikasi, dashboard admin, dashboard penduduk, pengelolaan data penduduk, verifikasi status IKD, kartu IKD digital, QR Code, export laporan, dan log aktivitas admin.

Dokumentasi ini dibuat berdasarkan struktur kode yang ada tanpa mengubah fungsi maupun tampilan aplikasi.

## Ringkasan Teknologi

- Backend: PHP native/prosedural
- Database: MySQL/MariaDB melalui ekstensi `mysqli`
- Frontend: HTML, CSS, Bootstrap 5, Font Awesome
- Library eksternal via CDN:
  - Bootstrap 5.3.3
  - Font Awesome 6.5.1
  - SweetAlert2
  - DataTables
  - Chart.js
  - html5-qrcode
- QR Code: dibuat melalui API `https://api.qrserver.com`

## Struktur Direktori

```text
webikd/
|-- index.php                    # Landing page publik dan statistik ringkas
|-- login.php                    # Login admin/petugas/penduduk
|-- register.php                 # Registrasi akun penduduk
|-- logout.php                   # Logout dan destroy session
|-- koneksi.php                  # Konfigurasi koneksi database
|-- 403.php                      # Halaman akses ditolak
|-- 404.php                      # Halaman tidak ditemukan
|-- README.md                    # Dokumentasi proyek
|
|-- admin/                       # Area admin dan petugas
|   |-- dashboard.php            # Dashboard statistik admin
|   |-- admin.php                # Daftar akun admin/petugas
|   |-- tambah_admin.php         # Tambah akun admin/petugas
|   |-- edit_admin.php           # Edit akun admin/petugas
|   |-- hapus_admin.php          # Hapus akun admin/petugas
|   |-- scan_qr.php              # Scan QR Code IKD
|   |-- log_aktivitas.php        # Tampil log aktivitas admin
|   |-- includes/
|   |   |-- admin_helpers.php    # Helper log, badge status, foto profil
|   |-- penduduk/
|   |   |-- data_penduduk.php    # Daftar, filter, dan aksi data penduduk
|   |   |-- tambah.php           # Tambah data penduduk
|   |   |-- edit.php             # Edit data penduduk
|   |   |-- hapus.php            # Hapus data penduduk
|   |   |-- detail.php           # Detail data penduduk
|   |   |-- verifikasi.php       # Ubah status IKD
|   |   |-- print_kartu.php      # Cetak kartu IKD
|   |   |-- export_pdf.php       # Export laporan format HTML print/PDF
|   |   |-- export_excel.php     # Export laporan Excel
|   |-- template/
|       |-- header.php
|       |-- sidebar.php
|       |-- footer.php
|
|-- user/                        # Area penduduk
|   |-- dashboard.php            # Dashboard penduduk
|   |-- profil.php               # Profil, upload foto, upload KTP
|   |-- kartu_ikd.php            # Kartu IKD digital penduduk
|   |-- aktivitas.php            # Aktivitas penduduk dari session
|   |-- penduduk/
|   |   |-- data_penduduk.php    # Daftar data penduduk milik role penduduk
|   |   |-- tambah.php
|   |   |-- edit.php
|   |   |-- hapus.php
|   |-- template/
|       |-- header.php
|       |-- sidebar.php
|       |-- footer.php
|
|-- includes/
|   |-- ikd_helper.php           # Helper global IKD
|   |-- ikd_helpers.php          # Alias backward-compatible ke ikd_helper.php
|
|-- assets/
|   |-- css/                     # CSS landing, global, admin, user
|   |-- js/                      # Script UI, DataTable, QR scanner, print, dll
|   |-- img/                     # Logo, ilustrasi, avatar, QR Code, aset gambar
|
|-- database/
|   |-- webikd.sql               # Dump awal database
|
|-- logs/
    |-- admin_activity.json      # Log aktivitas admin berbasis file JSON
```

## Arsitektur Aplikasi

Aplikasi menggunakan pola PHP native/prosedural. Setiap halaman PHP bertindak sebagai controller sekaligus view:

- Validasi session dan role dilakukan di awal file.
- Query database ditulis langsung di masing-masing halaman menggunakan `mysqli_query`.
- Tampilan halaman dipisahkan sebagian melalui template `header.php`, `sidebar.php`, dan `footer.php`.
- Helper umum IKD ditempatkan di `includes/ikd_helper.php`.
- Helper khusus admin ditempatkan di `admin/includes/admin_helpers.php`.

Pembagian area aplikasi:

- Publik/root:
  - `index.php` menampilkan landing page, statistik jumlah penduduk, status verified/pending, dan jumlah admin/petugas.
  - `login.php` menangani autentikasi.
  - `register.php` menangani registrasi akun penduduk dan pembuatan nomor IKD.

- Admin:
  - Role `admin` memiliki akses penuh ke dashboard, data penduduk, verifikasi, pengelolaan admin/petugas, export, dan hapus/edit.
  - Role `petugas` memiliki akses terbatas pada fitur operasional seperti melihat data, detail, scan QR, export, dan verifikasi.

- Penduduk:
  - Role `penduduk` dapat masuk ke dashboard user, mengelola profil, melihat kartu IKD, mengunggah foto/foto KTP, dan melihat aktivitas.

## Alur Autentikasi dan Role

Login berada di `login.php`.

1. User mengisi `username` dan `password`.
2. Password diubah menjadi MD5.
3. Sistem mencari akun pada tabel `admin`.
4. Jika cocok, session berikut dibuat:
   - `$_SESSION['nama']`
   - `$_SESSION['role']`
   - `$_SESSION['login'] = true`
5. Redirect berdasarkan role:
   - `admin` ke `admin/dashboard.php`
   - `penduduk` ke `user/dashboard.php`

Catatan role:

- Tabel `admin` dipakai sebagai tabel akun untuk `admin`, `petugas`, dan `penduduk`.
- Data profil kependudukan disimpan di tabel `penduduk`.
- Relasi akun penduduk dan data penduduk pada beberapa halaman dicari berdasarkan kesamaan `admin.nama = penduduk.nama` dengan `admin.role = 'penduduk'`.

## Fitur Utama

### Publik

- Landing page informasi IKD.
- Statistik data penduduk dan status IKD.
- Login.
- Registrasi akun penduduk.

### Admin/Petugas

- Dashboard statistik:
  - Total penduduk
  - Total admin
  - Total laki-laki/perempuan
  - Total status pending/verified/rejected
- CRUD data penduduk.
- Filter dan pencarian data penduduk.
- Detail penduduk.
- Verifikasi status IKD:
  - `pending`
  - `verified`
  - `rejected`
- Cetak kartu IKD.
- Scan QR Code.
- Export data ke Excel.
- Export data untuk PDF/print.
- Log aktivitas admin ke `logs/admin_activity.json`.
- CRUD akun admin/petugas khusus role `admin`.

### Penduduk

- Dashboard penduduk.
- Lihat dan edit profil.
- Upload foto profil.
- Upload foto KTP.
- Lihat kartu IKD digital.
- Generate atau tampilkan QR Code.
- Riwayat aktivitas berbasis session.
- CRUD data penduduk pada area user.

## Database

Konfigurasi koneksi berada di `koneksi.php`:

```php
$host = "localhost";
$user = "root";
$pass = "";
$db   = "webikd";
```

File dump berada di `database/webikd.sql`. Isi dump saat ini membuat database bernama `ikd`:

```sql
CREATE DATABASE ikd;
USE ikd;
```

Karena kode aplikasi menggunakan database `webikd`, ada dua opsi saat setup:

1. Ubah nama database pada SQL dari `ikd` menjadi `webikd` sebelum import.
2. Atau ubah `$db` di `koneksi.php` menjadi `ikd`.

Untuk menjaga perilaku kode yang ada, opsi yang paling selaras dengan `koneksi.php` adalah membuat database bernama `webikd`.

### Tabel `admin`

Tabel ini menyimpan akun untuk semua role.

Kolom dari dump SQL:

| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| `id_admin` | `INT AUTO_INCREMENT PRIMARY KEY` | Primary key akun |
| `nama` | `VARCHAR(100)` | Nama pengguna |
| `username` | `VARCHAR(100)` | Username login |
| `password` | `VARCHAR(255)` | Password dalam format MD5 |
| `role` | `VARCHAR(20)` | Role: `admin`, `petugas`, atau `penduduk` |

Data awal dari dump:

| Nama | Username | Password | Role |
| --- | --- | --- | --- |
| Administrator | `admin` | `admin123` | `admin` |
| Petugas | `user` | `user123` | `petugas` |

Password pada dump disimpan dengan `MD5()`.

### Tabel `penduduk`

Kolom dari dump SQL:

| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| `id_penduduk` | `INT AUTO_INCREMENT PRIMARY KEY` | Primary key penduduk |
| `nik` | `VARCHAR(20)` | Nomor Induk Kependudukan |
| `nama` | `VARCHAR(100)` | Nama penduduk |
| `tempat_lahir` | `VARCHAR(100)` | Tempat lahir |
| `tanggal_lahir` | `DATE` | Tanggal lahir |
| `jenis_kelamin` | `VARCHAR(20)` | Laki-laki/Perempuan |
| `alamat` | `TEXT` | Alamat |
| `no_hp` | `VARCHAR(20)` | Nomor HP |

Kolom tambahan yang otomatis dibuat oleh helper `ensure_ikd_columns()` jika belum ada:

| Kolom | Tipe | Default | Keterangan |
| --- | --- | --- | --- |
| `status_ikd` | `ENUM('pending','verified','rejected')` | `pending` | Status verifikasi IKD |
| `nomor_ikd` | `VARCHAR(30)` | `NULL` | Nomor IKD, format `IKD-YYYY-0001` |
| `foto` | `VARCHAR(255)` | `NULL` | Path foto profil |
| `foto_ktp` | `VARCHAR(255)` | `NULL` | Path foto KTP |
| `created_at` | `DATETIME` | `NULL` | Waktu pembuatan data |
| `updated_at` | `DATETIME` | `NULL` | Waktu perubahan data |

### Mekanisme Migrasi Ringan

Tidak ada sistem migration formal. Sebagai gantinya, `includes/ikd_helper.php` memiliki fungsi:

- `ensure_ikd_columns($conn)`
- `ensure_status_ikd_column($conn)`

Fungsi tersebut menjalankan `SHOW COLUMNS` lalu `ALTER TABLE` untuk menambahkan kolom IKD yang belum ada pada tabel `penduduk`.

Halaman yang memanggil helper ini akan memastikan kolom tambahan tersedia sebelum query tertentu dijalankan.

## Helper Penting

### `includes/ikd_helper.php`

- `ensure_ikd_columns($conn)`
  Menambahkan kolom IKD tambahan pada tabel `penduduk` jika belum ada.

- `ensure_status_ikd_column($conn)`
  Alias kompatibilitas untuk memastikan kolom status tersedia.

- `generate_nomor_ikd($conn)`
  Membuat nomor IKD berdasarkan tahun berjalan dengan format `IKD-YYYY-0001`.

- `status_ikd_class($status)`
  Mengubah status IKD menjadi class CSS untuk kartu IKD.

- `ikd_qr_payload($idPenduduk)`
  Membuat payload QR menuju detail penduduk: `admin/penduduk/detail.php?id={id}`.

- `ensure_ikd_qr($idPenduduk, $publicPrefix = '', $force = false)`
  Membuat file QR Code di `assets/img/qrcode/qr_{id}.png` menggunakan API eksternal. Jika file tidak bisa dibuat, sistem memakai URL QR eksternal sebagai fallback.

### `admin/includes/admin_helpers.php`

- `admin_log_activity($action, $description)`
  Menulis log aktivitas admin ke `logs/admin_activity.json`.

- `get_admin_logs()`
  Membaca log aktivitas admin dalam urutan terbaru.

- `status_ikd_badge($status)`
  Membuat badge HTML Bootstrap untuk status IKD.

- `profile_photo_path($id, $prefix = '../../')`
  Mencari file foto profil user berdasarkan ekstensi `jpg`, `jpeg`, atau `png`, lalu fallback ke avatar default.

## Alur Data Utama

### Registrasi Penduduk

File: `register.php`

1. User mengisi nama, NIK, username, dan password.
2. NIK divalidasi harus 16 digit angka.
3. Sistem mengecek duplikasi username di tabel `admin`.
4. Sistem mengecek duplikasi NIK di tabel `penduduk`.
5. Akun baru dibuat di tabel `admin` dengan role `penduduk`.
6. Nomor IKD dibuat melalui `generate_nomor_ikd()`.
7. Data awal penduduk dibuat dengan status `pending`.

### Login

File: `login.php`

1. Password input diubah menjadi MD5.
2. Sistem mencocokkan username dan password pada tabel `admin`.
3. Session dibuat.
4. User diarahkan sesuai role.

### Verifikasi IKD

File: `admin/penduduk/verifikasi.php`

1. Hanya role `admin` dan `petugas` yang boleh mengakses.
2. Status diterima dari query string `status`.
3. Status hanya boleh `verified`, `rejected`, atau `pending`.
4. Kolom `status_ikd` pada tabel `penduduk` diperbarui.
5. Aktivitas dicatat ke log admin.

### QR Code IKD

QR Code dibuat oleh `ensure_ikd_qr()` dengan payload:

```text
admin/penduduk/detail.php?id={id_penduduk}
```

File QR lokal disimpan di:

```text
assets/img/qrcode/qr_{id_penduduk}.png
```

Jika proses tulis file gagal atau API eksternal tidak tersedia, fungsi akan mengembalikan URL QR Code eksternal sebagai fallback.

### Log Aktivitas Admin

Log aktivitas admin tidak disimpan di database, melainkan di file JSON:

```text
logs/admin_activity.json
```

Format data log:

```json
{
  "waktu": "YYYY-MM-DD HH:MM:SS",
  "admin": "Nama Admin",
  "aktivitas": "Nama Aktivitas",
  "keterangan": "Detail aktivitas"
}
```

## Setup Lokal

Contoh setup dengan Laragon/XAMPP:

1. Pastikan Apache/Nginx dan MySQL/MariaDB aktif.
2. Letakkan folder proyek di document root, misalnya:

```text
D:\laragon\www\webikd
```

3. Buat database dengan nama yang sesuai `koneksi.php`, yaitu:

```sql
CREATE DATABASE webikd;
```

4. Import struktur dari `database/webikd.sql`.

Jika tetap memakai dump apa adanya, dump akan membuat database `ikd`. Untuk memakai nama `webikd`, sesuaikan bagian awal SQL menjadi:

```sql
CREATE DATABASE webikd;
USE webikd;
```

5. Buka aplikasi melalui browser:

```text
http://localhost/webikd/
```

6. Login awal:

| Role | Username | Password |
| --- | --- | --- |
| Admin | `admin` | `admin123` |
| Petugas | `user` | `user123` |

Penduduk baru dapat dibuat melalui halaman `register.php`.

## Catatan Upload dan File Runtime

Beberapa fitur membuat atau memperbarui file saat aplikasi berjalan:

- QR Code:
  - `assets/img/qrcode/`
- Log aktivitas admin:
  - `logs/admin_activity.json`
- Foto profil:
  - Kode menyimpan path seperti `assets/img/profile/user_{id}.{ext}`.
- Foto KTP:
  - Kode menyimpan path seperti `assets/img/ktp/ktp_{id}.{ext}`.

Pastikan folder tujuan upload memiliki permission tulis pada server lokal.

## Catatan Keamanan dan Teknis

Bagian ini mencatat kondisi teknis dari kode yang ada, bukan perubahan implementasi.

- Password masih menggunakan MD5. Untuk produksi, sebaiknya memakai `password_hash()` dan `password_verify()`.
- Banyak query memakai interpolasi langsung dari `$_POST` atau `$_GET`. Untuk produksi, sebaiknya memakai prepared statement.
- Relasi akun penduduk dan data penduduk sebagian bergantung pada kesamaan nama, bukan foreign key. Ini dapat bermasalah jika ada nama duplikat atau nama berubah.
- File dump database menggunakan nama database `ikd`, sedangkan `koneksi.php` memakai `webikd`.
- Tidak ada migration formal; perubahan kolom dilakukan otomatis melalui helper saat halaman tertentu dibuka.
- QR Code bergantung pada API eksternal saat file lokal belum tersedia.
- Log aktivitas admin disimpan sebagai JSON file, bukan tabel database.

## Ringkasan Hak Akses

| Modul | Admin | Petugas | Penduduk | Publik |
| --- | --- | --- | --- | --- |
| Landing page | Ya | Ya | Ya | Ya |
| Login | Ya | Ya | Ya | Ya |
| Register penduduk | Tidak perlu login | Tidak perlu login | Tidak perlu login | Ya |
| Dashboard admin | Ya | Tidak/terbatas | Tidak | Tidak |
| Data penduduk admin | Ya | Ya | Tidak | Tidak |
| Tambah/edit/hapus penduduk admin | Ya | Tidak | Tidak | Tidak |
| Verifikasi IKD | Ya | Ya | Tidak | Tidak |
| Export data | Ya | Ya | Tidak | Tidak |
| Scan QR | Ya | Ya | Tidak | Tidak |
| Kelola admin/petugas | Ya | Tidak | Tidak | Tidak |
| Dashboard user | Tidak | Tidak | Ya | Tidak |
| Profil dan kartu IKD | Tidak | Tidak | Ya | Tidak |

## File Entry Point Penting

- `index.php`: halaman utama publik.
- `login.php`: autentikasi.
- `register.php`: registrasi penduduk.
- `admin/dashboard.php`: dashboard admin.
- `admin/penduduk/data_penduduk.php`: pusat pengelolaan data penduduk admin.
- `admin/penduduk/verifikasi.php`: endpoint perubahan status IKD.
- `admin/scan_qr.php`: halaman scan QR.
- `user/dashboard.php`: dashboard penduduk.
- `user/profil.php`: profil penduduk dan upload dokumen.
- `user/kartu_ikd.php`: kartu IKD digital penduduk.

## Status Dokumentasi

README ini mendokumentasikan struktur, arsitektur, alur fitur, dan database berdasarkan kode proyek saat ini. Tidak ada perubahan fungsi, query, tampilan, CSS, JavaScript, atau file aplikasi lain yang dilakukan.
"# ikd-nativephp" 
