# TaskFlow - Full-Stack To-Do List

## Identitas Mahasiswa

- Nama: Catherine Soenarjo
- NIM: 42530026
- Mata Kuliah: Pemrograman Web
- Praktikum: Pertemuan 14

## Deskripsi

TaskFlow merupakan aplikasi berbasis web untuk mengelola tugas kuliah
menggunakan RESTful JSON API dan Fetch API. Pengguna dapat menambahkan,
menampilkan, mengubah, dan menghapus tugas tanpa memuat ulang halaman.
Data tugas disimpan dalam database MySQL.

## Teknologi yang Digunakan

- HTML
- CSS
- JavaScript (ES6+)
- Node.js
- Express.js
- MySQL
- Fetch API

## Fitur Aplikasi

- CRUD data tugas.
- Pencarian berdasarkan judul dan kategori tugas.
- Filter berdasarkan status tugas.
- Statistik tugas secara otomatis.
- Validasi formulir.
- Custom modal konfirmasi penghapusan.
- Notifikasi toast.
- Loading, Empty, Success, dan Error State.
- Pencegahan XSS menggunakan textContent.
- Pencegahan SQL Injection menggunakan Prepared Statements.

## Lab Challenge

### 1. Overdue Highlight

Menampilkan badge Terlambat dan memberikan warna merah pada kartu
tugas yang belum selesai dan telah melewati tenggat waktu.

### 3. Dynamic Sorting via Query API

Mengurutkan daftar tugas berdasarkan:

- Terbaru
- Prioritas Tertinggi
- Tenggat Terdekat

Pengurutan diproses melalui query parameter sort pada backend dengan
menggunakan allow-list dan perintah SQL ORDER BY.

## Struktur Proyek

```text
pemweb-lab14-todo-42530026/
├── config/
│   └── database.js
├── public/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── app.js
│   └── index.html
├── .env.example
├── .gitignore
├── app.js
├── database.sql
├── package.json
├── package-lock.json
└── README.md
```

## Cara Menjalankan Aplikasi

1. Clone repository.

   ```bash
   git clone https://github.com/catherinesoenarjo-dev/pemweb-lab14-todo-42530026.git
   ```

2. Masuk ke direktori proyek.

   ```bash
   cd pemweb-lab14-todo-42530026
   ```

3. Instal dependency.

   ```bash
   npm install
   ```

4. Import file database.sql ke MySQL melalui phpMyAdmin.

5. Buat file .env berdasarkan .env.example, kemudian sesuaikan
   konfigurasi database dengan pengaturan MySQL.

   ```env
   PORT=3000
   DB_HOST=localhost
   DB_USER=root
   DB_PASSWORD=
   DB_NAME=db_todo_lab14
   ```

6. Jalankan server.

   ```bash
   npm run dev
   ```

7. Buka aplikasi melalui browser.

   http://localhost:3000

## REST API Endpoints

| Method | Endpoint | Keterangan |
|--------|----------|------------|
| GET | /api/tasks | Menampilkan seluruh tugas |
| GET | /api/tasks/:id | Menampilkan detail tugas |
| POST | /api/tasks | Menambahkan tugas |
| PUT | /api/tasks/:id | Mengubah data atau status tugas |
| DELETE | /api/tasks/:id | Menghapus tugas |

## Pengujian

Pengujian aplikasi dilakukan menggunakan Thunder Client dan
Chrome DevTools (Network - Fetch/XHR), meliputi:

- Pengujian GET, POST, PUT, dan DELETE.
- Pengujian XSS dan SQL Injection.
- Pengujian Error Offline.
- Pengujian Hard Refresh.
- Pengujian fitur Lab Challenge.
