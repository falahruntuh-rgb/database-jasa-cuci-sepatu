# Database Pengelolaan Jasa Cuci Sepatu

## Deskripsi Proyek

Proyek ini merupakan pembuatan database untuk membantu pengelolaan usaha jasa cuci sepatu. Database dibuat menggunakan Oracle Database dan dikelola melalui Oracle SQL Developer.

Database digunakan untuk menyimpan data pelanggan, pegawai, layanan, pesanan, detail pesanan, pembayaran, dan riwayat status.

## Tujuan

- Mengelola data pelanggan dan pegawai.
- Menyimpan informasi layanan dan harga.
- Mencatat pesanan pelanggan.
- Mengelola pembayaran.
- Memantau status dan riwayat pesanan.

## Teknologi

- Oracle Database
- Oracle SQL Developer
- SQL
- PL/SQL
- GitHub

## Struktur Database

Database memiliki 7 tabel utama:

1. PELANGGAN
2. PEGAWAI
3. LAYANAN
4. PESANAN
5. DETAIL_PESANAN
6. PEMBAYARAN
7. RIWAYAT_STATUS

## Struktur Repository

```text
database-jasa-cuci-sepatu/
│
├── README.md
├── 02_Script_Oracle_DEP.sql
│
├── docs/
│   ├── D01_Analisis_Kebutuhan.md
│   ├── D08_Pengujian.md
│   └── D09_Laporan_Teknis.md
│
├── erd/
│   └── ERD.md
│
└── evidence/
    └── screenshot_pengujian/
```

## Cara Menjalankan

1. Buka Oracle SQL Developer.
2. Hubungkan ke database yang digunakan.
3. Buka file `02_Script_Oracle_DEP.sql`.
4. Periksa urutan script sebelum menjalankannya.
5. Jalankan bagian script sesuai kebutuhan.
6. Periksa hasil query melalui worksheet Oracle SQL Developer.

## Pengujian

Pengujian dilakukan menggunakan Oracle SQL Developer. Bukti hasil pengujian berupa screenshot akan disimpan pada folder `evidence`.

## Dokumentasi

Dokumentasi proyek mencakup:
- D01: Analisis Kebutuhan
- D02: Perancangan Database dan ERD
- D03: Implementasi Database
- D04: Pengisian Data
- D05: Query Database
- D06: Transaksi dan VIEW
- D07: Index dan PL/SQL
- D08: Pengujian
- D09: Laporan Teknis

## Anggota Kelompok

- Christhoper Angriawan Mandagie - 2025071029
- Muammar Falah Rabbani - 2025071042

## Penutup

Proyek ini dibuat sebagai tugas UAS Basis Data dengan studi kasus pengelolaan usaha jasa cuci sepatu menggunakan Oracle Database.