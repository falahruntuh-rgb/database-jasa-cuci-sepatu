# D09 – Laporan Teknis
## Database Pengelolaan Jasa Cuci Sepatu

### 1. Pendahuluan

Proyek ini dibuat untuk membantu pengelolaan usaha jasa cuci sepatu melalui database. Database digunakan untuk menyimpan data pelanggan, pegawai, layanan, pesanan, pembayaran, dan riwayat status pesanan.

Database dibuat menggunakan Oracle Database dan dikelola melalui Oracle SQL Developer.

### 2. Tujuan Proyek

Tujuan dari proyek ini adalah:
- Mempermudah penyimpanan data pelanggan.
- Mengelola data pegawai dan layanan.
- Mencatat pesanan pelanggan.
- Mengelola pembayaran.
- Memantau status pesanan.
- Menyediakan informasi melalui query SQL.

### 3. Perancangan Database

Database terdiri dari tujuh tabel utama, yaitu:

1. PELANGGAN
2. PEGAWAI
3. LAYANAN
4. PESANAN
5. DETAIL_PESANAN
6. PEMBAYARAN
7. RIWAYAT_STATUS

Setiap tabel memiliki hubungan menggunakan primary key dan foreign key agar data saling terhubung dan lebih teratur.

### 4. Implementasi Database

Implementasi dilakukan menggunakan Oracle SQL. Beberapa proses yang dikerjakan meliputi:

- Membuat tabel menggunakan CREATE TABLE.
- Memasukkan data menggunakan INSERT.
- Menampilkan data menggunakan SELECT.
- Menggabungkan tabel menggunakan JOIN.
- Mengelompokkan data menggunakan GROUP BY dan HAVING.
- Mengambil data menggunakan subquery.
- Mengelola transaksi menggunakan COMMIT, ROLLBACK, dan SAVEPOINT.
- Membuat VIEW untuk menampilkan informasi.
- Membuat INDEX untuk mendukung pencarian data.
- Menggunakan PL/SQL berupa TRIGGER, CURSOR, dan EXCEPTION.

### 5. Pengujian Database

Pengujian dilakukan melalui Oracle SQL Developer untuk memastikan setiap bagian database dapat berjalan sesuai fungsinya.

Pengujian meliputi pembuatan tabel, pengisian data, query, transaksi, VIEW, INDEX, dan PL/SQL.

Bukti pengujian berupa screenshot hasil eksekusi SQL akan disimpan pada folder evidence di repository GitHub.

### 6. Hasil dan Pembahasan

Database ini menyediakan penyimpanan data yang terstruktur untuk kegiatan usaha jasa cuci sepatu. Data pelanggan, pegawai, layanan, pesanan, dan pembayaran dapat saling dihubungkan sehingga informasi lebih mudah diperoleh.

Penggunaan query SQL membantu menampilkan informasi pesanan dan pembayaran. Selain itu, trigger dapat digunakan untuk mencatat perubahan status pesanan ke dalam tabel riwayat_status.

### 7. Kesimpulan

Berdasarkan perancangan dan implementasi yang dilakukan, database jasa cuci sepatu dibuat untuk membantu proses pencatatan dan pengelolaan data usaha.

Dengan menggunakan Oracle Database, data dapat disimpan secara terstruktur dan informasi dapat ditampilkan melalui query SQL. Pengembangan selanjutnya dapat dilakukan dengan menambahkan fitur sesuai kebutuhan usaha.

### 8. Teknologi yang Digunakan

- Oracle Database
- Oracle SQL Developer
- SQL
- PL/SQL
- GitHub

### 9. Anggota Kelompok

- Christhoper Angriawan Mandagie
- Muammar Falah Rabbani