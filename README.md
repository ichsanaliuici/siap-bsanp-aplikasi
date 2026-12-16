# SIAP Terpadu V11

**[Unduh SIAP_Terpadu_V11.tar.gz](https://github.com/ichsanaliuici/siap-bsanp-aplikasi/raw/main/SIAP_Terpadu_V11.tar.gz)**

V11 mencakup pembaruan V10 tanpa peta dan menambahkan fitur berikut.

- Monitoring menampilkan progres sekolah, Asesor 1, Asesor 2 dan kelompok secara terpisah. Pengiriman akhir sekolah dicatat tersendiri.
- Pusat dan pimpinan dapat membuka rekap provinsi dan mengekspor CSV. Wilayah BAN-P mengikuti provinsi pada sasaran uji coba terpilih.
- Sekolah dan asesor dapat merevisi penilaian uji coba tanpa izin admin sebelum penetapan peringkat. Jika finalisasi terbuka kembali, tim perlu memeriksa hasil kelompok dan melakukan finalisasi ulang.
- Bukti asesor mendukung Word dan tautan Google Drive. Batas unggahan bukti 20 MB per berkas dan PDF Berita Acara 5 MB.
- Umpan Balik & Saran memiliki filter bentuk pendidikan dan jenjang. Sidebar memakai logo BSANP yang tersimpan lokal.

**SHA-256 V11** `3f1069933ad24b626b0c27ab0c17c267fda40dc2c7446d27c7763c5800bbcc46`

Cadangkan database, kode, unggahan dan folder Berita Acara. Ekstrak paket ke folder terpisah, periksa SHA256SUMS dan jalankan simulasi sesuai README.md dalam paket. Hentikan jika versi tidak cocok. Pemasang tidak memigrasi database. Aktivasi dapat memulai ulang layanan.

---

## Arsip SIAP Terpadu V10

**[Unduh SIAP_Terpadu_V10.tar.gz](https://github.com/ichsanaliuici/siap-bsanp-aplikasi/raw/main/SIAP_Terpadu_V10.tar.gz)**

Pembaruan kumulatif untuk instalasi V8 dan V9 yang dikenali pemasang.

- Asesor 1 dan 2 dapat merevisi skor dan narasi masing-masing setelah **Simpan dan Selesai** hingga finalisasi kelompok. Tinjau kembali nilai kelompok karena nilainya tidak ikut berubah otomatis.
- Sekolah dapat merevisi evaluasi yang telah dikirim selama izin revisi dari admin atau BAN-P masih berlaku.
- Monitoring dan Sebaran Wilayah hanya menghitung sasaran uji coba terpilih, termasuk sekolah tanpa asesor. Grafik batang menggantikan peta.
- **Lihat Per Butir** menampilkan skor sekolah dan kedua asesor, narasi, bukti, serta catatan. Akses BAN-P mengikuti wilayahnya.
- Penulisan provinsi diseragamkan. Sekolah dapat memilih provinsi sesuai ketentuan profil.
- PDF Berita Acara dapat diunduh tanpa menyimpan draf.

**V10 tanpa peta** — Sasaran Akreditasi kini menampilkan Rekap per Provinsi. Monitoring, Sebaran Wilayah dan Sasaran Uji Coba tetap menyediakan tabel atau grafik. Aplikasi tidak lagi mengambil batas wilayah eksternal. Versi V10 sebelumnya dapat diperbarui setelah simulasi berhasil. Tekan Ctrl+F5 setelah pemasangan.

## Penomoran Berita Acara

**Nomor Berita Acara otomatis** · Contoh `001/BA-VIS/BSANP/XII/2026`.

- Isi tanggal mulai visitasi. Simpan draf atau klik Unduh PDF untuk menerbitkan nomor. Unduhan hanya mencatat nomor tanpa menyimpan isian draf. Draf tanpa tanggal mulai belum mendapat nomor.
- Sekolah dan kedua asesor pada penugasan yang sama memakai satu nomor. Nomor lama yang tersimpan tetap berlaku. Setelah nomor otomatis terbit, bulan dan tahun mulai harus tetap sama.
- Urutan dimulai dari 001 tiap tahun per folder BA dan mengikuti tanggal mulai visitasi. Sistem memperhitungkan nomor lama dengan format yang sama. Nomor manual yang belum pernah disimpan tidak dapat dideteksi.
- Cadangkan seluruh folder BA termasuk nomor-v10.json. Saat pindah server, pindahkan folder BA secara utuh sebelum penerbitan berikutnya. Server dengan penyimpanan terpisah memiliki urutan masing-masing. Jangan menjalankan penerbitan pada dua salinan berbeda.
- V10 awal dapat diperbarui langsung setelah simulasi berhasil. Muat ulang halaman dengan Ctrl+F5 setelah pembaruan.

## Pemeriksaan sebelum pemasangan

SHA-256 arsip `ac3ccb6b157546ea29f3b0407b6111c32b473a03c3f49cfd428b90b649052821`

Jalankan dari folder unduhan di server Linux. Sesuaikan direktori aplikasi dan nama layanan dengan server tujuan.

```bash
kerja=$(mktemp -d) &&
tar -xzf SIAP_Terpadu_V10.tar.gz -C "$kerja" &&
cd "$kerja/SIAP_Terpadu_V10" &&
sha256sum -c SHA256SUMS &&
sudo python3 siap.py /opt/siap-kanpf/app siap-kanpf
```

Untuk instalasi di /opt/instrumen-sd-mi gunakan `sudo python3 siap.py /opt/instrumen-sd-mi instrumen-sd-mi` pada langkah simulasi.

**Berhenti jika simulasi gagal.** Cadangkan database, unggahan, dan Berita Acara sebelum mengikuti panduan README.md di dalam paket. Pemasang tidak memigrasi database. Aktivasi dapat memulai ulang layanan SIAP yang dipilih. Penyimpanan revisi oleh pengguna memperbarui isian terkait.

<details>
<summary>Arsip V9 dan versi sebelumnya</summary>

# SIAP Terpadu V9

**[Unduh SIAP_Terpadu_V9.tar.gz](https://github.com/ichsanaliuici/siap-bsanp-aplikasi/raw/main/SIAP_Terpadu_V9.tar.gz)**

## Pembaruan 9.1 dalam V9

Nama arsip tetap SIAP_Terpadu_V9.tar.gz. Ekstrak di folder baru. V9 awal dikenali sebagai V9 awal. Pembaruan ini tidak memerlukan perubahan skema.

### Revisi Penilaian Mandiri

1. Pusat atau BAN-P membuka Monitoring → Satuan Pendidikan → Lihat → Buka Revisi. Periksa nama dan NPSN. Pilih satu atau beberapa butir terkirim, atau semua yang belum dibuka. Masukkan alasan dan batas waktu 1–72 jam. Konfirmasikan. Izin aktif dapat ditutup lebih awal.
2. Sekolah memuat ulang setelah menyimpan pekerjaan lain. Buka Revisi Mandiri di menu Pelaporan. Ubah skor dan alasan, atau tambahkan tautan HTTPS dan dokumen hingga 5 MB. Bukti lama dipertahankan. Tekan Simpan dan Kirim Ulang untuk setiap butir. Formulir tidak menyimpan otomatis. Setiap butir yang dikirim ulang langsung terkunci.
3. Asesor memuat ulang atau masuk kembali. Buka Revisi Mandiri untuk meninjau riwayat sebelum dan sesudah. Pemberitahuan tampil pada saat masuk, tanpa notifikasi eksternal. Penilaian asesor dan hasil kelompok tidak dihitung ulang otomatis.

BAN-P hanya untuk sekolah sasaran di wilayahnya sebelum finalisasi. Setelah finalisasi hanya pusat dapat memberi izin baru dengan konfirmasi tambahan. Setelah penetapan peringkat, izin tidak dapat dipakai. Izin sebelum finalisasi berhenti saat finalisasi. Data awal tetap terlihat selama revisi. Izin berakhir sesuai waktu server.

Pemasangan tidak menulis database. Saat fitur digunakan, pemberian atau penutupan izin dan pengiriman ulang menyimpan riwayat dalam data butir dan log kegiatan yang sudah ada. Pengiriman ulang mengubah jawaban sekolah untuk butir tersebut dan menyimpan salinan skor, alasan dan daftar bukti sebelumnya. Berkas baru memakai penyimpanan bukti lama. Status pengiriman sekolah tetap. Jangan menguji transaksi pada data produksi.



[Arsip V9 sebelum pembaruan 9.1](https://github.com/ichsanaliuici/siap-bsanp-aplikasi/blob/e13e81279db219c4d3104ef9c4fa26866637b9d6/SIAP_Terpadu_V9.tar.gz)

## Fitur paket

Gunakan satu paket ini untuk memperbarui SIAP V8 sampai V8.4 atau V9 awal yang kompatibel pada Linux dengan systemd. Jalankan simulasi terlebih dahulu. Panduan lengkap tersedia dalam README.md di dalam paket.

| Versi | Pembaruan |
| --- | --- |
| V8.1 | Monitoring sekolah, asesor dan penugasan |
| V8.2 | Hasil penilaian per butir dan rekap skor |
| V8.3 | Peta sebaran nasional dan provinsi |
| V8.4 | Rekap Kontrol Sasaran Uji Coba dengan judul kolom Bentuk Pendidikan |
| V9 | Unduh PDF dari pratinjau tanpa menyimpan draf, pemeriksaan penyimpanan Berita Acara dan aktivasi tanpa migrasi |
| 9.1 dalam V9 | Revisi Penilaian Mandiri per butir dengan izin berbatas waktu dan riwayat perubahan |

**Database dan isian pengguna** — Pemasang V9 tidak membuka atau memigrasi database. Saat aplikasi digunakan, tindakan seperti menyimpan isian dan menetapkan sasaran tetap menulis data. Cadangkan database, unggahan, folder Berita Acara dan kode sebelum pemasangan. Pemasang hanya mencadangkan kode yang diganti.

SHA-256 V9 `2440d64e455b177f026c7793aacf9e0898c071822464cdf8bb77969099de9413`

## Simulasi V9

Sesuaikan lokasi aplikasi dan nama layanan. Jalankan dari folder unduhan pada server tujuan.

```bash
kerja=$(mktemp -d) &&
tar -xzf SIAP_Terpadu_V9.tar.gz -C "$kerja" &&
cd "$kerja/SIAP_Terpadu_V9" &&
sha256sum -c SHA256SUMS &&
sudo python3 siap.py /opt/siap-kanpf/app siap-kanpf
```

Jika simulasi berhasil, ikuti panduan pemasangan V9 di dalam paket saat pengguna sudah menyimpan pekerjaan. Layanan SIAP dapat dimulai ulang. Jika versi berbeda, berhenti dan periksa aplikasi tujuan.

---

<details>
<summary>Arsip unduhan dan petunjuk lama untuk V8 dan versi sebelumnya</summary>

## SIAP Terpadu V8

**[Unduh SIAP_Terpadu_V8.tar.gz](https://github.com/ichsanaliuici/siap-bsanp-aplikasi/raw/main/SIAP_Terpadu_V8.tar.gz)** · [V7.1](./SIAP_Terpadu_V7.1.tar.gz) · [V7](./SIAP_Terpadu_V7.tar.gz) · [V4 + V5](./SIAP_Terpadu_V4_V5.tar.gz)

SHA-256 V8 `0f0403e3637740aa98720e9d80f3d27778638527efae40485522eeb83c426853`

**Koreksi kop V8** — BSANP adalah Badan Standar dan Akreditasi Nasional Pendidikan. Kop hanya memuat logo dan nama badan. Setelah pemasangan tekan Ctrl+F5 dan unduh ulang formulir. PDF lama dan unggahan bertanda tangan tetap seperti semula.

Satu paket pembaruan untuk server Linux dengan systemd yang sudah menjalankan SIAP NIA v6 yang kompatibel. Cukup gunakan V8. Tidak perlu memasang V7, V7.1 dan V7.2 satu per satu. Server kosong tetap memerlukan aplikasi dasar, layanan dan database.

| Versi | Fitur yang disertakan |
| --- | --- |
| V7 | Login sekolah dengan NPSN berhuruf, sinkronisasi asesor pengganti, manajemen akun provinsi, reset massal, salin dan unduh CSV. |
| V7.1 | BAN-P dapat memilih kewajiban ganti sandi saat reset satu akun, baik acak maupun manual. Kotak awalnya kosong. |
| V7.2 | Sekolah dan kedua asesor dapat menyimpan draf, mengunduh berita acara A4 berlogo BSANP, mengunggah PDF bertanda tangan dan mengunduh hasilnya. |

## Pemasangan di server lain

Unduh arsip ke folder baru di luar aplikasi. Jalankan sebagai root dari folder unduhan. Sesuaikan `app` dan `unit` dengan server tujuan.

```bash
tar -xzf SIAP_Terpadu_V8.tar.gz && cd SIAP_Terpadu_V8
app=/opt/siap-kanpf/app
unit=siap-kanpf
hostname
systemctl show "$unit" -p ActiveState -p WorkingDirectory
sha256sum -c SHA256SUMS && python3 siap.py "$app" "$unit"
```

Lanjut hanya jika simulasi berhasil, aplikasi dan layanan benar, cadangan database dapat dipulihkan, dan pekerjaan pengguna sudah disimpan. Untuk V7 atau V7.1 standar, perubahan meliputi `server.py`, `assignment_sync.py`, `dist/index.html` dan `dist/portal.js`. Dari V7.2 atau V8 sebelum koreksi kop, hanya `dist/portal.js` dan `dist/index.html` yang berubah tanpa restart. Jika versi berbeda, hentikan pemasangan.

Di sesi yang sama saat layanan sepi, jalankan perintah berikut dan ketik `PASANG` jika diminta.

```bash
python3 siap.py "$app" "$unit" --pasang && systemctl is-active "$unit"
```

Catat lokasi cadangan kode dan folder berita acara. Aktivasi memakai mode tanpa migrasi untuk restart ini. Jangan restart manual. Jika gagal, periksa pesan pemasang dan status layanan. Setelah aktif, tekan Ctrl+F5 dan periksa menu Berita Acara dari akun sekolah atau asesor yang ditugaskan. Buka `Demo_Berita_Acara.html` di laptop untuk simulasi tanpa mengirim dokumen ke server.

## Berita Acara Visitasi

Di menu Berita Acara, sekolah dan kedua asesor pada penugasan yang sama berbagi satu draf dan satu PDF terakhir. Periksa identitas dan NIA sebelum mencetak. Lengkapi nomor resmi, tanggal, alamat, metode, nama kepala serta NIP jika ada. Klik Simpan draf untuk melanjutkan nanti. Unduh PDF menyimpan formulir yang lengkap sebelum pencetakan awal. Kolom hasil dan catatan dapat dikosongkan untuk diisi dengan tangan.

Cetak A4. Setelah ditandatangani kedua asesor dan kepala, pindai menjadi satu PDF maksimal 5 MB, pilih berkas, klik Unggah PDF. Buka Unduh hasil unggahan untuk memeriksa dokumen. Tidak ada verifikasi tanda tangan digital. Ganti PDF menimpa hasil sebelumnya setelah konfirmasi. Simpan salinan lama dahulu. Jika rekan sudah menyimpan, muat ulang sebelum melanjutkan. Saat pasangan NIA berubah, dokumen lama dipisahkan. Gunakan hanya untuk satu siklus visitasi per kombinasi NPSN dan pasangan NIA.

## Catatan pengelola

Pemasang membuat direktori privat /var/lib/siap-ba-… berdasarkan lokasi aplikasi. Catat lokasi yang dicetak dan cadangkan terpisah dari database. Jangan letakkan di dist. Gunakan satu server Linux dengan penyimpanan persisten dan pengguna layanan tetap. Jika ada pembatasan systemd atau proxy, pastikan layanan dapat menulis ke folder tersebut dan batas badan permintaan setidaknya 8 MB. Berkas disimpan lokal tanpa enkripsi aplikasi. PDF diperiksa ukuran dan format dasarnya, bukan keaslian tanda tangan. Akun BAN-P tidak diberi akses baru. Tidak ada migrasi tabel.



## V7.1 — Reset satu akun oleh BAN-P

Di **Manajemen Akun** provinsi, pilih satu sekolah atau asesor yang menjadi kewenangan BAN-P. Buka **Ubah Password**, lalu pilih **Password acak unik** atau **Buat password baru**. Konfirmasi dengan password BAN-P Anda.

- **Wajib ganti saat login berikutnya** awalnya kosong. Pengguna dapat langsung masuk dengan sandi hasil reset.
- Jika dicentang, pengguna harus membuat sandi baru saat masuk berikutnya. Pilihan tetap sama ketika berpindah metode.
- Admin pusat dan reset massal tetap mengikuti aturan sebelumnya. Sandi dan status akun lama tidak berubah saat paket dipasang. Pilihan baru berlaku saat reset dilakukan.

V7.1 tetap mencakup perbaikan login NPSN berhuruf dari V7. Setelah aktivasi, tekan Ctrl+F5 sebelum membuka formulir.

## Perbaikan login sekolah dengan NPSN berhuruf

Login sekolah menerima huruf besar atau kecil pada NPSN. Sandi tetap dibedakan berdasarkan huruf besar dan kecil. Jika dua akun sekolah cocok, login ditolak agar admin dapat memeriksa duplikasi. Jangan reset sandi lagi hanya karena penulisan NPSN.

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

</details>

</details>
