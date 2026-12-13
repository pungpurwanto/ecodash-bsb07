# ♻️ EcoDash BSB-07 — Dashboard Monitoring & Tata Kelola Sampah Non-Organik

**EcoDash BSB-07** adalah aplikasi web interaktif untuk pemantauan volume pengumpulan sampah non-organik, analisis nilai ekonomi penjualan ke pengepul, serta pelaporan otomatis pada **Bank Sampah Berkah RT.07/08 (BSB-07)**, Perum Telaga Murni Blok E, Cikarang Barat, Kabupaten Bekasi.

Aplikasi ini menggunakan arsitektur *serverless* berbasis **Google Apps Script** dan **Google Sheets** sebagai basis data waktu nyata (*real-time*), serta dibungkus menggunakan **GitHub Pages** agar mudah diakses oleh warga dan pengurus melalui tautan pendek.

---

## ✨ Fitur Utama

### 1. Portal Publik (Transparansi Volume Sampah)
* **Ringkasan KPI Otomatis:** Menampilkan total volume sampah terkumpul (KG), rata-rata bulanan, rata-rata harian, serta komoditas penyumbang volume tertinggi.
* **Visualisasi Interaktif 16 Kategori Master:** Grafik batang horizontal (Plastik, Kertas, Metal, dan Lain-lain), grafik proporsi kelompok barang (*Donut Chart*), serta grafik tren bulanan (*Line Chart*).
* **Filter Dinamis:** Penyaringan data berdasarkan rentang tanggal mulai–selesai dan jenis komoditas tertentu.
* **Pratinjau & Cetak Laporan PDF (A4):** Dilengkapi modal pratinjau dokumen 2 halaman dengan kop laporan dan ringkasan narasi analisis otomatis sebelum diunduh ke PDF.

### 2. Panel Pengelola BSB-07 (Akses Terproteksi Login)
* **Analisis Keuangan & Harga Pengepul:** Rekapitulasi total omzet kas, rata-rata nilai penjualan, frekuensi setor ke pengepul, rentang harga beli minimum–maksimum–rata-rata per komoditas, serta grafik tren pergerakan harga satuan (Rp/KG).
* **Input Transaksi Baru:** Formulir pencatatan transaksi penjualan langsung yang otomatis menghitung subtotal dan menyimpan baris baru ke tab `sampah non-organik` di Google Sheets.
* **Import Data Massal (Excel / CSV):** Unggah file rekap transaksi format `.xlsx` atau `.csv` beserta fitur pratinjau tabel dan unduh templat bawaan.
* **Manajemen Keamanan Akun:** Fitur penggantian kata sandi pengelola secara mandiri melalui antarmuka web.

---

## 🏗️ Arsitektur & Teknologi

* **Frontend:** HTML5, CSS3, Bootstrap 5.3, Font Awesome 6, Google Charts
* **Ekspor & Olah Dokumen:** jsPDF, html2canvas, SheetJS (`xlsx`)
* **Backend & Database:** Google Apps Script (Container-Bound) & Google Sheets (`sampah non-organik`)
* **Hosting Wrapper:** GitHub Pages

---

## 📂 Struktur Repositori

```text
ecodash-bsb07/
├── index.html      # Halaman pembungkus (iframe full-screen) ke Web App Google Apps Script
└── README.md       # Dokumentasi sistem EcoDash BSB-07
