# D02 – Entity Relationship Diagram (ERD)

## Database Pengelolaan Jasa Cuci Sepatu

Database ini memiliki 7 tabel yang saling berhubungan untuk mengelola kegiatan usaha jasa cuci sepatu.

```mermaid
erDiagram
    PELANGGAN ||--o{ PESANAN : membuat
    PEGAWAI ||--o{ PESANAN : menangani
    PESANAN ||--o{ DETAIL_PESANAN : memiliki
    LAYANAN ||--o{ DETAIL_PESANAN : digunakan
    PESANAN ||--o{ PEMBAYARAN : menerima
    PESANAN ||--o{ RIWAYAT_STATUS : memiliki

    PELANGGAN {
        NUMBER id_pelanggan PK
        VARCHAR2 nama_pelanggan
        VARCHAR2 no_telepon
    }

    PEGAWAI {
        NUMBER id_pegawai PK
        VARCHAR2 nama_pegawai
        VARCHAR2 jabatan
    }

    LAYANAN {
        NUMBER id_layanan PK
        VARCHAR2 nama_layanan
        NUMBER harga
    }

    PESANAN {
        NUMBER id_pesanan PK
        NUMBER id_pelanggan FK
        NUMBER id_pegawai FK
        DATE tanggal_masuk
        VARCHAR2 status_pesanan
        VARCHAR2 status_pengambilan
    }

    DETAIL_PESANAN {
        NUMBER id_detail PK
        NUMBER id_pesanan FK
        NUMBER id_layanan FK
        NUMBER jumlah_sepatu
        NUMBER harga_saat_pesan
    }

    PEMBAYARAN {
        NUMBER id_pembayaran PK
        NUMBER id_pesanan FK
        DATE tanggal_bayar
        NUMBER jumlah_bayar
        VARCHAR2 metode_bayar
    }

    RIWAYAT_STATUS {
        NUMBER id_riwayat PK
        NUMBER id_pesanan FK
        VARCHAR2 status_lama
        VARCHAR2 status_baru
        TIMESTAMP waktu_perubahan
        VARCHAR2 keterangan
    }
```

## Penjelasan Relasi

1. PELANGGAN dan PESANAN: satu pelanggan dapat membuat beberapa pesanan.
2. PEGAWAI dan PESANAN: satu pegawai dapat menangani beberapa pesanan.
3. PESANAN dan DETAIL_PESANAN: satu pesanan dapat memiliki beberapa detail layanan.
4. LAYANAN dan DETAIL_PESANAN: satu jenis layanan dapat digunakan pada beberapa detail pesanan.
5. PESANAN dan PEMBAYARAN: satu pesanan dapat memiliki beberapa catatan pembayaran.
6. PESANAN dan RIWAYAT_STATUS: satu pesanan dapat memiliki beberapa riwayat perubahan status.

Primary key digunakan sebagai identitas setiap data, sedangkan foreign key digunakan untuk menghubungkan tabel yang saling berhubungan.