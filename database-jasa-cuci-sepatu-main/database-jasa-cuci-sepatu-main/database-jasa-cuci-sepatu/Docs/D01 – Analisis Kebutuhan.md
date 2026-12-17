# D01 – Analisis Kebutuhan
## Sistem Database Pengelolaan Jasa Cuci Sepatu

### 1. Latar Belakang
Usaha jasa cuci sepatu membutuhkan pencatatan data yang rapi agar kegiatan operasional berjalan dengan baik. Data yang perlu dicatat meliputi pelanggan, pegawai, layanan, pesanan, dan pembayaran.

Jika pencatatan masih dilakukan secara manual, pemilik usaha dapat mengalami kesulitan saat mencari data pelanggan, mengetahui status pesanan, menghitung pembayaran, dan melihat riwayat pekerjaan.

Oleh karena itu, dibuat database pengelolaan jasa cuci sepatu menggunakan Oracle Database untuk membantu menyimpan dan mengelola data tersebut.

### 2. Tujuan Sistem
Tujuan pembuatan database ini adalah:
- Menyimpan data pelanggan dan pegawai.
- Menyimpan daftar layanan beserta harganya.
- Mencatat pesanan pelanggan.
- Mencatat detail layanan yang dipesan.
- Menyimpan data pembayaran.
- Memantau status pesanan dan riwayat perubahannya.

### 3. Kebutuhan Fungsional
Sistem database diharapkan dapat:
1. Menambahkan, melihat, dan mengelola data pelanggan.
2. Menambahkan dan melihat data pegawai.
3. Menyimpan informasi layanan dan harga.
4. Mencatat pesanan pelanggan.
5. Mencatat layanan dan jumlah sepatu pada setiap pesanan.
6. Mencatat pembayaran pelanggan.
7. Melihat status pesanan dan riwayat perubahannya.
8. Menampilkan informasi melalui query SQL.

### 4. Kebutuhan Nonfungsional
- Database menggunakan Oracle.
- Data memiliki primary key dan foreign key.
- Database menggunakan constraint untuk menjaga data tetap sesuai aturan.
- Query dapat digunakan untuk mencari dan menampilkan informasi.
- Data dapat dikelola melalui Oracle SQL Developer.

### 5. Ruang Lingkup
Proyek ini berfokus pada pengelolaan data pelanggan, pegawai, layanan, pesanan, detail pesanan, pembayaran, dan riwayat status. Sistem dibuat sebagai implementasi database untuk membantu proses pencatatan usaha jasa cuci sepatu.