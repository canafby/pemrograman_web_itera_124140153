# Pertemuan 7 — ProductsAPI

## Identitas
- **Nama:** Cania Febriyanti
- **NIM:** 124140153
- **Kelas Praktikum:** RB

## Deskripsi
ProductsAPI merupakan REST API yang digunakan untuk pengelolaan data kategori dan produk. Setiap kategori dapat memiliki banyak produk, sedangkan setiap produk hanya terhubung dengan satu kategori. API ini dibangun menggunakan Pyramid, SQLAlchemy, Alembic, dan Marshmallow.

## Struktur Proyek
```text
products_api/
  models/       Mendefinisikan model Category dan Product beserta relasi datanya
  schemas/      Menangani validasi input dan pengubahan output melalui Marshmallow
  services/     Mengelola logika bisnis secara terpisah dari view
  views/        Menyediakan controller untuk endpoint Pyramid
  scripts/      Mengisi data awal kategori dan produk
  alembic/      Menyimpan konfigurasi dan revisi migrasi database
  tests/        Menyediakan pengujian endpoint menggunakan pytest
```

## Relasi dan Ketentuan Data
- **Category → Product:** memiliki relasi one-to-many melalui kolom `products.category_id`.
- Nilai SKU produk dan nama kategori tidak boleh sama atau ganda.
- Harga produk harus minimal `0.01`, sedangkan nama, SKU, dan kategori divalidasi dengan Marshmallow.
- Penghapusan produk menggunakan mekanisme **soft delete** dengan mengubah `is_active` menjadi `false`, sehingga riwayat data tetap tersedia.
- Kategori yang masih menyimpan satu atau lebih produk tidak dapat dihapus.

## Instalasi dan Konfigurasi
Pastikan Python dan PostgreSQL telah terpasang. Masuk ke folder proyek, kemudian buat virtual environment dan instal semua dependensi:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -e ".[testing]"
Copy-Item .env.example .env
```

Sesuaikan variabel koneksi database pada berkas `.env` jika diperlukan. Selanjutnya, buat database `products_api_db` pada PostgreSQL:

```sql
CREATE DATABASE products_api_db;
```

Setelah itu, jalankan migrasi database, proses seeding data, dan server aplikasi:

```powershell
alembic -c development.ini upgrade head
python -m products_api.scripts.initialize_db development.ini
pserve development.ini --reload
```

Server dapat diakses melalui `http://localhost:6543`. Jika ingin mencoba aplikasi tanpa PostgreSQL, tersedia konfigurasi SQLite:

```powershell
alembic -c development-sqlite.ini upgrade head
python -m products_api.scripts.initialize_db development-sqlite.ini
pserve development-sqlite.ini --reload
```

## Endpoint

| Method | Endpoint | Keterangan |
| --- | --- | --- |
| GET | `/api/v1/categories` | Daftar kategori |
| POST | `/api/v1/categories` | Membuat kategori |
| GET | `/api/v1/categories/{id}` | Detail kategori |
| PUT | `/api/v1/categories/{id}` | Memperbarui kategori |
| DELETE | `/api/v1/categories/{id}` | Menghapus kategori kosong |
| GET | `/api/v1/products` | Daftar produk aktif |
| POST | `/api/v1/products` | Membuat produk |
| GET | `/api/v1/products/{id}` | Detail produk aktif |
| PUT | `/api/v1/products/{id}` | Memperbarui produk |
| DELETE | `/api/v1/products/{id}` | Menonaktifkan produk |

Contoh pembuatan produk dengan menggunakan `category_id` dari kategori yang telah tersedia:

```powershell
curl.exe -X POST http://localhost:6543/api/v1/products -H "Content-Type: application/json" -d '{"name":"Mouse Kabel","description":"Mouse USB sederhana","price":85000,"sku":"ELK-3001","category_id":1}'
```

Contoh pembaruan dan penghapusan produk:

```powershell
curl.exe -X PUT http://localhost:6543/api/v1/products/1 -H "Content-Type: application/json" -d '{"price":95000}'
curl.exe -X DELETE http://localhost:6543/api/v1/products/1
```

Permintaan yang tidak valid akan menghasilkan respons `400`, SKU atau nama kategori yang duplikat akan menghasilkan `409`, dan data yang tidak ditemukan akan menghasilkan `404`. Pembuatan data baru akan menghasilkan respons `201`, sedangkan penghapusan data akan menghasilkan `204`.

## Bukti Pengujian cURL

**CRUD produk dan validasi:**

![Pengujian API produk menggunakan cURL](screenshot-api-products.png)

**CRUD kategori dan relasi produk:**

![Pengujian API kategori menggunakan cURL](screenshot-api-categories.png)

## Menjalankan Test

```powershell
pytest
```

Pengujian dijalankan pada database SQLite sementara, sehingga tidak memengaruhi database PostgreSQL. Frontend React yang terdapat pada materi hanya bersifat bonus dan tidak termasuk dalam implementasi tugas ini.
