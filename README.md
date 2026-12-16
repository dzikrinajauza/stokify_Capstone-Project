# 📦 Stokify

**Sistem Monitoring Tanggal Kedaluwarsa Produk Berbasis Web dengan Metode FEFO (First Expired First Out) pada Gudang Freshmart**

![PHP](https://img.shields.io/badge/PHP-Native-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?logo=mysql&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

🔗 [Aplikasi](https://stokify.freedev.app/login.php) · 🎬 [Video Demo](https://youtu.be/QDQfow39ipo)

---

## 📖 Latar Belakang

Produk yang sama bisa diterima pada waktu berbeda dengan tanggal kedaluwarsa berbeda. Pencatatan manual membuat produk yang hampir kedaluwarsa terlambat diketahui. Stokify mencatat stok **per batch** dan membantu petugas mendahulukan produk yang paling cepat kedaluwarsa.

## ✨ Fitur

- **Login berbasis peran**: Admin, Staf Gudang, dan Staf Area.
- **Dashboard**: ringkasan produk, barang masuk dan keluar hari ini, stok menipis, stok aman, dan produk mendekati kedaluwarsa.
- **Data produk**: barcode, kategori, satuan, dan stok minimum.
- **Produk masuk**: tanggal terima, jumlah, dan tanggal kedaluwarsa.
- **Produk keluar**: pengeluaran stok berdasarkan FEFO, disertai keterangan.
- **Data pemasok**: tambah, ubah, dan hapus.
- **Pengaturan**: kelola akun pengguna.

## 🔄 Alur Sistem

```mermaid
flowchart LR
    A[Staf Gudang<br>catat produk masuk] --> B[(Stok per batch)]
    B --> C[Dashboard<br>pantau kedaluwarsa]
    C --> D[Staf Area<br>catat produk keluar]
    D -->|stok berkurang| B
    E[Admin<br>kelola produk, pemasok, pengguna] --> B
```

## ⏳ Cara Kerja FEFO

| Batch | Tanggal Kedaluwarsa | Urutan Keluar |
|-------|---------------------|---------------|
| A | 24/12/2026 | 1 (keluar dulu) |
| B | 02/01/2027 | 2 |
| C | 01/05/2027 | 3 |

Petugas tetap memeriksa fisik barang dan mengonfirmasi sebelum transaksi disimpan.

## 👥 Hak Akses

| Menu | Admin | Staf Gudang | Staf Area |
|------|:-----:|:-----------:|:---------:|
| Dashboard & Data Produk | Kelola | Kelola | Kelola |
| Produk Masuk | Lihat | Kelola | Lihat |
| Produk Keluar | Lihat | Lihat | Kelola |
| Pemasok | Kelola | Lihat | Lihat |
| Pengaturan | Kelola | Lihat | Lihat |

## 🛠️ Teknologi

| Bagian | Teknologi |
|--------|-----------|
| Front-end | HTML5, CSS3, JavaScript |
| Back-end | PHP Native |
| Basis data | MySQL, phpMyAdmin |
| Desain UI | Figma |

## 🗄️ Struktur Basis Data

```mermaid
erDiagram
    categories ||--o{ products : memiliki
    units ||--o{ products : satuan
    products ||--o{ incoming : diterima
    products ||--o{ outgoing : dikeluarkan
    incoming ||--o{ outgoing : "asal batch"
```

Tabel lain: `users` (akun dan peran) dan `suppliers` (data pemasok).

## 🚀 Instalasi Lokal

1. Pasang [XAMPP](https://www.apachefriends.org/), lalu jalankan Apache dan MySQL.
2. Clone repositori ke folder `htdocs`:
   ```bash
   git clone https://github.com/USERNAME/stokify.git
   ```
3. Buat database `stokify` di phpMyAdmin.
4. Impor file SQL dari repositori.
5. Sesuaikan host, username, password, dan nama database pada file konfigurasi koneksi.
6. Buka `http://localhost/stokify`.

## ✅ Pengujian

Sembilan skenario utama diuji dengan **Black Box Testing** pada tiga peran, dan semuanya berhasil. Skenario input tidak valid, stok tidak mencukupi, dan pembatasan akses antarperan masih perlu diuji lebih lanjut.

## ⚠️ Batasan

- Tidak mencakup kasir/POS dan pembayaran.
- Belum mendukung perangkat pemindai barcode.
- Belum mendukung multi-cabang.

## 🗺️ Rencana Pengembangan

- [ ] Pelacakan produk setelah keluar ke rak display
- [ ] Relasi pemasok dengan transaksi produk masuk
- [ ] Notifikasi otomatis untuk kedaluwarsa dan stok minimum
- [ ] Integrasi pemindai barcode

## 👩‍💻 Tim Pengembang

- Dzikrina Jauza Hasna
- Lailatul Musafaah
- Leni Suryani
- Rahn Siti Aqila Aisya Azhara
- Siti Siska Nurmaisyah

Capstone Project (STSI4401), Program Studi Sistem Informasi, Fakultas Sains dan Teknologi, **Universitas Terbuka**, 2026.
