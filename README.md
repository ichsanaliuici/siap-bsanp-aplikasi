# SIAP BSANP · Ringkasan pembaruan V4 + V5

**[Unduh SIAP_Terpadu_V4_V5.tar.gz](https://github.com/ichsanaliuici/siap-bsanp-aplikasi/raw/4b7e7ec4225ab9cd24535ffcbfbe9ff10cdf4699/SIAP_Terpadu_V4_V5.tar.gz)** · [Lihat berkas di GitHub](./SIAP_Terpadu_V4_V5.tar.gz)

Untuk server Linux dengan systemd yang sudah menjalankan **SIAP NIA v6**, gunakan paket gabungan di atas. Arsip `SIAP_7_NIA_v6.tar.gz` berisi versi sebelumnya. Server kosong memerlukan aplikasi dasar, database dan layanan yang sudah dikonfigurasi.

Baca `README.md` di dalam arsip dan jalankan simulasi sebelum pemasangan. Pastikan cadangan database dapat dipulihkan. Pembaruan kode Python akan memulai ulang layanan SIAP.

SHA-256 paket V4 + V5

`ec8616e4ba8b5736486dafcb3e10492b01870681c56b40ac949c386a5cbbfcc1`

## V4 · Penugasan dan manajemen akun

| Fitur | Perubahan bagi pengguna |
| --- | --- |
| **Sinkronisasi asesor pengganti** | Admin dapat memeriksa NPSN, posisi dan NIA pengganti sebelum mengonfirmasi perubahan. Akses lama pada posisi itu berakhir dan asesor pengganti mulai dari 0%. |
| **Manajemen Akun BAN-P** | Admin di 34 provinsi dapat mengelola akun sekolah dan asesor di wilayahnya serta melihat log aktivitas provinsi. Admin pusat menangani NIA lintas provinsi. |
| **Reset sandi massal** | Admin pusat dan BAN-P dapat memilih 2–20 akun, termasuk dari daftar Excel. Setiap pengguna mendapat sandi acak berbeda. Opsi **Wajib ganti saat login berikutnya** secara default tidak tercentang untuk reset massal. |

## V5 · Tampilan hasil reset

Setelah reset sandi acak berhasil, admin dapat melihat jumlah akun dan menyalin sandi per baris. Tombol **Tutup** dan **Unduh CSV** tetap terlihat saat daftar digulir. Pesan keamanan mengikuti pilihan wajib ganti sandi.

> Daftar hanya tampil sekali. CSV memuat sandi tanpa enkripsi. Sampaikan setiap sandi secara pribadi kepada pemilik akun dan hapus salinan yang tidak diperlukan.

## Dampak pada data

Pemasangan tidak mengganti database, mereset sandi, atau menghapus isian sekolah dan penilaian asesor. Perubahan data terjadi saat admin menggunakan fitur berikut.

- **Reset sandi** memperbarui sandi dan mengakhiri sesi aktif akun terpilih. Jawaban, penilaian dan bukti tetap utuh.
- **Penggantian asesor** memerlukan konfirmasi terpisah untuk mengarsipkan pekerjaan individu asesor lama. Isian sekolah dan pekerjaan asesor pasangannya tetap utuh. Sistem memblokir penggantian jika sudah ada draf atau nilai kelompok, finalisasi, keputusan, atau data integrasi bersama.

