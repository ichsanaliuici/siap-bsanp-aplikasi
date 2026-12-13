# SIAP BSANP · SIAP Terpadu V7.1

**[Unduh SIAP_Terpadu_V7.1.tar.gz](https://github.com/ichsanaliuici/siap-bsanp-aplikasi/raw/main/SIAP_Terpadu_V7.1.tar.gz)** · [Lihat berkas di GitHub](./SIAP_Terpadu_V7.1.tar.gz)

## V7.1 — Reset satu akun oleh BAN-P

Di **Manajemen Akun** provinsi, pilih satu sekolah atau asesor yang menjadi kewenangan BAN-P. Buka **Ubah Password**, lalu pilih **Password acak unik** atau **Buat password baru**. Konfirmasi dengan password BAN-P Anda.

- **Wajib ganti saat login berikutnya** awalnya kosong. Pengguna dapat langsung masuk dengan sandi hasil reset.
- Jika dicentang, pengguna harus membuat sandi baru saat masuk berikutnya. Pilihan tetap sama ketika berpindah metode.
- Admin pusat dan reset massal tetap mengikuti aturan sebelumnya. Sandi dan status akun lama tidak berubah saat paket dipasang. Pilihan baru berlaku saat reset dilakukan.

V7.1 tetap mencakup perbaikan login NPSN berhuruf dari V7. Setelah aktivasi, tekan Ctrl+F5 sebelum membuka formulir.

[Arsip V7](./SIAP_Terpadu_V7.tar.gz) · [Arsip V4 + V5](./SIAP_Terpadu_V4_V5.tar.gz)

Untuk server Linux dengan systemd yang sudah menjalankan **SIAP NIA v6**, gunakan paket gabungan di atas. Arsip `SIAP_7_NIA_v6.tar.gz` berisi versi sebelumnya. Server kosong memerlukan aplikasi dasar, database dan layanan yang sudah dikonfigurasi.

Baca `README.md` di dalam arsip dan jalankan simulasi sebelum pemasangan. Pastikan cadangan database dapat dipulihkan. Pembaruan kode Python akan memulai ulang layanan SIAP.

SHA-256 paket V7.1

`d175a4b5f3c186ac0bd831860b90b0441dcef66762172606cde4005b9c652e50`

## Perbaikan login sekolah dengan NPSN berhuruf

Login sekolah menerima huruf besar atau kecil pada NPSN. Sandi tetap dibedakan berdasarkan huruf besar dan kecil. Jika dua akun sekolah cocok, login ditolak agar admin dapat memeriksa duplikasi. Jangan reset sandi lagi hanya karena penulisan NPSN.

Dari V7 standar, simulasi mencantumkan `assignment_sync.py`, `dist/portal.js` dan `dist/index.html`. Versi sebelumnya mungkin memerlukan berkas tambahan. Hentikan jika versi atau layanan tidak sesuai.

### Pemasangan di server lain

Ekstrak arsip ke folder baru di luar aplikasi.

```bash
tar -xzf SIAP_Terpadu_V7.1.tar.gz
cd SIAP_Terpadu_V7.1
```

 Di folder hasil ekstraksi yang berisi `siap.py`, jalankan perintah berikut sebagai root. Ganti lokasi dan nama unit sesuai server tujuan.

```bash
app=/opt/siap-kanpf/app
unit=siap-kanpf
hostname
systemctl show "$unit" -p WorkingDirectory -p ActiveState
sha256sum -c SHA256SUMS && python3 siap.py "$app" "$unit"
```

Pastikan simulasi lolos, layanan dan folder sesuai, isian pengguna tersimpan, dan cadangan database tersedia. Jalankan saat sepi di sesi yang sama.

```bash
python3 siap.py "$app" "$unit" --pasang && systemctl is-active "$unit"
```

Ketik `PASANG` jika diminta. Catat lokasi cadangan kode. Aktivasi menggunakan mode tanpa migrasi untuk restart ini. Jangan restart manual. Jika gagal, periksa status layanan dan pesan pemasang. Setelah aktif, pilih Sekolah dan gunakan sandi terakhir. Login normal dapat mencatat sesi dan waktu masuk.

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

