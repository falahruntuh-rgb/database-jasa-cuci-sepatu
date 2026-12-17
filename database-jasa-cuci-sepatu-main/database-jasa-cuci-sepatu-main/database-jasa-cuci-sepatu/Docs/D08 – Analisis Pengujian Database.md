# D08 – Analisis Pengujian Database

## 1. Tujuan Pengujian
Pengujian dilakukan untuk memastikan database jasa cuci sepatu dapat dibuat dan digunakan sesuai kebutuhan. Pengujian dilakukan melalui Oracle SQL Developer.

## 2. Daftar Pengujian
| No. | Pengujian | Hasil yang Diharapkan |
|---|---|---|
| 1 | Membuat 7 tabel | Semua tabel berhasil dibuat |
| 2 | Memasukkan data pelanggan | Data pelanggan tersimpan |
| 3 | Memasukkan data layanan | Data layanan dan harga tersimpan |
| 4 | Menjalankan query JOIN | Informasi pesanan dan pelanggan tampil |
| 5 | Menjalankan GROUP BY | Data dapat dikelompokkan |
| 6 | Menjalankan subquery | Data sesuai kondisi pencarian |
| 7 | Menguji transaksi | COMMIT dan ROLLBACK berjalan sesuai perintah |
| 8 | Membuat VIEW | Informasi dapat ditampilkan melalui VIEW |
| 9 | Membuat INDEX | Index berhasil dibuat |
| 10 | Menguji TRIGGER | Perubahan status tercatat di riwayat |
| 11 | Menguji CURSOR | Data pesanan dapat ditampilkan |
| 12 | Menguji EXCEPTION | Pesan kesalahan khusus muncul sesuai kondisi |

## 3. Analisis Hasil Pengujian
Pengujian dilakukan untuk melihat apakah setiap bagian database berjalan sesuai fungsinya. Pembuatan tabel digunakan untuk memastikan struktur database sudah tersedia. Pengujian INSERT memastikan data dapat disimpan, sedangkan JOIN, GROUP BY, dan subquery digunakan untuk mengambil informasi dari beberapa tabel.

Pengujian transaksi dan VIEW digunakan untuk memeriksa pengelolaan serta penampilan data. Sementara itu, INDEX dan PL/SQL digunakan untuk menguji fitur tambahan pada database.

## 4. Bukti Pengujian
Screenshot hasil pengujian akan dilampirkan pada folder `evidence` di repository GitHub.

Screenshot yang dilampirkan:
1. Hasil pembuatan tabel.
2. Hasil data pelanggan, pegawai, dan layanan.
3. Hasil query JOIN.
4. Hasil GROUP BY dan subquery.
5. Hasil transaksi dan VIEW.
6. Hasil INDEX dan EXPLAIN PLAN.
7. Hasil TRIGGER, CURSOR, dan EXCEPTION.

## 5. Kesimpulan
Melalui pengujian ini, setiap fitur database diperiksa berdasarkan hasil yang diharapkan. Hasil akhir pengujian akan dicatat berdasarkan eksekusi langsung pada Oracle SQL Developer dan dilengkapi screenshot sebagai bukti.