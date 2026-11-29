# LAPORAN PENGUJIAN & DOKUMENTASI TUGAS (ASSIGNMENT 16)
## RECREATE APPROVED FINAL PROJECT WEBSITE USING TAILWIND CSS
**Website yang Disetujui / Ditiru:** [https://www.kai.id](https://www.kai.id) (PT Kereta Api Indonesia (Persero))  
**Halaman yang Dibuat:** `index.html` (Responsive Web Page dengan Tailwind CSS)

---

### 1. Struktur Semantik & Hirarki Heading
Halaman dibangun dari nol menggunakan elemen HTML semantik standar dan Tailwind CSS v4 tanpa menggunakan Bootstrap atau framework CSS lain, serta tanpa file CSS eksternal:
- `<header>`: Memuat top utility bar (kontak 121, email, bahasa, tautan PPID) serta navigasi utama sticky dengan logo resmi KAI dan tombol "Pesan Tiket".
- `<nav>`: Menu navigasi desktop dan menu drawer responsif untuk perangkat bergerak (*mobile*).
- `<main>`:
  - `<section id="beranda">`: Hero carousel slider interaktif dengan 3 slide bertema kereta eksekutif, Suite Class & Panoramic, serta aplikasi Access by KAI.
  - `<section id="pemesanan">`: Widget pemesanan tiket kereta mengambang (*floating*) dengan tab kategori (Antar Kota, Perkotaan, Bandara), stasiun asal & tujuan (dengan tombol tukar interaktif), tanggal keberangkatan/kepulangan, jumlah penumpang, dan tombol cari tiket interaktif yang membuka modal simulasi jadwal kereta.
  - `<section id="layanan">`: 4 kartu layanan utama KAI (Angkutan Penumpang, Angkutan Barang/Logistik, Pengusahaan Aset Komersial/TOD, dan Wisata Heritage).
  - `<section id="fasilitas">`: 4 kartu fasilitas perjalanan modern (Face Recognition Boarding, Suite Class Compartment, Kereta Panoramic, dan Live Train Tracking).
  - `<section>`: Banner metrik korporasi "KAI dalam Angka" (400+ Juta Penumpang, 50+ Juta Ton Kargo, 500+ Stasiun, 7.000+ Km Rel).
  - `<section id="aplikasi">`: Banner promosi aplikasi Access by KAI dengan mockup smartphone dan tautan Google Play & App Store.
  - `<section id="berita">`: 3 kartu berita & siaran pers terkini KAI.
  - `<section id="tentang">`: Ringkasan profil perusahaan, visi, misi, budaya AKHLAK, dan ekosistem 6 anak perusahaan KAI Group.
- `<footer>` (`id="kontak"`): Informasi kantor pusat Bandung, direktori produk/layanan, transparansi perusahaan, kontak CS 24 jam, media sosial resmi, dan hak cipta.

#### Hirarki Heading yang Digunakan:
- **`<h1>`**: *Melayani Sepenuh Hati, Menghubungkan Indonesia* (hanya 1 `<h1>` utama di hero section).
- **`<h2>`**:
  - *Suite Class Compartment & Kereta Panoramic* (Slide 2)
  - *Access by KAI Perjalanan Dalam Genggaman* (Slide 3)
  - *Layanan Unggulan PT Kereta Api Indonesia* (Section Layanan)
  - *Inovasi Fasilitas Perjalanan Kelas Dunia* (Section Fasilitas)
  - *KAI dalam Angka* (Section Metrik)
  - *Nikmati Kemudahan Perjalanan dengan Aplikasi Access by KAI* (Section Aplikasi)
  - *Berita & Informasi Terkini* (Section Berita)
  - *Tentang PT Kereta Api Indonesia (Persero)* (Section Tentang)
- **`<h3>`**: Digunakan secara teratur untuk judul kartu layanan, kartu fasilitas, judul berita, sub-bagian visi/misi, dan kolom footer.

---

### 2. Skema Warna & Desain Tailwind CSS
Warna disesuaikan secara presisi dengan identitas korporat PT Kereta Api Indonesia (Persero):
- **KAI Navy:** `bg-[#0f2544]`, `bg-[#1b365d]`, `text-[#1b365d]`
- **KAI Orange:** `bg-[#f26522]`, `hover:bg-[#d94b0d]`, `text-[#f26522]`, `border-[#f26522]`
- **Aksen Biru:** `bg-[#0284c7]`, `text-[#0284c7]`
- **Aksen Hijau / Emerald:** `text-[#10b981]`, `bg-emerald-100`
- **Latar Belakang Netral:** `bg-[#f8fafc]`, `bg-white`, `border-slate-200`
- **Aksesibilitas Fokus Keyboard:** Setiap link dan tombol memiliki indikator fokus yang jelas menggunakan utilitas Tailwind seperti `focus-visible:ring-2 focus-visible:ring-[#f26522]`, `focus:outline-2 focus:outline-[#f26522]`, dan `focus:ring-4`.

---

### 3. Hasil Pengujian Responsivitas (Viewport Testing)

| Viewport | Lebar Layar | Pengujian Layout | Gambar & Media | Keterbacaan Teks & Overflow | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Ponsel Pintar (Mobile)** | **375 px** (iPhone SE / standar mobile) | Menu navigasi desktop otomatis beralih ke tombol hamburger drawer; form pemesanan tiket menumpuk rapi dalam 1 kolom (`grid-cols-1`); kartu layanan dan berita tampil vertikal tanpa terpotong. | Gambar SVG diskalakan responsif dengan rasio aspek terjaga; tombol slider mudah diakses dengan sentuhan. | Teks nyaman dibaca, kontras warna tinggi memenuhi standar WCAG, tidak ada *horizontal overflow* (scroll horizontal = 0px). | **PASS** (Sesuai) |
| **Tablet** | **768 px** (iPad / Medium) | Grid beralih ke 2 kolom (`md:grid-cols-2`), tata letak form pemesanan tiket menyesuaikan proporsional. | Ilustrasi dan banner adaptif, ikon navigasi tersusun rapi. | Hirarki heading proporsional, tombol aksi mudah dijangkau. | **PASS** (Sesuai) |
| **Desktop Lebar** | **1280 px s/d 1440 px+** | Navigasi penuh terlihat jelas; formulir pemesanan tiket tampil elegan horizontal 5 kolom (`lg:grid-cols-5`); kartu layanan dan fasilitas tersusun dalam 4 kolom (`lg:grid-cols-4`). | Banner hero memenuhi lebar dengan overlay gradien lembut; mockup smartphone tampil berdampingan dengan teks fitur. | Jarak spasi luas, kontras teks optimal, fokus keyboard aktif terlihat saat tombol Tab ditekan. | **PASS** (Sesuai) |

---

### 4. Fitur Interaktif Tambahan
1. **Carousel Slider Bekerja Penuh:** Kontrol tombol panah kiri (`#slider-prev`), panah kanan (`#slider-next`), serta titik indikator slide (`.slider-dot`) berfungsi untuk berganti antar slide secara mulus, disertai fitur *auto-play* setiap 5 detik yang otomatis menjeda (*pause*) saat kursor mouse diarahkan ke banner.
2. **Tombol Tukar Stasiun (*Swap Origin/Destination*):** Mengklik tombol "Tukar" di samping Stasiun Tujuan akan menukar pilihan Stasiun Asal dan Stasiun Tujuan secara otomatis dengan animasi transisi.
3. **Tab Kategori Tiket:** Pemilihan tab antara *Kereta Antar Kota*, *Kereta Perkotaan / KRL*, dan *Kereta Bandara* aktif secara interaktif.
4. **Checkbox Pulang-Pergi:** Mengaktifkan checkbox secara dinamis memunculkan kolom pilihan *Tanggal Kepulangan*.
5. **Modal Hasil Pencarian Tiket:** Mengklik tombol "Cari & Pesan" akan memvalidasi input rute dan memunculkan pop-up modal simulasi ketersediaan jadwal KA (seperti KA Taksaka Eksekutif dan KA Argo Dwipangga Suite Class) lengkap dengan jam berangkat, waktu tempuh, dan harga tiket.

---

### 5. Langkah Pushing ke GitHub & Publikasi Domain
Untuk mempublikasikan ke repository GitHub dan domain Anda:
```bash
# 1. Pastikan seluruh perubahan sudah di-commit
git add .
git commit -m "Complete recreate of KAI homepage using Tailwind CSS and semantic HTML"

# 2. Hubungkan remote repository GitHub (ganti USERNAME dan REPO sesuai akun Anda)
git remote add origin https://github.com/USERNAME/REPO.git
git branch -M main

# 3. Push ke GitHub
git push -u origin main
```
Setelah push selesai, buka URL domain Anda di browser:
`https://yourdomain/` (atau `https://USERNAME.github.io/REPO/`) dan tekan `Ctrl + F5` untuk memperbarui cache.
