# Laporan Praktikum Interoperabilitas

**Repository:** https://github.com/jenoyyy/praktikum-interoperabilitas-jeni  
**Branch:** main

## 1. Deskripsi Proyek

Pada praktikum ini, saya membuat API untuk mengelola data blog dan produk. Proyek menggunakan dua framework, yaitu Laravel dan Express.js.

Laravel digunakan untuk membuat Blog API. Di bagian ini, saya menerapkan login menggunakan Laravel Sanctum, pengaturan hak akses pengguna, dan pemeriksaan kepemilikan blog. Sementara itu, Express.js digunakan untuk membuat Product API yang memiliki fitur untuk melihat, menambah, mengubah, dan menghapus data produk.

## 2. Authentication

Pada bagian authentication, saya menggunakan Laravel Sanctum untuk mengatur proses autentikasi pengguna pada Blog API.

Fitur yang dibuat meliputi:

- Registrasi akun melalui `POST /api/register`.
- Login melalui `POST /api/login` untuk mendapatkan Bearer Token.
- Melihat profil pengguna yang sedang login melalui `GET /api/profile`.
- Logout melalui `POST /api/logout`. Saat logout, token yang sedang digunakan akan dicabut.
- Role pengguna yang mendaftar ditentukan oleh server sebagai `user`, sehingga pengguna tidak bisa menentukan role sendiri melalui request.

Selain itu, proses login memiliki beberapa pilihan mode, yaitu `read`, `edit`, `delete`, dan `manage`. Setiap mode memberikan hak akses token yang berbeda. Jika mode tidak diisi, sistem akan menggunakan mode `read`.

**File yang berkaitan:** `app/Http/Controllers/Api/AuthController.php` dan `routes/api.php`.

## 3. Authorization

Setelah pengguna berhasil login, API akan memeriksa hak aksesnya sebelum menjalankan suatu proses. Pemeriksaan ini menggunakan middleware `auth:sanctum` dan abilities yang terdapat pada token.

Hak akses yang digunakan adalah:

| Ability | Hak akses |
|---|---|
| `blogs:read` | Melihat daftar dan detail blog |
| `blogs:create` | Menambahkan blog |
| `blogs:update` | Mengubah blog |
| `blogs:delete` | Menghapus blog |

Selain memeriksa abilities, sistem juga memeriksa siapa pemilik blog tersebut. Jadi, pengguna hanya bisa membaca detail, mengubah, atau menghapus blog miliknya sendiri. Jika pengguna mencoba mengakses blog milik orang lain, API akan memberikan respons HTTP 403 Forbidden.

Saat membuat blog, `user_id` juga diambil langsung dari pengguna yang sedang login. Dengan begitu, pengguna tidak bisa mengaku sebagai pemilik lain hanya dengan mengirimkan `user_id` melalui request.

**File yang berkaitan:** `routes/api.php`, `app/Traits/EnsureOwnerTrait.php`, dan `app/Support/BlogOwnership.php`.

## 4. CRUD

Pada Blog API, saya membuat fitur BREAD, yaitu Browse, Read, Edit, Add, dan Delete. Fitur tersebut digunakan untuk mengelola data blog.

| Operasi | HTTP Method | Endpoint | Fungsi |
|---|---|---|---|
| Browse | GET | `/api/blogs` | Melihat daftar blog |
| Read | GET | `/api/blog/{id}` | Melihat detail blog |
| Add | POST | `/api/blogs` | Menambahkan blog |
| Edit | PUT | `/api/blog/{id}` | Mengubah blog |
| Delete | DELETE | `/api/blog/{id}` | Menghapus blog |

Pada daftar blog, API juga menampilkan informasi singkat tentang pemiliknya. Untuk melihat detail, mengubah, dan menghapus blog, pengguna harus memiliki hak akses dan menjadi pemilik blog tersebut.

Selain Blog API, Express.js juga digunakan untuk mengelola data produk. Endpoint yang tersedia yaitu:

- `GET /produk` dan `GET /produk/:id` untuk melihat data produk.
- `POST /produk` untuk menambahkan produk.
- `PATCH /produk/:id` untuk mengubah data produk.
- `DELETE /produk/:id` untuk menghapus produk.

**File yang berkaitan:** `app/Http/Controllers/Api/BlogController.php`, `routes/api.php`, dan `server.js`.

## 5. Validation

Validasi digunakan untuk memeriksa data yang dikirim sebelum diproses atau disimpan. Tujuannya agar data yang masuk sesuai dengan ketentuan yang sudah dibuat.

### Validasi pada Blog API dan Authentication

Beberapa aturan validasi yang diterapkan adalah:

- Saat registrasi, nama, email, dan password harus diisi. Email harus memiliki format yang benar dan belum digunakan. Password minimal 8 karakter serta harus sesuai dengan konfirmasinya.
- Saat login, email, password, dan mode login diperiksa terlebih dahulu.
- Saat menambahkan blog, title wajib berupa teks dan maksimal 255 karakter. Content boleh dikosongkan atau bernilai null.
- Saat mengubah blog, field yang diterima hanya title dan content. Title tidak boleh kosong jika dikirim, dan minimal harus ada satu field yang diubah.

### Validasi pada Product API

Pada Product API, validasi yang diterapkan meliputi:

- ID dan nama produk harus diisi dan berupa teks.
- Harga harus berupa angka dan tidak boleh negatif.
- Stok harus berupa bilangan bulat dan tidak boleh negatif.
- ID produk tidak boleh sama dengan ID produk yang sudah ada.
- Saat mengubah produk, hanya nama, harga, dan stok yang boleh diubah. Request kosong atau field yang tidak dikenal akan ditolak.

Jika data yang dikirim tidak sesuai aturan, Product API memberikan respons HTTP 422 Unprocessable Entity. Jika ID produk sudah digunakan, API memberikan respons HTTP 409 Conflict.

**File yang berkaitan:** `app/Http/Controllers/Api/AuthController.php`, `app/Http/Controllers/Api/BlogController.php`, dan `server.js`.

## 6. Integration Testing

Integration Testing dilakukan untuk memeriksa apakah beberapa bagian aplikasi dapat bekerja bersama dengan baik. Pada proyek ini, pengujian dilakukan pada Laravel API dan Express API.

### Pengujian Laravel

File pengujian yang digunakan:

- `tests/Feature/ApiTest.php`
- `tests/Feature/Api/BlogCrudTest.php`

Pengujian ini mencakup beberapa hal, yaitu:

- Proses registrasi dan pemeriksaan data pengguna.
- Pembuatan token dan pemberian abilities sesuai mode login.
- Melihat profil pengguna dan logout.
- Memastikan request tanpa login ditolak.
- Memastikan token dengan hak akses yang tidak sesuai tidak bisa menjalankan suatu proses.
- Menambahkan, melihat, mengubah, dan menghapus blog.
- Memastikan pengguna tidak bisa mengakses blog milik pengguna lain.

### Pengujian Express API

File pengujian yang digunakan:

- `tests/node/server.test.js`
- `tests/node/openapi.test.js`

Pada pengujian server, aplikasi Express dijalankan menggunakan port lokal sementara. Setelah itu, request HTTP dikirim untuk memeriksa respons dan data yang dikembalikan API.

Skenario yang diperiksa meliputi melihat daftar dan detail produk, menambahkan produk, mengubah produk, menghapus produk, mengirim data yang tidak valid, menggunakan ID duplikat, dan meminta data yang tidak ditemukan.

Sementara itu, pengujian OpenAPI digunakan untuk memeriksa versi spesifikasi, daftar endpoint, autentikasi Bearer, serta dokumentasi abilities pada Blog API.

## 7. Unit Testing

Unit Testing dilakukan untuk memeriksa fungsi tertentu secara terpisah. Pada proyek ini, pengujian tersebut terdapat pada file `tests/Unit/BlogOwnershipTest.php`.

Bagian yang diuji adalah fungsi `BlogOwnership::allows()`, yang digunakan untuk memeriksa kepemilikan blog.

Ada tiga kondisi yang diperiksa:

1. Jika ID pengguna sama dengan ID pemilik blog, akses diizinkan.
2. Jika ID pengguna berbeda dengan ID pemilik blog, akses ditolak.
3. Jika blog tidak memiliki owner, akses ditolak.

Dengan pengujian ini, saya dapat memeriksa fungsi pengecekan kepemilikan tanpa harus menjalankan seluruh proses HTTP dan database.

## 8. Cara Menjalankan Pengujian

Berikut beberapa perintah yang dapat digunakan untuk menjalankan pengujian dari direktori proyek.

Untuk menjalankan pengujian Laravel:

```bash
php artisan test
```

Untuk menjalankan pengujian Express.js:

```bash
npm install
npm test
```

Jika dependensi Laravel belum tersedia, jalankan perintah berikut terlebih dahulu:

```bash
composer install
```

Pada Windows, proyek Laravel juga menyediakan script untuk menyiapkan dan menjalankan container:

```powershell
powershell -ExecutionPolicy Bypass -File .\\scripts\\start-laravel.ps1
```

## 9. Kesimpulan

Dari pengerjaan praktikum ini, saya telah menerapkan enam komponen yang diminta, yaitu Authentication, Authorization, CRUD, Validation, Integration Testing, dan Unit Testing.

Authentication digunakan untuk mengatur proses login dan token pengguna. Authorization digunakan untuk membatasi hak akses, termasuk memastikan pengguna hanya dapat mengelola blog miliknya sendiri. CRUD digunakan untuk mengelola data blog dan produk, sedangkan Validation digunakan untuk memeriksa data yang dikirim.

Selain itu, saya juga membuat pengujian integrasi dan pengujian unit untuk memeriksa fungsi aplikasi. Dengan demikian, proyek ini tidak hanya memiliki fitur API, tetapi juga dilengkapi dengan pengujian untuk memeriksa cara kerjanya.

## 10. Hasil Pengujian Otomatis

Saya juga memeriksa hasil pengujian otomatis melalui GitHub Actions. Pada workflow GitHub Actions **Project checks**, seluruh langkah pemeriksaan berhasil dijalankan dengan status **success**.

Pengujian dan pemeriksaan yang berhasil dijalankan meliputi:

- Menjalankan Laravel unit dan feature tests menggunakan `php artisan test`.
- Menjalankan Postman Collection pada Laravel API menggunakan Newman.
- Menjalankan pengujian integrasi Express API.
- Memeriksa workspace Insomnia.
- Memeriksa build dan syntax aplikasi.
- Menjalankan smoke test Docker untuk aplikasi Express dan Laravel.

Selain pengujian otomatis tersebut, saya juga mencoba endpoint Blog API secara langsung melalui Insomnia. Pengujian manual yang saya lakukan mencakup login, melihat profil pengguna, melihat daftar dan detail blog, menambahkan blog, mengubah blog, menghapus blog, serta memeriksa apakah pengguna lain dapat mengakses blog yang bukan miliknya.

Hasil pengujian manual tersebut saya dokumentasikan dalam bentuk tangkapan layar sebagai bukti pengerjaan praktikum.
