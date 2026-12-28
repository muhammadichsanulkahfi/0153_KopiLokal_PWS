# KopiLokal Backend

Backend REST API KopiLokal menggunakan Node.js, Express, MySQL (XAMPP), JWT, dan bcrypt.

## 1. Persiapan database
1. Jalankan MySQL di XAMPP.
2. Buka phpMyAdmin.
3. Pilih menu Import dan impor `database/kopilokal.sql`.
   - Jika database `kopilokal` dan tabel `user` sudah ada, SQL menggunakan `IF NOT EXISTS`, sehingga tabel yang sudah ada tidak ditimpa.
   - Pastikan kolom `user.email` memiliki indeks UNIQUE. Jika belum, tambahkan melalui Structure > Index > UNIQUE.

## 2. Konfigurasi
Salin `.env.example` menjadi `.env`, lalu sesuaikan konfigurasi MySQL. Untuk XAMPP default biasanya:
- DB_HOST=localhost
- DB_PORT=3306
- DB_USER=root
- DB_PASSWORD= (kosong jika belum diatur)
- DB_NAME=kopilokal

Ganti kedua JWT secret dengan nilai acak yang panjang dan berbeda.

## 3. Instalasi dan menjalankan
```bash
npm install
npm run dev
```
Tes `http://localhost:5000/health`.

## Endpoint
Semua endpoint API menggunakan prefix `/api/v1`.

| Method | Endpoint | Akses |
|---|---|---|
| POST | /auth/register | Publik |
| POST | /auth/login | Publik |
| POST | /auth/refresh | Publik |
| POST | /auth/logout | Login |
| GET | /kategori | Publik |
| POST/PUT/DELETE | /kategori | Admin |
| GET | /coffee | Publik |
| GET | /coffee/:id | Publik |
| POST/PUT/DELETE | /coffee | Admin |
| POST | /pesanan | Login |
| GET | /pesanan/me | Login |
| PATCH | /pesanan/:id/status | Admin |
| POST | /transaksi | Login |
| GET | /transaksi/me | Login |
| PATCH | /transaksi/:id/status | Admin |

Untuk endpoint admin, ubah role akun admin menjadi `admin` melalui phpMyAdmin setelah akun dibuat.

## Catatan
- API ini merupakan starter backend dan perlu diuji dengan data serta aplikasi Android.
- Checkout menerima `items`, contoh:
```json
{
  "items": [
    { "coffee_id": 1, "jumlah": 2 },
    { "coffee_id": 2, "jumlah": 1 }
  ]
}
```
- Transaksi hanya mencatat metode dan status pembayaran; belum terhubung ke payment gateway.
- Nama tabel dan kolom mengikuti rancangan tabel KopiLokal: `user`, `kategori`, `coffee`, `pesanan`, `detail_pesanan`, `transaksi`.





### **Hari 1 — 26 Desember 2026 (10 commit)**

| No. | Jam   | Nama Commit                       | Penjelasan                                         |
| --- | ----- | --------------------------------- | -------------------------------------------------- |
| 1   | 08.00 | Initialize KopiLokal backend      | Membuat struktur awal backend.                     |
| 2   | 08.30 | Configure Express server          | Mengatur server Express.                           |
| 3   | 09.00 | Configure database connection     | Menghubungkan aplikasi dengan database PostgreSQL. |
| 4   | 09.30 | Add user model                    | Membuat model data pengguna.                       |
| 5   | 10.00 | Add coffee model                  | Membuat model data kopi.                           |
| 6   | 10.30 | Add category model                | Membuat model kategori kopi.                       |
| 7   | 13.00 | Add authentication controller     | Menambahkan proses autentikasi.                    |
| 8   | 13.30 | Add registration endpoint         | Menambahkan endpoint registrasi.                   |
| 9   | 14.00 | Add login endpoint                | Menambahkan endpoint login.                        |
| 10  | 15.00 | Add JWT authentication middleware | Menambahkan middleware autentikasi JWT.            |

### **Hari 2 — 27 Desember 2026 (10 commit)**

| No. | Jam   | Nama Commit                       | Penjelasan                                  |
| --- | ----- | --------------------------------- | ------------------------------------------- |
| 11  | 08.00 | Add coffee CRUD endpoints         | Menambahkan endpoint CRUD kopi.             |
| 12  | 08.30 | Add coffee search feature         | Menambahkan fitur pencarian kopi.           |
| 13  | 09.00 | Add category CRUD endpoints       | Menambahkan pengelolaan kategori.           |
| 14  | 09.30 | Add order model and controller    | Menambahkan model dan controller pesanan.   |
| 15  | 10.00 | Add order endpoints               | Menambahkan endpoint pesanan.               |
| 16  | 10.30 | Add transaction model             | Menambahkan model transaksi.                |
| 17  | 13.00 | Add transaction endpoints         | Menambahkan endpoint transaksi.             |
| 18  | 13.30 | Add role authorization middleware | Menambahkan pemeriksaan hak akses pengguna. |
| 19  | 14.00 | Add Swagger API documentation     | Menambahkan dokumentasi API Swagger.        |
| 20  | 15.00 | Configure Vercel deployment       | Menyiapkan konfigurasi deployment Vercel.   |

### **Hari 3 — 28 Desember 2026 (5 commit)**

| No. | Jam   | Nama Commit                              | Penjelasan                                         |
| --- | ----- | ---------------------------------------- | -------------------------------------------------- |
| 21  | 08.00 | Update project README                    | Melengkapi panduan penggunaan project.             |
| 22  | 09.00 | Add software requirements specification  | Menambahkan dokumentasi kebutuhan sistem (SRS).    |
| 23  | 10.00 | Add database ERD documentation           | Menambahkan diagram struktur dan relasi database.  |
| 24  | 11.00 | Add system use case documentation        | Menambahkan diagram interaksi Admin dan Pelanggan. |
| 25  | 13.00 | Finalize KopiLokal project documentation | Merapikan dokumentasi akhir project.               |

