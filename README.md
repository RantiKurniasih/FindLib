# FINDLIB (Find Library)

## Sistem Informasi Ketersediaan Buku Ruang Baca FMIPA Universitas Halu Oleo

FINDLIB (Find Library) merupakan proyek pengembangan aplikasi berbasis website yang bertujuan menyediakan informasi mengenai ketersediaan buku di Ruang Baca Fakultas Matematika dan Ilmu Pengetahuan Alam (FMIPA), Universitas Halu Oleo.

Website ini dirancang untuk membantu pengunjung menemukan informasi buku secara lebih mudah melalui katalog digital. Informasi yang disediakan meliputi judul buku, penulis, kategori, lokasi rak, jumlah stok, dan status ketersediaan.

FINDLIB merupakan sistem informasi ketersediaan buku, bukan sistem peminjaman maupun reservasi buku.

## 1. Latar Belakang

Informasi mengenai koleksi dan ketersediaan buku merupakan salah satu kebutuhan pengguna ruang baca. Untuk mempermudah akses terhadap informasi tersebut, dikembangkan FINDLIB sebagai aplikasi berbasis website.

Melalui FINDLIB, pengunjung dapat mencari informasi buku tanpa harus melakukan login. Sementara itu, admin memiliki akses untuk mengelola data buku dan informasi pendukung agar katalog tetap sesuai dengan data yang tercatat dalam sistem.

Kondisi pengelolaan buku yang sebenarnya di Ruang Baca FMIPA Universitas Halu Oleo masih perlu dikonfirmasi melalui data pendukung yang tersedia.

## 2. Tujuan Pengembangan

Tujuan pengembangan FINDLIB adalah:

1. Menyediakan katalog buku berbasis website.
2. Mempermudah pengunjung mencari informasi buku.
3. Menampilkan informasi lokasi rak dan ketersediaan buku.
4. Membantu admin mengelola data koleksi buku.
5. Menyediakan informasi jumlah stok.
6. Mendukung pengelolaan informasi buku secara terstruktur.

## 3. Aktor Sistem

FINDLIB memiliki dua aktor utama, yaitu pengunjung dan admin.

### A. Pengunjung

Pengunjung merupakan pengguna umum yang dapat mengakses katalog buku tanpa melakukan login.

Hak akses pengunjung:

- Melihat daftar buku.
- Mencari buku berdasarkan informasi yang tersedia.
- Melihat detail buku.
- Melihat kategori dan lokasi rak.
- Melihat jumlah stok dan status ketersediaan.

### B. Admin

Admin merupakan pengguna yang memiliki akun dan hak akses untuk mengelola data sistem.

Hak akses admin:

- Login ke sistem.
- Mengakses dashboard admin.
- Menambah, melihat, mengubah, dan menghapus data buku.
- Mengelola jumlah stok buku.
- Mengelola kategori buku.
- Mengelola lokasi rak.
- Mengelola akun admin.
- Logout dari sistem.

## 4. Fitur Utama

### Fitur Pengunjung

| No. | Fitur | Deskripsi |
|---|---|---|
| 1 | Katalog Buku | Menampilkan halaman beranda dan daftar koleksi buku yang dapat diakses tanpa harus login. |
| 2 | Pencarian Buku | Memudahkan pencarian buku berdasarkan judul, penulis, atau kategori. |
| 3 | Detail Buku | Menampilkan informasi lengkap buku, meliputi No. Katalog, judul, penulis, penerbit, tahun terbit, dan kategori. |
| 4 | Lokasi Rak | Menampilkan kode dan nama lokasi rak penyimpanan buku. |
| 5 | Ketersediaan Buku | Menampilkan jumlah stok aktual dan status ketersediaan buku (Tersedia/Tidak Tersedia). |
| 6 | Antarmuka Responsif | Menyediakan tampilan website yang responsif dan mudah digunakan melalui HP maupun laptop. |
| 7 | Informasi Pembaruan | Menampilkan informasi waktu terakhir pembaruan status ketersediaan buku. |

### Fitur Admin

| No. | Fitur | Deskripsi |
|---|---|---|
| 1 | Login Admin | Memungkinkan admin masuk ke halaman dashboard pengelolaan menggunakan akun yang telah terdaftar. |
| 2 | Dashboard | Menampilkan ringkasan statistik jumlah koleksi buku pada dashboard pengelolaan. |
| 3 | Pengelolaan Data Buku | Memungkinkan admin menambahkan, mengubah, dan menghapus data buku (CRUD). |
| 4 | Pengelolaan Stok Buku | Memungkinkan admin memperbarui jumlah stok buku dengan perubahan status ketersediaan secara otomatis. |
| 5 | Pengelolaan Kategori dan Lokasi Rak | Memungkinkan admin mengelola data kategori buku serta kode lokasi rak penyimpanan. |
| 6 | Pengelolaan Akun Admin | Memungkinkan admin mengelola data akun admin atau pengelola ruang baca. |
| 7 | Data Koleksi dan Riwayat Stok | Memungkinkan admin melihat seluruh data koleksi buku serta riwayat pembaruan stok. |
| 8 | Logout | Memungkinkan admin keluar dari sistem untuk mengakhiri sesi pengelololaan. |

## 5. Batasan Sistem

FINDLIB memiliki batasan sebagai berikut:

1. Sistem berbasis website.
2. Sistem hanya memiliki dua aktor, yaitu Pengunjung dan Admin.
3. Pengunjung tidak memerlukan akun untuk melihat katalog.
4. Fitur pengelolaan hanya dapat diakses oleh admin yang telah login.
5. FINDLIB tidak menyediakan peminjaman buku.
6. FINDLIB tidak menyediakan reservasi buku.
7. FINDLIB tidak menyediakan pembayaran atau transaksi.
8. Informasi ketersediaan berasal dari data stok yang dikelola admin.
9. Sistem tidak menjamin kondisi fisik buku secara real-time tanpa pembaruan data oleh admin.

## 6. Teknologi yang Digunakan
| Teknologi          | Fungsi                                      |
| ------------------ | ------------------------------------------- |
| PHP Native         | Pemrosesan aplikasi pada sisi server        |
| MySQL              | Penyimpanan dan pengelolaan data aplikasi   |
| HTML               | Struktur halaman website                    |
| CSS                | Tampilan dan tata letak website             |
| JavaScript         | Interaksi pada halaman                      |
| Laragon            | Lingkungan pengembangan lokal               |
| Visual Studio Code | Editor kode                                 |
| Google Chrome      | Menjalankan dan menguji aplikasi web        |
| Claude AI          | Membantu mengarahkan penulisan kode program |
| Figma              | Membuat rancangan antarmuka dan wireframe   |
| Git                | Pengelolaan versi kode                      |
| GitHub             | Repository dan kolaborasi tim               |

## 7. Metode Pengembangan

Pengembangan FINDLIB menggunakan metode Agile dengan kerangka kerja Scrum.

Durasi proyek direncanakan selama empat minggu dengan pembagian empat Sprint, masing-masing selama satu minggu.

Kegiatan Scrum yang direncanakan meliputi:

- Sprint Planning.
- Pelaksanaan Sprint.
- Daily Scrum.
- Sprint Review.
- Sprint Retrospective.

## 8. Tim Pengembang

## Kelompok 2 Ilmu Komputer B
| Nama | NIM | Peran |
|---|---|---|
| Ranti Kurniasih | F1G125048 | Scrum Master |
| Kallyn Renanda Putri | F1G125035 | Product Owner |
| Chintia Andana Lestari | F1G125027 | Developer 1 |
| Dwi Anggara | F1G125056 | Developer 2 |
| Nadya Trialika | F1G125045 | Developer 3 |

## 9. Cara Menjalankan Aplikasi

### A. Mengakses Aplikasi FINDLIB

Aplikasi FINDLIB dapat diakses secara online melalui browser tanpa perlu menginstal Laragon atau melakukan konfigurasi database.

1. Buka Google Chrome atau browser lainnya.
2. Masukkan link aplikasi FINDLIB pada kolom alamat browser.
3. Pengguna juga dapat memindai QR Code FINDLIB untuk membuka aplikasi secara langsung.
4. Setelah halaman terbuka, pengguna dapat menggunakan fitur-fitur yang tersedia pada aplikasi FINDLIB.

**Link Aplikasi:** [https://findlib-fmipa-uho.free.nf/](https://findlib-fmipa-uho.free.nf/)

**QR Code Aplikasi:** ![QR Code FINDLIB](qr-code-findlib.jpg)

### B. Menjalankan Aplikasi Secara Lokal (Developer)

Bagi developer yang ingin menjalankan atau mengembangkan aplikasi FINDLIB melalui komputer sendiri, ikuti langkah-langkah berikut:

1. Instal Laragon, Visual Studio Code, dan Git.
2. Buka folder `C:\laragon\www` pada komputer.
3. Buka Git Bash pada folder tersebut.
4. Clone repository FINDLIB menggunakan perintah:

   ```bash
   git clone https://github.com/RantiKurniasih/FindLib.git
   ```

5. Buka Laragon dan klik **Start All** untuk menjalankan Apache dan MySQL.
6. Buka folder `FindLib` menggunakan Visual Studio Code.
7. Buat database sesuai konfigurasi proyek FINDLIB melalui phpMyAdmin.
8. Impor file SQL yang disediakan tim pengembang.
9. Sesuaikan konfigurasi koneksi database dengan pengaturan lokal.
10. Buka browser dan masukkan alamat berikut:

   ```text
   http://localhost/FindLib/
   ```

## 11. Dokumentasi Produk

Dokumentasi kebutuhan dan pengembangan produk tersedia pada:

- [Product Backlog](docs/product-backlog.md)
- [Software Requirements](docs/requirements.md)
- [Sprint Review](docs/sprint-review.md)


## 12. Informasi Proyek

- Nama proyek: FINDLIB (Find Library)
- Institusi: Universitas Halu Oleo
- Fakultas: Matematika dan Ilmu Pengetahuan Alam
- Metode pengembangan: Scrum
- Durasi rencana: 4 minggu
- Repository: [GitHub FINDLIB](https://github.com/RantiKurniasih/FindLib)
