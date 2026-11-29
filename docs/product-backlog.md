# Product Backlog FINDLIB

## 1. Informasi Dokumen

- **Nama proyek:** FINDLIB (Find Library)
- **Judul proyek:** Sistem Informasi Ketersediaan Buku di Ruang Baca FMIPA Universitas Halu Oleo Berbasis Web
- **Metode pengembangan:** Agile dengan kerangka kerja Scrum
- **Durasi proyek:** 4 minggu
- **Jumlah Sprint:** 4
- **Status dokumen:** Final
- **Status pengembangan fitur:** Telah diimplementasikan

## 2. Tujuan Product Backlog

Product Backlog merupakan daftar kebutuhan dan fitur yang menjadi dasar pengembangan sistem FINDLIB.

Dokumen ini bertujuan untuk:

1. Menjelaskan fitur yang akan dikembangkan dalam sistem.
2. Menentukan prioritas kebutuhan pengguna.
3. Menjadi pedoman bagi tim dalam melaksanakan Sprint Planning.
4. Menentukan kriteria penerimaan setiap fitur.
5. Menjadi dasar evaluasi hasil pengembangan pada Sprint Review.

## 3. Daftar Product Backlog

Daftar Product Backlog disusun berdasarkan BAB V bagian 5.3 pada laporan FINDLIB.

| ID | Product Backlog Item | Prioritas | Target Sprint | Status Pengembangan |
|---|---|---|---|---|
| PB-01 | Beranda dan katalog buku tanpa login | Tinggi | 2 | Telah diimplementasikan |
| PB-02 | Pencarian berdasarkan judul, penulis, dan kategori | Tinggi | 2 | Telah diimplementasikan |
| PB-03 | Detail buku, lokasi rak, stok, dan status ketersediaan | Tinggi | 2 | Telah diimplementasikan |
| PB-04 | Login, logout Admin, dan dashboard | Tinggi | 2–3 | Telah diimplementasikan |
| PB-05 | CRUD data buku dan pembaruan stok otomatis | Tinggi | 3 | Telah diimplementasikan |
| PB-06 | Pengelolaan kategori, lokasi rak, akun, dan riwayat stok | Sedang | 3–4 | Telah diimplementasikan |

## 4. Rincian Product Backlog dan Acceptance Criteria

### PB-01 — Beranda dan Katalog Buku

**User Story:**

Sebagai Pengunjung, saya ingin melihat halaman beranda dan katalog buku agar dapat mengetahui koleksi buku yang tersedia di Ruang Baca FMIPA tanpa harus login.

**Prioritas:** Tinggi

**Target Sprint:** Sprint 2

**Acceptance Criteria:**

- AC-01: Pengunjung dapat membuka halaman beranda FINDLIB tanpa login.
- AC-02: Pengunjung dapat membuka halaman katalog buku tanpa login.
- AC-03: Sistem menampilkan daftar koleksi buku yang tersimpan di database.
- AC-04: Sistem menampilkan informasi utama buku pada katalog.
- AC-05: Pengunjung dapat memilih buku untuk melihat informasi detailnya.
- AC-06: Tampilan website dapat diakses melalui perangkat desktop maupun ponsel.
- AC-07: Pengunjung tidak dapat mengakses halaman pengelolaan Admin.

**Kriteria penerimaan:** Fitur diterima apabila halaman beranda dan katalog dapat diakses serta menampilkan informasi koleksi buku dengan benar.

### PB-02 — Pencarian Buku

**User Story:**

Sebagai Pengunjung, saya ingin mencari buku berdasarkan judul, penulis, atau kategori agar dapat menemukan buku yang dibutuhkan dengan lebih mudah.

**Prioritas:** Tinggi

**Target Sprint:** Sprint 2

**Acceptance Criteria:**

- AC-01: Sistem menyediakan kolom pencarian buku.
- AC-02: Pengunjung dapat mencari buku berdasarkan judul.
- AC-03: Pengunjung dapat mencari buku berdasarkan nama penulis.
- AC-04: Pengunjung dapat menyaring buku berdasarkan kategori.
- AC-05: Sistem menampilkan hasil pencarian yang sesuai dengan kata kunci.
- AC-06: Sistem menampilkan informasi apabila buku tidak ditemukan.
- AC-07: Pengunjung dapat mengatur ulang pencarian untuk melihat seluruh koleksi.

**Kriteria penerimaan:** Fitur diterima apabila pencarian dan penyaringan buku dapat menampilkan hasil sesuai kata kunci atau kategori yang dipilih.

### PB-03 — Detail dan Ketersediaan Buku

**User Story:**

Sebagai Pengunjung, saya ingin melihat detail buku, lokasi rak, jumlah stok, dan status ketersediaan agar dapat mengetahui informasi buku sebelum datang ke ruang baca.

**Prioritas:** Tinggi

**Target Sprint:** Sprint 2

**Acceptance Criteria:**

- AC-01: Sistem menampilkan detail buku yang dipilih.
- AC-02: Sistem menampilkan nomor katalog, judul, penulis, penerbit, tahun terbit, dan kategori.
- AC-03: Sistem menampilkan kode dan nama lokasi rak.
- AC-04: Sistem menampilkan jumlah stok buku.
- AC-05: Sistem menampilkan status "Tersedia" apabila jumlah stok lebih dari 0.
- AC-06: Sistem menampilkan status "Tidak Tersedia" apabila jumlah stok sama dengan 0.
- AC-07: Sistem menampilkan waktu pembaruan terakhir informasi ketersediaan.
- AC-08: Informasi yang ditampilkan sesuai dengan data buku yang tersimpan di database.

**Kriteria penerimaan:** Fitur diterima apabila informasi detail, lokasi rak, jumlah stok, dan status ketersediaan buku ditampilkan sesuai data yang tersimpan.

### PB-04 — Login, Logout, dan Dashboard Admin

**User Story:**

Sebagai Admin, saya ingin melakukan login dan mengakses dashboard agar dapat mengelola sistem serta memantau ringkasan koleksi buku.

**Prioritas:** Tinggi

**Target Sprint:** Sprint 2–3

**Acceptance Criteria:**

- AC-01: Sistem menyediakan halaman login Admin.
- AC-02: Admin dapat login menggunakan username atau email dan kata sandi yang valid.
- AC-03: Sistem menolak login apabila kredensial tidak sesuai atau akun tidak aktif.
- AC-04: Admin yang berhasil login dapat mengakses dashboard.
- AC-05: Dashboard menampilkan ringkasan jumlah judul buku, total eksemplar, buku tersedia, dan buku tidak tersedia.
- AC-06: Pengguna yang belum login tidak dapat mengakses halaman pengelolaan Admin.
- AC-07: Admin dapat melakukan logout.
- AC-08: Setelah logout, sesi Admin berakhir dan halaman pengelolaan memerlukan login kembali.

**Kriteria penerimaan:** Fitur diterima apabila proses autentikasi, pembatasan akses, tampilan dashboard, dan logout berjalan sesuai ketentuan.

### PB-05 — CRUD Data Buku dan Pembaruan Stok Otomatis

**User Story:**

Sebagai Admin, saya ingin mengelola data buku dan memperbarui jumlah stok agar informasi koleksi yang ditampilkan kepada pengunjung tetap sesuai dengan kondisi buku di ruang baca.

**Prioritas:** Tinggi

**Target Sprint:** Sprint 3

**Acceptance Criteria:**

- AC-01: Admin dapat menambahkan data buku baru.
- AC-02: Admin dapat melihat daftar koleksi buku.
- AC-03: Admin dapat mengubah informasi buku yang sudah tersimpan.
- AC-04: Admin dapat menghapus data buku yang sudah tidak berlaku.
- AC-05: Admin dapat memperbarui jumlah stok buku.
- AC-06: Sistem menolak jumlah stok negatif atau input stok yang tidak valid.
- AC-07: Perubahan data buku berhasil disimpan ke database.
- AC-08: Perubahan jumlah stok secara otomatis memperbarui status ketersediaan buku.
- AC-09: Sistem mencatat perubahan stok ke dalam riwayat pembaruan.
- AC-10: Pengunjung tidak dapat mengubah data buku maupun jumlah stok.

**Kriteria penerimaan:** Fitur diterima apabila proses tambah, lihat, ubah, hapus, dan pembaruan stok dapat dilakukan serta perubahan tersimpan sesuai data yang dimasukkan.

### PB-06 — Pengelolaan Kategori, Lokasi Rak, Akun Admin, dan Riwayat Stok

**User Story:**

Sebagai Admin, saya ingin mengelola kategori, lokasi rak, akun pengelola, dan melihat riwayat perubahan stok agar pengelolaan koleksi buku dapat dilakukan secara terstruktur.

**Prioritas:** Sedang

**Target Sprint:** Sprint 3–4

**Acceptance Criteria:**

**A. Pengelolaan Kategori dan Lokasi Rak**

- AC-01: Admin dapat melihat daftar kategori buku.
- AC-02: Admin dapat menambahkan dan mengubah data kategori.
- AC-03: Admin dapat menghapus kategori sesuai ketentuan relasi data.
- AC-04: Admin dapat melihat daftar lokasi rak.
- AC-05: Admin dapat menambahkan dan mengubah data lokasi rak.
- AC-06: Admin dapat menghapus data lokasi rak sesuai ketentuan relasi data.
- AC-07: Data kategori dan lokasi rak ditampilkan sesuai informasi buku yang tersimpan.

**B. Pengelolaan Akun Admin**

- AC-08: Admin dapat melihat daftar akun pengelola.
- AC-09: Admin dapat menambahkan akun pengelola baru.
- AC-10: Admin dapat mengubah informasi akun pengelola.
- AC-11: Admin dapat mengganti kata sandi akun.
- AC-12: Admin dapat menonaktifkan akun pengelola.
- AC-13: Sistem menampilkan status akun, seperti Aktif dan Nonaktif.

**C. Riwayat Perubahan Stok**

- AC-14: Sistem mencatat setiap perubahan stok yang berhasil dilakukan.
- AC-15: Riwayat stok menampilkan nama buku, Admin yang melakukan perubahan, stok sebelum perubahan, stok setelah perubahan, dan waktu perubahan.
- AC-16: Admin dapat melihat daftar riwayat perubahan stok.
- AC-17: Admin dapat mencari riwayat berdasarkan judul buku atau nama Admin.
- AC-18: Pengunjung tidak dapat mengakses halaman pengelolaan akun maupun riwayat stok.

**Kriteria penerimaan:** Fitur diterima apabila pengelolaan kategori, lokasi rak, akun Admin, dan riwayat perubahan stok dapat digunakan sesuai fungsi masing-masing.

## 5. Dasar Penentuan Prioritas

Prioritas Product Backlog ditentukan berdasarkan:

1. Kebutuhan utama pengunjung untuk mencari dan mengetahui ketersediaan buku.
2. Kebutuhan Admin dalam mengelola data koleksi dan memperbarui stok.
3. Ketergantungan antarfitur dalam sistem.
4. Durasi pengembangan selama empat minggu.
5. Manfaat fitur terhadap tujuan utama pengembangan FINDLIB.

Fitur beranda, katalog, pencarian, detail buku, autentikasi Admin, dan pengelolaan data koleksi menjadi prioritas utama pengembangan.

## 6. Rencana Pengembangan per Sprint

Rencana Sprint disesuaikan dengan BAB V bagian 5.4 pada laporan FINDLIB.

### Sprint 1 — Analisis Kebutuhan dan Perancangan

**Kegiatan:**
- Melaksanakan kickoff proyek.
- Mengidentifikasi kebutuhan sistem.
- Menyusun Product Backlog.
- Membuat rancangan UML dan ERD.
- Membuat wireframe antarmuka FINDLIB.

**Target hasil:** Dokumen kebutuhan dan rancangan sistem FINDLIB.

### Sprint 2 — Implementasi Fitur Pengunjung dan Login Admin

**Kegiatan:**
- Mengembangkan halaman beranda dan katalog buku.
- Mengembangkan fitur pencarian buku.
- Mengembangkan halaman detail buku.
- Mengembangkan informasi stok dan status ketersediaan.
- Mengembangkan fitur login Admin.

**Target hasil:** Fitur pencarian, katalog, detail buku, dan autentikasi dasar.

### Sprint 3 — Implementasi Pengelolaan Koleksi Buku

**Kegiatan:**
- Mengembangkan dashboard Admin.
- Mengembangkan fitur tambah, lihat, ubah, dan hapus data buku.
- Mengembangkan pengelolaan kategori buku.
- Mengembangkan pengelolaan lokasi rak.
- Mengembangkan pembaruan stok dan status ketersediaan otomatis.

**Target hasil:** Fitur pengelolaan koleksi buku yang terintegrasi.

### Sprint 4 — Integrasi, Pengujian, dan Penyempurnaan

**Kegiatan:**
- Mengembangkan riwayat perubahan stok.
- Melakukan integrasi seluruh fitur sistem.
- Melakukan perbaikan berdasarkan hasil evaluasi.
- Melakukan Black Box Testing.
- Melakukan White Box Testing.
- Menyusun dokumentasi hasil pengujian.

**Target hasil:** Prototipe FINDLIB yang telah melalui proses pengujian dan dokumentasi hasil pengujian.

## 7. Definition of Done

Suatu Product Backlog Item dapat dinyatakan selesai apabila:

1. Fitur telah diimplementasikan sesuai kebutuhan.
2. Fitur telah terintegrasi dengan komponen sistem yang diperlukan.
3. Seluruh acceptance criteria telah terpenuhi.
4. Pengujian terhadap fitur telah dilakukan.
5. Tidak terdapat kesalahan kritis yang menghalangi penggunaan fitur.
6. Perubahan kode telah ditinjau dan digabungkan melalui GitHub.
7. Product Owner telah memeriksa kesesuaian fitur dengan kebutuhan sistem.
