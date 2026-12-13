# SIAP BSANP · Ringkasan pembaruan V4 + V5

Pembaruan ini ditujukan untuk server yang sudah menjalankan SIAP NIA v6. Arsip `SIAP_7_NIA_v6.tar.gz` di repositori ini berisi versi sebelumnya. Paket V4 + V5 dan panduan pemasangannya tidak dipublikasikan di sini.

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
