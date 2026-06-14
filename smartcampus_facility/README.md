# SmartCampus Facility Report
## Cara Install di XAMPP

### 1. Taruh di htdocs
Ekstrak folder `smartcampus_facility` ke:
```
C:\xampp\htdocs\smartcampus_facility
```

### 2. Import Database
- Buka phpMyAdmin: http://localhost/phpmyadmin
- Buat database baru: `smartcampus_facility`
- Import file: `smartcampus_facility.sql`

### 3. Konfigurasi (jika perlu)
Edit `config.php`:
```php
define('DB_USER', 'root');    // username MySQL
define('DB_PASS', '');        // password MySQL (kosong di XAMPP default)
```

### 4. Akses Aplikasi
Buka browser: http://localhost/smartcampus_facility

### Akun Default
- Email: admin@kampus.ac.id
- Password: password

(password di database sudah di-hash, gunakan password: `password`)

---

## Struktur Project
```
smartcampus_facility/
├── index.php              (router utama)
├── config.php             (konfigurasi DB)
├── .htaccess              (routing)
├── smartcampus_facility.sql (SQL database)
├── models/
│   ├── UserModel.php
│   └── LaporanModel.php
├── views/
│   ├── layout_header.php
│   ├── layout_footer.php
│   ├── auth/
│   │   ├── login.php
│   │   └── register.php
│   ├── dashboard/
│   │   └── index.php
│   └── laporan/
│       ├── index.php
│       ├── create.php
│       └── edit.php
├── controllers/
│   ├── AuthController.php
│   ├── DashboardController.php
│   └── LaporanController.php
├── api/
│   └── laporan.php        (RESTful API)
└── uploads/               (folder foto bukti)
```

## RESTful API Endpoints
Base URL: `http://localhost/smartcampus_facility/api`

| Method | Endpoint | Fungsi |
|--------|----------|--------|
| GET | /api/laporan | Ambil semua laporan |
| GET | /api/laporan/{id} | Ambil detail laporan |
| POST | /api/laporan | Tambah laporan |
| PUT | /api/laporan/{id} | Update laporan |
| DELETE | /api/laporan/{id} | Hapus laporan |

### Contoh POST (Postman)
```json
{
  "user_id": 1,
  "lokasi_fasilitas": "Gedung A",
  "waktu_laporan": "2025-01-01 10:00:00",
  "jumlah_fasilitas_rusak": 3,
  "deskripsi": "AC tidak berfungsi dan kursi patah"
}
```
