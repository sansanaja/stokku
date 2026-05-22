# Stokku REST API + MySQL

Project ini sudah diperbaiki agar form Master Barang memakai REST API, bukan localStorage.

## Konfigurasi default database

- DB_HOST: 127.0.0.1
- DB_PORT: 3306
- DB_USER: root
- DB_PASSWORD: x
- DB_NAME: stokku

Database dan tabel `barang`, `customer`, dan `supplier` akan dibuat otomatis saat backend dijalankan. File `backend/schema.sql` juga tersedia jika ingin import manual lewat phpMyAdmin.

## Cara menjalankan

1. Nyalakan MySQL, misalnya dari XAMPP.
2. Pastikan user MySQL adalah `root` dan password adalah `x`.
3. Masuk ke folder backend:

```bash
cd backend
```

4. Install dependency Go:

```bash
go mod tidy
```

5. Jalankan server:

```bash
go run .
```

6. Buka aplikasi:

```text
http://localhost:8080
```

## Endpoint REST API

| Method | Endpoint | Fungsi |
|---|---|---|
| GET | /api/health | Cek status API dan database |
| GET | /api/barang | Ambil semua data barang |
| GET | /api/barang/:id | Ambil detail barang |
| POST | /api/barang | Tambah barang |
| PUT | /api/barang/:id | Update barang |
| DELETE | /api/barang/:id | Hapus barang |
| GET | /api/customer | Ambil semua data customer |
| GET | /api/customer/:id | Ambil detail customer |
| POST | /api/customer | Tambah customer |
| PUT | /api/customer/:id | Update customer |
| DELETE | /api/customer/:id | Hapus customer |
| GET | /api/supplier | Ambil semua data supplier |
| GET | /api/supplier/:id | Ambil detail supplier |
| POST | /api/supplier | Tambah supplier |
| PUT | /api/supplier/:id | Update supplier |
| DELETE | /api/supplier/:id | Hapus supplier |

## Contoh JSON POST atau PUT

```json
{
  "kode": "BRG-004",
  "nama": "Mouse Wireless",
  "harga": 75000,
  "stok": 10,
  "kelompok": "Elektronik",
  "gudang": "Gudang Utama"
}
```

Contoh JSON customer atau supplier:

```json
{
  "kode": "CUS-003",
  "nama": "Toko Baru",
  "telepon": "081234567890",
  "alamat": "Jakarta"
}
```

## Alur belajar untuk pengguna VFP

1. Frontend HTML berperan seperti form input.
2. JavaScript `fetch()` mengirim data form ke alamat API.
3. Route memilih controller mana yang menangani request.
4. Controller melakukan validasi, lalu menjalankan SQL.
5. Model menjelaskan bentuk field data yang dikirim sebagai JSON.
6. MySQL menyimpan data di tabel.

## Catatan perbaikan

- Backend memakai Go Gin sebagai REST API.
- Koneksi MySQL memakai user `root` dan password `x` sebagai default.
- Database `stokku` serta tabel `barang`, `customer`, dan `supplier` dibuat otomatis.
- Field `kelompok` dan `gudang` sudah masuk ke model, database, API, dan frontend.
- Frontend `master-barang.html` sekarang memakai fetch API ke `http://localhost:8080/api/barang`.
- Frontend `master-customer.html` memakai fetch API ke `http://localhost:8080/api/customer`.
- Frontend `master-supplier.html` memakai fetch API ke `http://localhost:8080/api/supplier`.
- Validasi input dilakukan di frontend dan backend.
- Response API memakai format JSON konsisten: `success`, `message`, dan `data`.
- CORS sudah diaktifkan agar frontend tetap bisa akses API saat dibuka dari browser.
