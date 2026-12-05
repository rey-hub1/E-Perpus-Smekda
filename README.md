# GoRead · E-Perpus Smekda

Aplikasi perpustakaan sekolah berbasis Laravel. Siswa dapat menelusuri katalog, memilih jadwal pinjam, dan melihat riwayat. Petugas mengelola buku, kategori, pengguna, serta transaksi peminjaman dan pengembalian.

## Menjalankan secara lokal

Siapkan PHP 8.2 atau lebih baru, Composer, MySQL, dan Node.js 22.12 atau lebih baru. Gunakan database pengembangan kosong dan isi pengaturan koneksi di `.env` sebelum menjalankan migrasi.

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
npm ci
npm run build
php artisan serve
```

Buka [localhost:8000](http://localhost:8000). Jalankan `npm run dev` di terminal terpisah saat mengubah aset frontend. Jalankan `php artisan test` untuk pengujian Laravel.

Gunakan akun dan data lokal untuk pengujian. Tampilan admin membutuhkan akun dengan peran admin. Jangan memakai data anggota atau kredensial sekolah untuk pengembangan.

## Lisensi

Kode aplikasi asli tersedia di bawah [lisensi MIT](LICENSE). Logo sekolah, foto, sampul buku, dan data perpustakaan atau pengguna dikecualikan dari lisensi ini. Dependensi mengikuti lisensi masing-masing.
