# Dokumentasi Keamanan — Telegram Admin-Panel Brute Bot

> **Status: berisiko tinggi.** Dokumen ini menjelaskan struktur, perilaku, dan risiko keamanan source code untuk keperluan audit serta pembelajaran defensif. Bot ini mengotomatisasi percobaan kombinasi username dan password terhadap halaman login. Karena kemampuan tersebut dapat digunakan untuk akses tanpa izin, README ini tidak memuat panduan menjalankan, mengonfigurasi target, atau mengoptimalkan proses brute-force.

## 1. Ringkasan proyek

Source ini adalah bot Telegram berbasis Python yang menggunakan:

- `aiogram` untuk menerima perintah, pesan, file, dan callback Telegram.
- `aiohttp` untuk komunikasi HTTP asynchronous.
- `BeautifulSoup` untuk membaca HTML dan menemukan form login.
- `SQLite` untuk menyimpan konfigurasi pengguna, daftar password, dan hasil yang disebut *hits*.
- `asyncio` untuk menjalankan sejumlah tugas secara bersamaan.

Alur yang tertulis pada komentar source adalah menerima file daftar password, menyimpan target, menjalankan percobaan login, lalu menyimpan dan mengekspor hasil. Secara teknis, ini merupakan otomasi percobaan kredensial terhadap endpoint login.

## 2. Komponen utama

| Bagian | Tanggung jawab yang terlihat di source |
|---|---|
| Konfigurasi | Menyimpan token bot, lokasi database, dan nilai default runtime. |
| Storage | Membuat tabel SQLite dan membaca/menulis data pengguna, daftar password, serta hasil. |
| Login-form discovery | Mem-parsing HTML untuk mencari form yang memiliki input password dan memperkirakan field identitas. |
| Engine asynchronous | Mengirim request HTTP dan mengevaluasi respons. |
| Runtime state | Menyimpan objek engine dan task aktif di memori proses. |
| Telegram handlers | Menangani menu, unggahan dokumen, input teks, status, penghentian, dan ekspor. |
| Helpers | Membuat progress bar dan mengambil halaman untuk proses parsing. |
| Entrypoint | Menginisialisasi database, bot, dispatcher, router, lalu memulai polling. |

## 3. Skema database

Source membuat tiga tabel:

### `users`

Menyimpan `user_id`, URL target, nama field login, konfigurasi tambahan, pola deteksi respons, concurrency, timeout, delay, pengaturan redirect, dan waktu pembuatan.

### `password_lists`

Menyimpan pemilik daftar, nama file, isi file dalam bentuk BLOB, jumlah baris, dan waktu unggah.

### `hits`

Menyimpan username, password, URL target, pemilik data, dan waktu pencatatan hasil.

**Catatan penting:** isi daftar password dan pasangan kredensial hasil disimpan tanpa enkripsi aplikasi pada source ini. File database harus diperlakukan sebagai data rahasia. Jangan membagikannya atau mengunggahnya ke repositori publik.

## 4. Cara kerja pada tingkat arsitektur

1. Bot menerima interaksi Telegram dan membuat catatan pengguna di database.
2. File teks yang dikirim pengguna dibaca dan disimpan sebagai BLOB.
3. Pengaturan pengguna disimpan di tabel `users`.
4. Source mengambil HTML dari URL yang tersimpan dan mencoba mengidentifikasi form login.
5. Engine membuat tugas asynchronous untuk kombinasi identitas dan entri password.
6. Respons HTTP dievaluasi menggunakan pola regex khusus jika tersedia, atau sejumlah indikator teks sederhana.
7. Hasil yang dianggap berhasil dicatat ke tabel `hits`.
8. Status proses ditampilkan melalui pesan Telegram; data hasil dapat diekspor sebagai CSV.

Rangkaian di atas adalah deskripsi perilaku kode, bukan rekomendasi untuk menguji sistem pihak lain.

## 5. Temuan keamanan kritis

### 5.1 Token Telegram ditulis langsung di source

Variabel `BOT_TOKEN` berisi token yang tampak seperti kredensial aktif.

- Anggap token tersebut telah terekspos.
- Cabut/revoke token melalui BotFather dan buat token baru.
- Jangan menaruh token baru di source code atau mengirimkannya ke chat, screenshot, maupun repositori.
- Gunakan secret manager atau konfigurasi environment yang tidak ikut dikomit.

### 5.2 Tidak ada pembatasan administrator

Handler utama tidak terlihat memeriksa daftar Telegram ID administrator. Dengan demikian, siapa pun yang dapat berinteraksi dengan bot berpotensi mengakses fungsi yang disediakan bot.

Untuk aplikasi administrasi yang sah, seluruh handler sensitif harus dilindungi autentikasi dan allowlist administrator di sisi server.

### 5.3 Kemampuan percobaan kredensial berisiko disalahgunakan

Source dirancang untuk mengirim banyak percobaan login ke URL yang diberikan pengguna. Penggunaan tanpa izin dapat menyebabkan pengambilalihan akun, penguncian akun, gangguan layanan, dan pelanggaran kebijakan atau hukum.

Jangan gunakan source ini terhadap layanan publik, akun orang lain, atau sistem yang tidak secara eksplisit memberi izin tertulis. Untuk pembelajaran, ganti target dengan simulasi lokal yang tidak terhubung ke akun atau layanan nyata.

### 5.4 Verifikasi sertifikat TLS dinonaktifkan

Source menggunakan konfigurasi koneksi dengan `ssl=False` pada beberapa sesi HTTP. Ini menonaktifkan verifikasi sertifikat TLS dan membuat koneksi rentan terhadap serangan man-in-the-middle.

Aplikasi produksi harus mempertahankan verifikasi TLS bawaan dan tidak menonaktifkannya.

### 5.5 Target URL tidak dibatasi

URL berasal dari input pengguna dan tidak tampak dibatasi ke host yang telah disetujui. Ini menimbulkan risiko penyalahgunaan sebagai pemindai atau peminta HTTP ke host yang tidak semestinya, termasuk layanan internal.

Aplikasi defensif seharusnya menggunakan daftar host yang diizinkan, validasi skema dan alamat tujuan, serta kontrol jaringan keluar. Jangan mengandalkan validasi teks URL saja.

### 5.6 Data sensitif disimpan tanpa perlindungan memadai

Daftar password dan hasil yang berisi pasangan username/password disimpan di SQLite. Source tidak menunjukkan enkripsi aplikasi, kebijakan retensi, atau mekanisme penghapusan otomatis.

Jangan mengumpulkan password nyata. Untuk sistem yang sah, gunakan data uji sintetis dan minimalkan data yang disimpan.

### 5.7 Batas sumber daya tidak aman

Nilai concurrency dapat dinaikkan hingga ratusan dan konektor dibuat tanpa batas koneksi eksplisit. Kombinasi tugas yang besar dapat menghabiskan memori, socket, CPU, dan bandwidth.

Untuk perangkat lunak yang aman, gunakan batas pekerjaan yang ketat, antrean terbatas, pembatalan task yang terkelola, dan pengukuran resource.

### 5.8 Deteksi keberhasilan tidak dapat diandalkan

Deteksi default menggunakan status redirect dan kata-kata seperti `logout`, `sign out`, `dashboard`, atau `welcome`. Kata-kata tersebut dapat muncul pada halaman yang bukan sesi login berhasil, sehingga hasil positif palsu mungkin terjadi.

Regex khusus juga tidak otomatis menjamin validitas hasil. Pengujian defensif sebaiknya menggunakan respons simulasi yang telah ditentukan.

### 5.9 Penanganan error dan status proses perlu diperkuat

Beberapa exception ditangkap secara luas atau hanya dicatat pada log. Status runtime berada di memori, sedangkan data konfigurasi berada di SQLite. Karena itu, klaim komentar bahwa proses dapat dilanjutkan dengan aman setelah restart tidak sepenuhnya didukung: source tidak menyimpan posisi pekerjaan atau antrean percobaan yang sedang berjalan ke database.

## 6. Keterbatasan teknis yang terlihat

- Form discovery hanya membaca HTML awal; aplikasi SPA atau alur login berbasis JavaScript/API mungkin tidak terdeteksi.
- Nama field login diperkirakan dari daftar kandidat, sehingga tidak selalu benar.
- Source tidak menunjukkan dukungan lengkap untuk CSRF token dinamis, CAPTCHA, MFA, atau alur autentikasi multi-langkah.
- Keberadaan field tersembunyi tidak berarti semua kebutuhan autentikasi telah terpenuhi.
- Tidak ada bukti bahwa hasil deteksi login telah diverifikasi terhadap sesi autentikasi yang valid.
- Status pekerjaan tidak dipersistenkan secara lengkap untuk pemulihan setelah proses berhenti.
- Source tidak menunjukkan kebijakan retensi atau penghapusan data pengguna.
- Tidak terlihat tes otomatis yang memvalidasi parsing form, deteksi hasil, atau perilaku pembatalan.

## 7. Dependensi yang diimpor

| Paket | Kegunaan dalam source |
|---|---|
| `aiogram` | Framework bot Telegram. |
| `aiohttp` | HTTP client asynchronous. |
| `beautifulsoup4` | Parsing HTML. |
| `lxml` | Parser HTML yang dipilih oleh BeautifulSoup. |

Modul lain seperti `asyncio`, `sqlite3`, `csv`, `json`, `logging`, `random`, `re`, `time`, `io`, dan `pathlib` berasal dari standard library Python.

Versi paket dan versi Python yang teruji tidak dicantumkan dalam source, sehingga kompatibilitas versi tidak dapat dipastikan hanya dari file ini.

## 8. Checklist sebelum source dipakai dalam lingkungan pengembangan

- [ ] Cabut token bot yang pernah tertulis di source.
- [ ] Pastikan tidak ada kredensial nyata di file uji atau database.
- [ ] Jangan menjalankan fitur percobaan login terhadap layanan eksternal.
- [ ] Pisahkan eksperimen ke simulasi lokal yang dibuat khusus.
- [ ] Tambahkan autentikasi administrator dan otorisasi per tindakan.
- [ ] Pertahankan verifikasi TLS.
- [ ] Batasi koneksi jaringan keluar ke host uji yang diizinkan.
- [ ] Terapkan batas ukuran file, jumlah data, antrean, dan resource.
- [ ] Lindungi database dan hapus data uji setelah selesai.
- [ ] Tambahkan logging audit tanpa mencatat password atau token.
- [ ] Buat tes otomatis untuk parser dan alur bot menggunakan fixture lokal.

## 9. Arah pengembangan yang lebih aman

Jika tujuan proyek adalah mempelajari bot Telegram dan pengujian autentikasi, arah yang lebih aman adalah mengubahnya menjadi **Login Security Audit Bot** untuk sistem milik sendiri:

- hanya menerima domain/host dari allowlist yang dikelola administrator;
- tidak menerima daftar password untuk dicoba ke layanan;
- memeriksa konfigurasi keamanan secara pasif atau memakai endpoint simulasi;
- menilai keberadaan MFA, kebijakan lockout, rate limiting, dan konfigurasi TLS;
- menghasilkan laporan temuan tanpa mengumpulkan atau menampilkan password;
- menyediakan audit log dan kontrol akses administrator.

## 10. Kesimpulan

Source ini menggabungkan bot Telegram, penyimpanan SQLite, parsing form HTML, dan request asynchronous. Namun, fungsi intinya adalah otomasi percobaan kredensial. Dalam bentuk yang diberikan, source memiliki risiko serius: token bot terekspos, kontrol administrator tidak terlihat, TLS verification dinonaktifkan, URL tujuan tidak dibatasi, dan data kredensial disimpan tanpa perlindungan memadai.

Dokumentasi ini ditujukan untuk memahami dan mengaudit source. Source sebaiknya tidak dijalankan terhadap layanan nyata dalam bentuk saat ini.
