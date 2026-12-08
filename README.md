# Sistem Informasi Pengelolaan Arsip Dokumen Administrasi Siswa

## Deskripsi

Aplikasi web untuk mengelola arsip dokumen administrasi siswa di SMP 1 Muhammadiyah Negara Batin, yaitu dokumen identitas (akta kelahiran, kartu keluarga, KTP orang tua) dan dokumen akademik (ijazah, rapor, sertifikat). Dokumen disimpan secara digital dan terpusat, dapat dicari dan diverifikasi, serta diakses sesuai peran pengguna: admin, guru wali kelas, dan siswa. Aplikasi ini juga mencatat aktivitas pengguna dan menyediakan backup serta pemulihan data. Proyek ini dibuat untuk UAS Administrasi Digital, Program Studi S-1 Pendidikan Teknologi Informasi, Universitas Lampung, 2026.

## Teknologi

- HTML, CSS, PHP, JavaScript
- Bootstrap [versi]
- MySQL
- XAMPP (Apache dan MySQL)
- Git dan GitHub

## Fitur

- Login dan logout dengan tiga peran (admin, guru, siswa) dan dashboard sesuai peran
- CRUD data siswa, kelas, kategori dokumen, dan pengguna
- Unggah, lihat, ubah, dan hapus dokumen (PDF, JPG, PNG)
- Verifikasi dokumen (menunggu, terverifikasi, ditolak)
- Pencarian, filter, dan indikator kelengkapan berkas
- Log aktivitas pengguna
- Backup dan pemulihan data
- Validasi input dan tampilan responsif

## Instalasi

1. Pasang XAMPP, lalu jalankan Apache dan MySQL.
2. Clone repositori ke folder `htdocs`:
   ```bash
   git clone https://github.com/CindyFatikaSari15/arsip-sekolah.git C:/xampp/htdocs/arsip-siswa
   ```
3. Buka `http://localhost/phpmyadmin`, buat database `arsip_siswa`, lalu impor `database/arsip_siswa.sql`.
4. Salin `config/database.example.php` menjadi `config/database.php`, lalu sesuaikan host, user, password, dan nama database.
5. Pastikan folder `uploads/` dapat ditulis oleh server.
6. Buka `http://localhost/arsip_siswa/` di browser.

## Penggunaan

Akun demo (data dummy):

| Peran | Username | Password |
|---|---|---|
| Admin | siqi | siqi1234 |
| Guru | cindy | cyn123 |
| Siswa | 012345 | ines123 |

- **Admin:** isi data kelas, guru, siswa, dan kategori dokumen. Verifikasi dokumen lewat menu *Verifikasi Dokumen*, lalu jalankan backup lewat *Backup & Pemulihan*.
- **Guru:** buka *Data Siswa Kelas*, lalu unggah dokumen lewat *Arsip Dokumen*.
- **Siswa:** buka *Dokumen Saya*, lalu unggah dokumen yang belum lengkap.
