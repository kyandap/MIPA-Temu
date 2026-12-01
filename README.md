# MIPA-Temu
### Sistem Informasi Lost & Found Fakultas MIPA Universitas Syiah Kuala

MIPA-Temu adalah aplikasi berbasis web yang membantu mahasiswa dan civitas akademika Fakultas MIPA Universitas Syiah Kuala dalam melaporkan, mencari, dan mengklaim barang hilang atau ditemukan. Aplikasi ini menyediakan proses verifikasi kepemilikan serta pencatatan serah terima agar pengembalian barang lebih teratur, aman, dan transparan.

---

## 1. Tangkapan Layar Aplikasi

Berikut beberapa tampilan antarmuka MIPA-Temu yang menunjukkan halaman utama dan fitur penelusuran barang temuan.

### A. Halaman Utama (Beranda)

Halaman awal menampilkan pengenalan MIPA-Temu serta tombol untuk menjelajahi barang dan melaporkan barang temuan.

![Halaman Utama MIPA-Temu](docs/beranda.jpeg)

### B. Katalog Barang Temuan

Halaman katalog menampilkan daftar barang temuan yang dapat ditelusuri oleh pengguna. Tersedia kolom pencarian, pilihan kategori, dan informasi status barang.

![Katalog Barang Temuan](docs/katalog-barang.jpeg)

### C. Daftar dan Detail Ringkas Barang

Bagian ini menampilkan kartu barang yang berisi nama barang, kategori, lokasi, tanggal ditemukan, status ketersediaan, serta tombol untuk melihat detail dan mengajukan klaim.

![Daftar Barang Temuan](docs/daftar-barang-temuan.jpeg)

### D. Gif Demo

<img width="426" height="240" alt="demo-gif" src="https://github.com/user-attachments/assets/04ccabb0-32bb-405a-bfca-a8d7b0270678" />


## 2. Tautan Live Demo

Saat ini MIPA-Temu belum memiliki tautan live demo karena aplikasi belum di-deploy ke hosting/server publik. Aplikasi dijalankan secara lokal pada perangkat pengembang untuk proses pengembangan dan pengujian.

Untuk menjalankan aplikasi secara lokal, frontend dan backend dapat diakses melalui alamat berikut setelah keduanya berhasil dijalankan:

- Frontend: `http://localhost:5173`
- Backend: `http://localhost:5000`

Backend juga menyediakan endpoint health check `GET /api/health` untuk memeriksa koneksi ke Oracle Database. Endpoint ini dapat diuji secara lokal melalui browser atau Postman:

```http
GET http://localhost:5000/api/health
```

Karena belum ada deployment, alamat lokal tersebut bukan tautan live demo dan hanya dapat diakses dari perangkat yang menjalankan aplikasi.

## 3. Masalah yang Diselesaikan

Informasi barang hilang atau ditemukan di lingkungan kampus sering tersebar melalui grup percakapan dan media sosial. Akibatnya, informasi sulit dicari kembali, tidak tersimpan secara terpusat, dan orang yang kehilangan barang belum tentu mengetahui bahwa barangnya sudah ditemukan.

Selain itu, proses pengambilan barang perlu memastikan bahwa orang yang mengklaim benar-benar pemiliknya. MIPA-Temu dibuat untuk mengatasi masalah tersebut melalui pendataan barang dalam satu platform, proses verifikasi klaim, serta pencatatan perpindahan dan pengembalian barang.

## 4. Fitur Utama

1. **Report Found Item**  
   Memungkinkan pengguna melaporkan barang yang ditemukan dengan mengisi informasi dan foto barang.

2. **Lost & Found Catalog**  
   Menampilkan katalog barang temuan yang dapat dicari dan disaring berdasarkan kategori maupun lokasi.

3. **Blind Verification**  
   Membantu memverifikasi kepemilikan menggunakan informasi khusus yang hanya diketahui pelapor dan calon pemilik, sehingga klaim tidak hanya berdasarkan ciri umum barang.

4. **Chain of Custody**  
   Mencatat riwayat perpindahan dan penyimpanan barang oleh petugas agar keberadaan barang dapat ditelusuri.

5. **Handover Confirmation**  
   Mengonfirmasi proses pengambilan barang menggunakan kode serah terima.

### Jenis Pengguna

| Pengguna | Hak akses dan peran |
|---|---|
| Mahasiswa | Melaporkan barang, mencari barang, mengajukan klaim, dan melihat aktivitas. |
| Admin | Memverifikasi laporan dan klaim serta mengelola data sistem. |
| Petugas | Mencatat perpindahan barang dan mengonfirmasi serah terima. |

## 5. Daftar Tech Stack

| Bagian | Teknologi |
|---|---|
| Frontend | React.js 19 |
| Build tool | Vite 8 |
| Styling | Tailwind CSS 4 |
| Backend | Node.js dan Express.js 5 |
| Database | Oracle Database XE 21c |
| Database driver | node-oracledb (Thin Mode) |
| Validasi data | Zod |
| Keamanan backend | Helmet, CORS, bcryptjs, JSON Web Token, express-rate-limit |
| API testing | Postman |
| Version control | Git dan GitHub |
| UI/UX Design | Figma |

## 6. Alasan Pemilihan Teknologi

- **React.js** digunakan untuk membangun antarmuka yang terdiri dari beberapa komponen sehingga tampilan lebih mudah dikembangkan dan dikelola.
- **Vite** digunakan sebagai build tool karena menyediakan proses pengembangan dan build frontend yang praktis.
- **Tailwind CSS** membantu mengatur tampilan melalui utility classes sehingga styling lebih konsisten.
- **Node.js dan Express.js** digunakan untuk membangun backend dan menyediakan API yang menghubungkan frontend dengan database.
- **Oracle Database XE 21c** digunakan untuk menyimpan data pengguna, kategori, barang, klaim, riwayat penitipan, dan serah terima.
- **node-oracledb Thin Mode** digunakan sebagai driver untuk menghubungkan backend dengan Oracle Database.
- **Postman** digunakan untuk menguji endpoint API selama proses pengembangan.

## 7. Diagram Arsitektur

Secara umum, MIPA-Temu menggunakan arsitektur frontend, backend API, dan database. Pengguna berinteraksi melalui frontend, kemudian permintaan diproses oleh backend sebelum backend mengakses database Oracle.

```mermaid
flowchart TD
    A[Mahasiswa / Admin / Petugas] --> B[Frontend React + Vite]
    B -->|HTTP Request| C[Backend Node.js + Express]
    C --> D[API Routes dan Middleware]
    D --> E[node-oracledb Thin Mode]
    E --> F[(Oracle Database XE 21c)]
    F --> E
    E --> D
    D -->|HTTP Response JSON| B
```

## 8. Prasyarat (Prerequisites)

Pastikan perangkat lunak berikut sudah terpasang:

- Node.js dan npm. Gunakan versi Node.js yang kompatibel dengan Vite 8; disarankan menggunakan Node.js versi LTS yang memenuhi persyaratan Vite.
- Oracle Database XE 21c atau instance Oracle Database yang dapat diakses.
- Git untuk mengambil repository.
- Code editor, misalnya Visual Studio Code.
- Postman (opsional) untuk pengujian API.

## 9. Langkah Instalasi dan Konfigurasi Environment Variables

### A. Clone Repository

Buka terminal, kemudian jalankan:

```bash
git clone https://github.com/kyandap/MIPA-Temu.git
cd MIPA-Temu
```

### B. Instalasi Backend

Masuk ke folder backend dan instal dependensi:

```bash
cd backend
npm install
```

Buat file `.env` di dalam folder `backend`. Isi variabel berikut sesuai konfigurasi Oracle Database dan alamat frontend lokal:

```env
PORT=5000
FRONTEND_URL=http://localhost:5173

DB_USER=isi_username_oracle
DB_PASSWORD=isi_password_oracle
DB_CONNECT_STRING=localhost:1521/XEPDB1
```

Keterangan:
- `PORT` adalah port yang digunakan backend. Jika tidak diisi, kode backend menggunakan port `5000`.
- `FRONTEND_URL` adalah alamat frontend yang diizinkan mengakses backend melalui CORS.
- `DB_USER` adalah username database Oracle.
- `DB_PASSWORD` adalah password database Oracle.
- `DB_CONNECT_STRING` adalah alamat koneksi Oracle. Sesuaikan host, port, dan service name dengan instalasi Oracle yang digunakan.

**Penting:** Nilai `DB_USER`, `DB_PASSWORD`, dan `DB_CONNECT_STRING` harus disesuaikan dengan database masing-masing. Jangan mengunggah file `.env` yang berisi password atau informasi rahasia ke GitHub.

Jalankan backend dalam mode pengembangan:

```bash
npm run dev
```

Atau jalankan dengan:

```bash
npm start
```

Backend secara default berjalan di `http://localhost:5000`.

### C. Persiapan Database

1. Pastikan Oracle Database XE 21c sudah berjalan.
2. Buka folder `database` pada repository.
3. Periksa file SQL yang tersedia dan jalankan script database sesuai urutan atau petunjuk yang disediakan di folder tersebut.
4. Pastikan tabel dan objek database berhasil dibuat.
5. Sesuaikan konfigurasi koneksi pada file `.env` backend.

MIPA-Temu menggunakan enam tabel utama, yaitu `Users`, `Categories`, `Items`, `Claims`, `Custody_Records`, dan `Handover_Records`.

### D. Instalasi Frontend

Buka terminal baru, lalu dari folder utama repository jalankan:

```bash
cd frontend
npm install
```

Jalankan frontend:

```bash
npm run dev
```

Frontend secara default dijalankan oleh Vite pada alamat `http://localhost:5173`.

Untuk membuat build frontend:

```bash
npm run build
```

Untuk menjalankan preview hasil build:

```bash
npm run preview
```

### E. Menjalankan Aplikasi

Pastikan backend dan frontend berjalan pada terminal masing-masing:

- Backend: `http://localhost:5000`
- Frontend: `http://localhost:5173`

Buka alamat frontend melalui browser untuk mulai menggunakan aplikasi.

### F. Pengujian Health Check Backend

Setelah backend berjalan dan konfigurasi Oracle sudah benar, buka alamat berikut melalui browser atau Postman:

```http
GET http://localhost:5000/api/health
```

Jika koneksi Oracle berhasil, endpoint mengembalikan HTTP status `200` dengan informasi keberhasilan koneksi. Jika gagal, periksa kembali status Oracle Database dan nilai variabel koneksi pada file `.env`.

## 10. Tantangan, Pembelajaran, dan Roadmap / Fitur Mendatang

### Tantangan dan Cara Mengatasi

Salah satu tantangan dalam pengembangan MIPA-Temu adalah merancang proses klaim barang agar tidak mudah disalahgunakan oleh orang yang bukan pemiliknya. Untuk mengatasi hal tersebut, sistem menggunakan mekanisme Blind Verification, yaitu verifikasi dengan informasi khusus yang tidak ditampilkan secara terbuka pada katalog.

Tantangan lainnya adalah menjaga agar riwayat barang tetap jelas sejak ditemukan sampai dikembalikan. Karena itu, disediakan Chain of Custody dan Handover Confirmation untuk membantu mencatat perpindahan serta proses serah terima barang.

### Pembelajaran

Melalui pengembangan proyek ini, tim memperoleh pengalaman dalam membangun aplikasi web yang melibatkan frontend, backend, dan database. Tim juga belajar menghubungkan React dengan API Express, mengelola data menggunakan Oracle Database, menguji endpoint, serta membagi tanggung jawab pengembangan berdasarkan bagian masing-masing.

### Roadmap / Fitur Mendatang

Beberapa pengembangan yang dapat dipertimbangkan selanjutnya:

- Menambahkan notifikasi ketika terdapat barang yang kemungkinan sesuai dengan laporan kehilangan pengguna.
- Menyediakan riwayat laporan dan klaim yang lebih mudah diakses pengguna.
- Mengembangkan tampilan agar lebih nyaman digunakan melalui perangkat mobile.
- Menambahkan penyempurnaan pada proses pencarian dan filter barang.
- Meningkatkan pengujian keamanan dan fungsionalitas sebelum aplikasi digunakan secara lebih luas.

## 11. Anggota Kelompok

| Nama | Tanggung Jawab |
|---|---|
| Kyandaru Annisa Putri| Database dan Testing |
| Rahadatul Qudsi | Frontend Development |
| Lukmanul Hakim | Backend Development |

## 12. Konteks Pengembangan

MIPA-Temu dikembangkan sebagai proyek Ujian Akhir Semester (UAS) pada Program Studi Informatika, Fakultas Matematika dan Ilmu Pengetahuan Alam, Universitas Syiah Kuala.

---

**MIPA-Temu — Mencari, Memverifikasi, Mengembalikan.**
