# Software Requirements FINDLIB

## 1. Identitas Dokumen

- **Nama sistem:** FINDLIB (Find Library)
- **Institusi:** FMIPA Universitas Halu Oleo
- **Jenis aplikasi:** Website informasi ketersediaan buku
- **Status:** Final

## 2. Deskripsi Sistem

FINDLIB merupakan sistem informasi berbasis website untuk menampilkan informasi koleksi dan ketersediaan buku Ruang Baca FMIPA Universitas Halu Oleo.

Sistem melibatkan dua aktor utama, yaitu Pengunjung dan Admin. Pengunjung dapat mencari buku berdasarkan judul, penulis, atau kategori tanpa harus login. Admin bertugas mengelola data koleksi buku, kategori, lokasi rak, serta memperbarui stok dan status ketersediaan buku.

## 3. Kebutuhan Fungsional

Kebutuhan fungsional menjelaskan fungsi yang harus disediakan oleh sistem FINDLIB.

### FR-01 — Beranda dan Katalog

**Aktor:** Pengunjung

Sistem harus menampilkan halaman utama FINDLIB dan daftar katalog koleksi buku yang dapat diakses tanpa login.

**Kriteria verifikasi:**
- Pengunjung dapat membuka halaman utama tanpa login.
- Sistem menampilkan daftar koleksi buku yang tersimpan.
- Pengunjung hanya dapat melihat informasi dan tidak dapat mengelola data.

### FR-02 — Pencarian Buku

**Aktor:** Pengunjung

Sistem harus menyediakan fitur pencarian dan penyaringan buku berdasarkan judul, penulis, atau kategori.

**Kriteria verifikasi:**
- Pengunjung dapat memasukkan kata kunci pencarian.
- Sistem menampilkan buku yang sesuai dengan kata kunci.
- Sistem memberikan informasi apabila buku tidak ditemukan.

### FR-03 — Detail dan Lokasi Rak

**Aktor:** Pengunjung

Sistem harus menampilkan detail informasi buku yang dipilih, termasuk informasi lokasi rak tempat buku disimpan.

Informasi buku meliputi:
- Nomor katalog.
- Judul buku.
- Penulis atau pengarang.
- Penerbit.
- Tahun terbit.
- Kategori.
- Kode lokasi rak.
- Nama lokasi rak.

**Kriteria verifikasi:**
- Pengunjung dapat membuka detail buku dari katalog.
- Informasi buku ditampilkan sesuai data yang tersimpan.
- Lokasi rak ditampilkan agar pengunjung mengetahui tempat buku berada.

### FR-04 — Status Ketersediaan

**Aktor:** Pengunjung

Sistem harus menampilkan jumlah stok dan status ketersediaan buku berdasarkan jumlah stok yang tersimpan di database.

**Aturan status ketersediaan:**
- Stok lebih dari 0: Tersedia.
- Stok sama dengan 0: Tidak Tersedia.

**Kriteria verifikasi:**
- Jumlah stok buku ditampilkan.
- Status ketersediaan mengikuti jumlah stok.
- Status diperbarui sesuai perubahan stok yang berhasil disimpan.

### FR-05 — Login Admin

**Aktor:** Admin

Sistem harus menyediakan fitur autentikasi login bagi Admin sebelum mengakses halaman pengelolaan.

**Kriteria verifikasi:**
- Admin dapat login menggunakan kredensial yang valid.
- Sistem menolak login dengan kredensial yang tidak valid.
- Halaman pengelolaan tidak dapat diakses tanpa autentikasi.

### FR-06 — Dashboard Admin

**Aktor:** Admin

Sistem harus menyediakan dashboard yang menampilkan ringkasan statistik koleksi buku untuk membantu Admin memantau data koleksi.

**Kriteria verifikasi:**
- Dashboard hanya dapat diakses oleh Admin yang telah login.
- Sistem menampilkan ringkasan statistik koleksi sesuai data yang tersedia.
- Informasi dashboard mengikuti data terbaru yang tersimpan.

### FR-07 — Tambah Buku

**Aktor:** Admin

Sistem harus memungkinkan Admin menambahkan data koleksi buku baru beserta kategori, lokasi rak, dan stok awal.

**Kriteria verifikasi:**
- Admin dapat membuka formulir penambahan buku.
- Admin dapat mengisi informasi buku.
- Sistem melakukan validasi terhadap data yang dimasukkan.
- Data buku berhasil disimpan dan ditampilkan dalam daftar koleksi.

### FR-08 — Edit Buku

**Aktor:** Admin

Sistem harus memungkinkan Admin memperbarui informasi data buku yang sudah tersimpan.

**Kriteria verifikasi:**
- Admin dapat memilih data buku yang akan diubah.
- Sistem menampilkan informasi buku yang dipilih.
- Admin dapat memperbarui informasi buku.
- Perubahan berhasil disimpan dan ditampilkan pada data terbaru.

### FR-09 — Hapus Buku

**Aktor:** Admin

Sistem harus memungkinkan Admin menghapus data buku yang sudah tidak berlaku dari koleksi.

**Kriteria verifikasi:**
- Admin dapat memilih data buku yang akan dihapus.
- Sistem memproses penghapusan data buku.
- Data buku yang berhasil dihapus tidak lagi ditampilkan dalam daftar koleksi.

### FR-10 — Kelola Stok dan Riwayat

**Aktor:** Admin

Sistem harus memungkinkan Admin memperbarui jumlah stok buku, memperbarui status ketersediaan secara otomatis, dan mencatat riwayat pembaruan stok.

**Kriteria verifikasi:**
- Admin dapat memperbarui jumlah stok buku.
- Sistem menyimpan perubahan stok.
- Status ketersediaan mengikuti jumlah stok terbaru.
- Setiap perubahan stok yang berhasil dicatat dalam riwayat pembaruan.
- Riwayat perubahan stok dapat dilihat oleh Admin.

### FR-11 — Kelola Kategori dan Rak

**Aktor:** Admin

Sistem harus menyediakan fitur pengelolaan kategori buku dan lokasi rak, termasuk penambahan dan perubahan data kategori serta kode lokasi rak.

**Kriteria verifikasi:**
- Admin dapat melihat data kategori dan lokasi rak.
- Admin dapat menambahkan kategori dan lokasi rak.
- Admin dapat mengubah informasi kategori dan kode lokasi rak.
- Data kategori dan rak tersimpan sesuai perubahan yang dilakukan.

### FR-12 — Kelola Akun dan Logout

**Aktor:** Admin

Sistem harus menyediakan fitur pengelolaan akun Admin atau pengelola ruang baca serta fitur logout untuk mengakhiri sesi pengelolaan.

**Kriteria verifikasi:**
- Admin dapat mengakses fitur pengelolaan akun.
- Admin dapat mengelola informasi akun sesuai fitur yang tersedia.
- Admin dapat melakukan logout.
- Setelah logout, sesi pengelolaan berakhir.

## 4. Keterkaitan Kebutuhan dengan Use Case

| Kebutuhan Fungsional | Use Case | Aktor |
|---|---|---|
| FR-01 dan FR-02 — Beranda, katalog, dan pencarian buku | UC-01 | Pengunjung |
| FR-03 dan FR-04 — Detail, lokasi rak, dan status ketersediaan | UC-02 | Pengunjung |
| FR-05 dan FR-12 — Login dan logout Admin | UC-03 | Admin |
| FR-06, FR-07, FR-08, dan FR-09 — Dashboard dan pengelolaan data buku | UC-04 | Admin |
| FR-10 — Kelola stok dan status ketersediaan | UC-05 | Admin |
| FR-11 — Kelola kategori dan lokasi rak | UC-06 | Admin |
| FR-12 — Kelola akun Admin atau petugas | UC-07 | Admin |

## 5. Kebutuhan Nonfungsional

Kebutuhan nonfungsional menjelaskan kualitas dan karakteristik yang harus dimiliki oleh sistem FINDLIB.

### NFR-01 — Functional Suitability

Seluruh fungsi sistem harus berjalan sesuai kebutuhan yang telah ditetapkan.

### NFR-02 — Reliability

Data yang telah disimpan tidak hilang ketika halaman dimuat ulang.

### NFR-03 — Usability

Antarmuka sistem harus mudah dipahami dan digunakan oleh mahasiswa maupun Admin.

### NFR-04 — Security

Halaman pengelolaan Admin hanya dapat diakses setelah proses autentikasi berhasil.

### NFR-05 — Maintainability

Struktur kode dipisahkan berdasarkan fungsi agar lebih mudah dipahami, diperbaiki, dan dikembangkan.

### NFR-06 — Performance Efficiency

Proses pencarian buku dan pemuatan halaman harus memberikan respons yang cepat sehingga pengguna dapat memperoleh informasi dengan mudah.

## 6. Aturan Bisnis

1. Pengunjung dapat mengakses beranda dan katalog buku tanpa login.
2. Hanya Admin yang dapat mengakses fitur pengelolaan sistem.
3. Pencarian buku dilakukan berdasarkan judul, penulis, atau kategori.
4. Status ketersediaan ditentukan berdasarkan jumlah stok yang tersimpan di database.
5. Stok lebih dari 0 menunjukkan status Tersedia.
6. Stok sama dengan 0 menunjukkan status Tidak Tersedia.
7. Setiap perubahan stok yang berhasil dicatat dalam riwayat pembaruan.
8. FINDLIB tidak menyediakan fitur peminjaman, pengembalian, pembayaran denda, maupun reservasi buku.

## 7. Batasan Pengembangan

### 7.1 Teknologi yang Digunakan

- Bahasa pemrograman sisi server: PHP Native.
- Database: MySQL.
- Antarmuka: HTML, CSS, dan JavaScript.
- Lingkungan pengembangan lokal: Laragon.
- Editor kode: Visual Studio Code.
- Kolaborasi dan pengelolaan kode: Git dan GitHub.

### 7.2 Batasan Fitur

Fitur yang dikembangkan:
1. Beranda dan katalog buku.
2. Pencarian buku.
3. Detail buku.
4. Informasi jumlah stok.
5. Status ketersediaan.
6. Login dan logout Admin.
7. Dashboard Admin.
8. Pengelolaan data buku.
9. Pengelolaan stok dan riwayat pembaruan.

Fitur di luar cakupan pengembangan:
1. Peminjaman buku.
2. Pengembalian buku.
3. Pembayaran denda.
4. Reservasi buku.
5. Notifikasi WhatsApp atau email.
6. Integrasi dengan sistem akademik Universitas Halu Oleo.

## 8. Ketentuan Sistem

1. Sistem dirancang untuk Ruang Baca FMIPA Universitas Halu Oleo.
2. Sistem melibatkan dua aktor utama, yaitu Pengunjung dan Admin.
3. Pengunjung dapat memperoleh informasi koleksi buku tanpa harus memiliki akun.
4. Pengelolaan data koleksi dilakukan oleh Admin melalui halaman pengelolaan.
5. Informasi stok dan status ketersediaan mengikuti data yang tersimpan di database.
6. Pengembangan sistem menggunakan metode dan teknologi yang telah ditetapkan dalam proyek FINDLIB.

## 9. Kriteria Penerimaan Keseluruhan Sistem

Sistem FINDLIB memenuhi kriteria penerimaan apabila fungsi-fungsi yang telah ditetapkan dapat berjalan sesuai kebutuhan, dengan ketentuan:

1. Halaman beranda dan katalog dapat diakses tanpa login.
2. Pencarian buku berdasarkan judul, penulis, atau kategori dapat digunakan.
3. Detail buku dan lokasi rak dapat ditampilkan.
4. Jumlah stok dan status ketersediaan ditampilkan sesuai data.
5. Admin dapat melakukan login dan logout.
6. Dashboard Admin dapat menampilkan ringkasan statistik koleksi.
7. Admin dapat menambahkan, mengubah, dan menghapus data buku.
8. Admin dapat memperbarui stok dan melihat riwayat pembaruan.
9. Admin dapat mengelola kategori dan lokasi rak.
10. Admin dapat mengelola akun sesuai fungsi yang tersedia.
11. Akses antara Pengunjung dan Admin dibatasi sesuai hak masing-masing.
12. Sistem tidak menyediakan fitur peminjaman, pengembalian, pembayaran denda, maupun reservasi buku.
