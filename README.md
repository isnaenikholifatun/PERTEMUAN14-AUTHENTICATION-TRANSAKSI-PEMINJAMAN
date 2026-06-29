# Tugas Pertemuan 14 - AUTHENTICATION & TRANSAKSI PEMINJAMAN

---

**Nama:** Isnaeni Kholifatun  
**NIM:** 60324075  
**Prodi:** Informatika  
**Semester:** 4  
**Mata Kuliah:** Pemrograman Web II  
**Repository:** [https://github.com/isnaenikholifatun/PERTEMUAN14-AUTHENTICATION-TRANSAKSI-PEMINJAMAN/tree/main/tugas-pertemuan14]

---
## Tugas 1 - Fitur Pengembalian Buku 

### 1. View Detail Transaksi dengan button `("Kembalikan Buku")`
![Screenshot Tombol Kembalikan Buku ](screenshots/Tombol-KembalikanBuku.png)
---
### 2. Method `kembalikan()` di Controller (sudah ada template)
### 3. Perhitugan Denda:
* Denda Rp 5.000/hari
* Hanya jika terlambat
* Tampilkan total denda di detail
![Screenshot Perhitungan Denda ](screenshots/denda.png)
---
### 4. Update Stok: Stok buku bertambah 1 saat dikembalikan
![Screenshot Sebelum Dikembalikan](screenshots/stok_buku_dipinjam.png)
### Setelah di kembalikan 
![Screenshot Setelah Dikembalikan](screenshots/Alert_buku.png)
![Screenshot Setelah Dikembalikan](screenshots/Stok_nambah.png)

---

## Tugas 2 - Laporan Transaksi

### 1. Route yang dibuat: (`/transaksi/laporan`)
### 2. Filter :
* Range tanggal `(dari-sampai)`
* Status `(Semua/Dipinjam/Dikembalikan)`
* Anggota `(dropdown)`
![Screenshot Filter ](screenshots/Filter-Dipinjam.png) 
---
### 3. Tampilan :
* 1. Tabel transaksi
* 2. Total transaksi
* 3. Total denda
![Screenshot Tampilan ](screenshots/Transaksi_Laporan.png) 
---
### 4. Export PDF : untuk export laporan ke PDF 
![Screenshot Hasil Export PDF](screenshots/Export_PDF.png)

---

## Tugas 3 - Notifikasi Terlambat
### 1. Dashboard Widget :
* 1. card (`Buku Terlambat`)
* 2. Jumlah transaksi yang terlambat 
* 3. List anggota yang terlambat 
![Screenshot Dashboard](screenshots/Dashboard.jpeg)
---
### 2. Badge Terlambat :
* 1. Di index transaksi, tambah badge `Terlambat` warna merah
* 2. Tampilkan berapa hari terlambat
![Screenshot Hasil Export PDF](screenshots/Terlambat_Badge.png)
---
### 3. Reminder :
* Di detail transaksi, tampilkan warning jika sudah melewati tanggal kembali
![Screenshot Perhitungan Denda ](screenshots/denda.png)
