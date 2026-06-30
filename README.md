# SPK AHP Dharma Nagari (Sistem Pendukung Keputusan Karyawan Terbaik)

Sistem Pendukung Keputusan (SPK) berbasis web statis interaktif yang menggunakan metode **Analytical Hierarchy Process (AHP)** untuk menentukan karyawan terbaik pada **Dharma Nagari**. Aplikasi ini dibangun menggunakan HTML, CSS, JavaScript, dan dipercantik dengan tema admin **SB Admin 2** berbasis Bootstrap 4.

Sistem ini melakukan pemrosesan matriks perbandingan kriteria, uji konsistensi (*Consistency Index* & *Consistency Ratio*), normalisasi bobot, penilaian alternatif, hingga perangkingan akhir secara dinamis dan real-time di sisi klien menggunakan JavaScript dengan dukungan penyimpanan lokal (*Local Storage*).

---

## 🚀 Fitur Utama

1. **Dashboard Utama (Beranda):**
   - Ringkasan statistik jumlah kriteria yang aktif dalam sistem.
   - Ringkasan statistik jumlah karyawan (alternatif).
   - Menu akses cepat interaktif untuk mempermudah navigasi ke halaman input penilaian, kelola alternatif, dan hasil perhitungan.

2. **Manajemen Kriteria (`kriteria.html` & `kriteria-input.html`):**
   - Menampilkan daftar kriteria penilaian AHP beserta kodenya (misal: C1, C2, C3).
   - Form untuk menambahkan, memperbarui, atau menghapus kriteria penilaian.

3. **Manajemen Alternatif/Karyawan (`alternatif.html` & `alternatif-input.html`):**
   - Menampilkan daftar karyawan yang terdaftar sebagai alternatif penilaian.
   - Form input untuk mengelola biodata dan data alternatif karyawan baru.

4. **Input Penilaian Karyawan (`penilaian.html`):**
   - Halaman khusus untuk mengisi nilai performa setiap alternatif/karyawan terhadap masing-masing kriteria.
   - Dilengkapi modal interaktif untuk penginputan nilai yang cepat dan responsif.

5. **Perhitungan AHP & Hasil Akhir (`perhitungan.html`):**
   - **Matriks Perbandingan Berpasangan Kriteria:** Membandingkan tingkat kepentingan antar-kriteria secara otomatis.
   - **Uji Konsistensi:** Menghitung nilai $\lambda_{max}$ (Lambda Max), *Consistency Index* (CI), dan *Consistency Ratio* (CR) untuk memvalidasi apakah perbandingan kriteria konsisten (CR < 0.1). Dilengkapi indikator status konsistensi berwarna.
   - **Normalisasi Matriks & Bobot Prioritas:** Menampilkan langkah-langkah normalisasi dan bobot akhir masing-masing kriteria.
   - **Matriks Penjumlahan & Perangkingan Akhir:** Menghitung skor total setiap alternatif secara dinamis dan mengurutkannya dari peringkat tertinggi ke terendah.
   - **Kesimpulan Otomatis:** Memberikan kesimpulan nama karyawan terbaik beserta skor akhir yang diperoleh.
   - **Simpan Data:** Fitur untuk menyimpan hasil perhitungan akhir ke dalam penyimpanan browser (*Local Storage*).

6. **Cetak Laporan Hasil (`cetak.html`):**
   - Halaman khusus siap cetak (*print-ready*) yang memuat tabel perhitungan AHP lengkap, hasil perangkingan, dan kesimpulan akhir.
   - Dilengkapi *print stylesheet* (CSS `@media print`) yang otomatis menyembunyikan navigasi sidebar, topbar, dan tombol aksi lainnya saat dicetak ke kertas atau PDF untuk menghasilkan dokumen laporan yang formal dan bersih.

7. **Sistem Manajemen Pendukung:**
   - **Manajemen User (`user.html`):** Pengelolaan akun administrator sistem.
   - **Manajemen Jabatan (`jabatan.html`):** Pengelolaan data jabatan karyawan di Dharma Nagari.
   - **Manajemen Profil (`profile.html`):** Pengaturan akun profil admin yang sedang aktif.

---

## 🛠️ Teknologi yang Digunakan

Aplikasi ini menggunakan teknologi front-end modern tanpa memerlukan database server rumit:

- **HTML5 & CSS3** (layouting halaman admin yang bersih dan responsif).
- **Bootstrap 4.6.0** (framework CSS utama) & **SB Admin 2 Theme** (template dashboard admin).
- **Sass (SCSS)** (digunakan untuk mempermudah kustomisasi gaya visual).
- **jQuery 3.6.0 & jQuery Easing** (manipulasi DOM dan efek transisi UI).
- **Font Awesome 5** (menyediakan koleksi ikon dashboard yang interaktif).
- **Gulp.js 4.0.2** (build tool untuk kompilasi SCSS ke CSS, minifikasi JavaScript, dan sinkronisasi vendor).
- **BrowserSync 2.26.14** (menjalankan server lokal dengan fitur *live reload* otomatis setiap ada perubahan kode).
- **Penyimpanan Lokal (Web Storage):** Memanfaatkan fitur `localStorage` browser untuk menyimpan status perhitungan dan data sementara secara instan.

---

## 💻 Cara Instalasi & Menjalankan Project

Pastikan Anda telah menginstal **Node.js** di komputer Anda sebelum memulai.

### 1. Clone atau Unduh Project
Unduh berkas project ini ke direktori web server Anda (misal: Laragon, XAMPP, atau folder lokal lainnya).

### 2. Instal Dependency
Buka terminal/command prompt pada direktori utama project ini, kemudian jalankan perintah berikut untuk menginstal modul Node.js yang dibutuhkan:
```bash
npm install
```

### 3. Jalankan Development Server
Untuk memulai server lokal dan memantau perubahan file secara langsung (*live reload*), jalankan perintah:
```bash
npm start
```
Perintah ini akan secara otomatis membuka aplikasi di browser default Anda pada alamat:
`http://localhost:3000`

Setiap kali Anda mengedit file HTML, JavaScript, atau berkas SCSS di folder `scss/`, browser akan memperbarui tampilan secara otomatis.

### 4. Build Aset Produksi
Jika Anda ingin mengompilasi dan meminifikasi semua berkas SCSS dan JavaScript tema admin untuk kebutuhan produksi (*deployment*), gunakan perintah:
```bash
npx gulp build
```
File CSS terkompilasi akan diletakkan di direktori `/css` (`sb-admin-2.css` dan `sb-admin-2.min.css`).

---

## 📂 Struktur Direktori Utama

```text
spk-ahp-dharma-nagari-html/
├── css/                     # Berkas CSS terkompilasi (termasuk versi minified)
├── js/                      # Berkas JavaScript utama tema admin
│   ├── demo/                # Skrip demo grafik dan datatable bawaan
│   └── sb-admin-2.js        # Logika inisialisasi layout tema admin
├── scss/                    # File sumber Sass (SCSS) untuk styling kustom
├── vendor/                  # Pustaka pihak ketiga (Bootstrap, jQuery, FontAwesome, dsb.)
├── img/                     # Berkas gambar dan ilustrasi (SVG/PNG)
├── gulpfile.js              # Konfigurasi Gulp task runner
├── package.json             # Konfigurasi proyek dan dependency Node.js
├── README.md                # Dokumentasi proyek (file ini)
│
# Halaman Utama & Input Aplikasi:
├── index.html               # Halaman Beranda / Dashboard SPK
├── login.html               # Halaman masuk Administrator
├── kriteria.html            # Halaman daftar Kriteria penilaian
├── kriteria-input.html      # Halaman tambah/ubah data Kriteria
├── alternatif.html          # Halaman daftar Alternatif (Karyawan)
├── alternatif-input.html    # Halaman tambah/ubah data Alternatif
├── penilaian.html           # Halaman formulir input nilai penilaian alternatif
│
# Modul AHP, Hasil, & Admin:
├── perhitungan.html         # Halaman kalkulator AHP, normalisasi, dan perangkingan
├── cetak.html               # Halaman pratinjau cetak laporan hasil keputusan
├── user.html                # Halaman daftar akun administrator
├── user-input.html          # Halaman tambah/ubah data administrator
├── jabatan.html             # Halaman manajemen jabatan/divisi karyawan
├── jabatan-input.html       # Halaman tambah/ubah data jabatan
└── profile.html             # Halaman pengaturan profil admin
```

---

## 📝 Lisensi
Proyek ini dikembangkan menggunakan basis tema gratis **SB Admin 2** dari **Start Bootstrap** yang berlisensi **MIT**. Anda bebas memodifikasi, mendistribusikan, dan menggunakan kode ini baik untuk keperluan pribadi maupun komersial.
