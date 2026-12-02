# Buku Tamu Kampus — Praktikum PWD Minggu 11

## Identitas
- Nama: Erisa Safitri
- NIM: A12.2025.07402
- Program Studi: Sistem Informasi
- Mata Kuliah: Pemrograman Web Dasar
- Tema: Buku Tamu Kampus

## Gambaran Proyek
Proyek ini dikembangkan secara bertahap. Praktikum 10 menyiapkan halaman form dan dasar PHP. Praktikum 11 melanjutkan proyek yang sama dengan membaca kiriman form menggunakan POST dan menampilkan tiga nilai melalui PHP. Minggu 11 bukan proyek baru: `index.php` dan `style.css` tetap digunakan, sedangkan `proses.php` dikembangkan.

## Struktur Folder
```text
minggu10/
├── index.php
├── style.css
├── latihan.php
├── proses.php
├── cek-lingkungan.php
└── README.md
```

## Kebutuhan
- XAMPP dengan Apache aktif.
- PHP 8.x.
- Browser dan editor kode.

## Cara Menjalankan
1. Letakkan folder `minggu10` di `C:\xampp\htdocs\`.
2. Jalankan Apache melalui XAMPP Control Panel.
3. Buka `http://localhost/minggu11/index.php`.
4. Isi nama, email, dan pesan, lalu tekan **Kirim**.
5. Data dikirim ke `proses.php` menggunakan metode POST.

Halaman pendukung:
- `http://localhost/minggu11/latihan.php`
- `http://localhost/minggu11/cek-lingkungan.php`

## Praktikum 10 — Dasar Program PHP dan Form
- `index.php`: form Buku Tamu berisi nama, email, dan pesan.
- `style.css`: mengatur tampilan form dan halaman respons.
- `latihan.php`: latihan variabel, output PHP, dan percabangan `if/else`.
- `proses.php`: penerima form awal yang dikembangkan pada Praktikum 11.
- `cek-lingkungan.php`: menampilkan versi PHP dan memeriksa ketersediaan fungsi `mb_strlen()`.

### Latihan variabel dan percabangan
Nilai awal `latihan.php` adalah `$jumlah = 1` dan `$status = "aktif"`.
- `$jumlah = 1`, `$status = "aktif"` → Jumlah pesan: 1; Form siap.
- `$jumlah = 3`, `$status = "aktif"` → Jumlah pesan: 3; Form siap.
- `$jumlah = 3`, `$status = "tutup"` → Jumlah pesan: 3; Form ditutup.

## Praktikum 11 — Membaca dan Menampilkan Kiriman

### Pemetaan form dan kunci POST
| Atribut `name` pada HTML | Kunci PHP | Contoh |
|---|---|---|
| `name="nama"` | `$_POST["nama"]` | Rani |
| `name="email"` | `$_POST["email"]` | rani@example.com |
| `name="pesan"` | `$_POST["pesan"]` | Halo kampus |

Kunci POST mengikuti atribut `name`, bukan teks label atau atribut `id`.

### Alur pada `proses.php`
1. `$_SERVER["REQUEST_METHOD"]` memastikan permintaan menggunakan POST. GET ditolak dengan status 405.
2. `$_POST` membaca nilai nama, email, dan pesan.
3. Operator `?? ""` memberikan nilai cadangan jika kunci tidak tersedia.
4. `is_string()` memastikan nilai kiriman berbentuk teks.
5. `trim()` menghapus spasi di awal dan akhir nilai.
6. `htmlspecialchars()` menampilkan karakter khusus sebagai teks, bukan markup HTML.
7. CSS `.pesan { white-space: pre-wrap; }` mempertahankan baris baru pada pesan.

### Batas program
Data hanya ditampilkan dan tidak disimpan permanen. Program tidak mengirim email. Pemeriksaan kelayakan isi lengkap dan daftar pesan kesalahan merupakan materi lanjutan.

## Pengujian sesuai Praktikum 11

### Latihan satu kolom sementara (W11-01–W11-04)
Sesuai modul, uji penerima satu kolom sementara sebelum memperluasnya menjadi tiga kolom. Setelah selesai, pulihkan `proses.php` ke versi final tiga kolom yang disertakan di folder ini.
- W11-01: Kirim nama `Rani` dan kolom lain valid. Harapan: Nama: Rani.
- W11-02: Kirim nama ` Rani `. Harapan: spasi tepi hilang setelah `trim()`.
- W11-03: Buka `proses.php` dari address bar. Harapan: GET ditolak, status 405.
- W11-04: Ubah sementara `name="nama"` menjadi `name="nama_lengkap"`. Harapan pada versi belajar: nilai nama kosong. Pulihkan `name="nama"` setelah uji.

### Uji integrasi tiga kolom (W11-05–W11-08)
| ID | Pengujian | Hasil yang diharapkan |
|---|---|---|
| W11-05 | Kirim pesan `Halo kampus` | Nama, email, pesan tampil sesuai isian |
| W11-06 | Kirim pesan `<b>Halo</b>` | Tag tampil sebagai teks, tidak menjadi tebal |
| W11-07 | Kirim pesan dua baris | Baris baru tetap terlihat |
| W11-08 | Buka `proses.php` melalui address bar | GET ditolak |

### Melihat kiriman di browser
1. Buka Developer Tools dan pilih **Network**.
2. Kirim form.
3. Pilih permintaan `proses.php`.
4. Periksa metode POST dan bagian **Payload** atau **Form Data**.
5. Cocokkan kunci dan nilai dengan atribut `name` pada form.

## Hasil Uji Aktual
Isi berdasarkan pengujian yang benar-benar dilakukan. Jangan menandai berhasil sebelum hasil diperiksa di browser.

| ID Uji | Hasil aktual | Status |
|---|---|---|
| W11-01 | [Isi hasil aktual] | Belum diuji |
| W11-02 | [Isi hasil aktual] | Belum diuji |
| W11-03 | [Isi hasil aktual] | Belum diuji |
| W11-04 | [Isi hasil aktual] | Belum diuji |
| W11-05 | [Isi hasil aktual] | Belum diuji |
| W11-06 | [Isi hasil aktual] | Belum diuji |
| W11-07 | [Isi hasil aktual] | Belum diuji |
| W11-08 | [Isi hasil aktual] | Belum diuji |

## Catatan Perbaikan
- Gejala: [Isi jika ada masalah]
- Penyebab: [Isi penyebab]
- Perubahan: [Isi perbaikan]
- Hasil uji ulang: [Isi hasil]

## Git dan Repository
Jalankan dari terminal pada folder `minggu11`:
```bash
git status
git add index.php style.css latihan.php proses.php cek-lingkungan.php README.md
git commit -m "feat: lanjutkan buku tamu dengan pembacaan POST"
git push origin main
```
Jika tidak ada perubahan baru, Git dapat menampilkan `nothing to commit, working tree clean`. Sesuaikan `main` jika nama branch utama berbeda.

## Luaran Akhir
- Repository GitHub: [Isi tautan repository]
- Video demonstrasi: [Isi tautan video jika tersedia]

---
Lengkapi NIM, tautan repository/video, catatan perbaikan, dan hasil uji aktual sebelum dikumpulkan. 
