# Ariel — Personal Portfolio Website

## 1. Project Overview

Personal Portfolio Website merupakan website pribadi yang dirancang sebagai media personal branding dan sarana screening oleh Human Resources (HR).

Website ini bertujuan untuk memperkenalkan identitas, latar belakang pendidikan, kemampuan teknis, pengalaman, serta proyek yang pernah dikerjakan.

**Konsep utama:** Simple, Clean, and Professional.

Website dibuat dengan desain minimalis, navigasi sederhana, dan interaksi ringan agar informasi mudah dipahami oleh pengunjung, khususnya HR.

## 2. Project Objectives

- Memperkenalkan profil sebagai mahasiswa Sistem Informasi yang berorientasi pada Software Development.
- Menampilkan kemampuan teknis dan teknologi yang dikuasai.
- Mendokumentasikan proyek akademik maupun proyek pribadi.
- Menyediakan akses CV secara digital.
- Mempermudah HR menghubungi kandidat.

## 3. Target Audience

- Human Resources (HR).
- Recruiter.
- Perusahaan teknologi.
- Software Development Team.
- Calon kolaborator profesional.

**Target posisi:** Software Developer.

## 4. Technology Stack

| Teknologi | Penggunaan |
|---|---|
| HTML5 | Struktur halaman website |
| CSS3 | Styling dan layout |
| JavaScript | Interaksi website |
| Google Fonts | Tipografi (Inter & Poppins) |
| Git & GitHub | Version control dan penyimpanan kode |
| GitHub Pages | Deployment website |

Website dikembangkan menggunakan Vanilla HTML, CSS, dan JavaScript tanpa framework tambahan.

## 5. Design Guidelines

### Design Concept
Minimalist Professional Portfolio.

### Visual Direction

| Elemen | Rekomendasi |
|---|---|
| Background | Dark Charcoal |
| Primary Color | Soft Purple |
| Secondary Color | White / Light Gray |
| Typography | Inter / Poppins |
| Layout | Clean, Simple, Structured |
| Card Style | Minimalis dengan rounded corners |
| Animation | Subtle Fade-in |
| Navigation | Sticky Navbar |

### Design Principles

1. Mengutamakan keterbacaan informasi.
2. Menghindari dekorasi yang berlebihan.
3. Mempertahankan konsistensi warna dan tipografi.
4. Menggunakan layout yang responsif.
5. Memprioritaskan informasi yang dibutuhkan HR.

## 6. Website Structure

Website menggunakan konsep Single Page Portfolio dengan tujuh section utama.

### 6.1 Home (`#home`)

Menampilkan informasi utama kandidat.

Konten:
- Nama lengkap (Ariel).
- Foto profil profesional (`assets/images/profile.jpg`).
- Headline: Software Developer.
- Deskripsi singkat.
- Tombol Download CV (`assets/documents/cv.pdf`).
- Tombol View Projects.

### 6.2 About Me (`#about`)

Menjelaskan latar belakang dan ketertarikan kandidat.

Konten:
- Perkenalan diri.
- Riwayat pendidikan singkat.
- Minat dalam Software Development.
- Tujuan karier.
- Quick Facts card (Role, Major, University, Focus).

### 6.3 Skills (`#skills`)

Menampilkan kemampuan teknis yang relevan dalam empat kategori:

| Kategori | Teknologi |
|---|---|
| Frontend Development | HTML5, CSS3, JavaScript, jQuery, Bootstrap |
| Backend Development | Laravel, PHP |
| Database | MySQL, SQLite, Firebase |
| Development Tools | Git & GitHub, VS Code, Android Studio, Figma, Microsoft Office |

Catatan: Hanya tampilkan teknologi yang benar-benar pernah dipelajari dan dikuasai.

### 6.4 Projects (`#projects`)

Menampilkan 2 proyek utama:

| Project | Description | Technology |
|---|---|---|
| Sistem POS (Point Of Sale) | Sistem point of sale untuk transaksi, stok, dan laporan penjualan | PHP, MySQL, JavaScript |
| Sistem Kasir Naafia | Sistem kasir untuk transaksi penjualan, struk, dan rekap harian | Laravel, PHP, MySQL |

Setiap proyek memiliki:
- Nama proyek.
- Deskripsi.
- Teknologi yang digunakan.
- Kontribusi dalam proyek.
- Link GitHub.

### 6.5 Experience (`#experience`)

Menampilkan pengalaman organisasi dalam format timeline (terbaru → terlama).

Konten:
- 2026 — Sekarang | Wakil Ketua | UKM Badminton
- 2025 — 2026 | Sekretaris | UKM Badminton
- 2025 — 2026 | Sie Medkominfo | Himpunan Mahasiswa S1 Sistem Informasi
- 2025 | Divisi PDD | Sign In 2025
- 2025 | Divisi PDD | Kuliah Tamu UI/UX
- 2025 | Divisi Perlengkapan | Diklat Patriot Ke-XV Paskibra Dinamika
- 2024 — Sekarang | Sie Pelatihan | UKM Paskibra Dinamika

### 6.6 Education (`#education`)

Menampilkan riwayat pendidikan dalam format timeline (terbaru → terlama).

Konten:
- 2022 — Sekarang | Sistem Informasi | Universitas Dinamika
- 2021 — 2024 | Desain Komunikasi Visual (DKV) | SMKN 12 Surabaya

### 6.7 Contact (`#contact`)

Menyediakan informasi untuk menghubungi kandidat.

Konten:
- Email.
- LinkedIn.
- GitHub.

## 7. Main Features

| Feature | Description | Priority | Status |
|---|---|---|---|
| Responsive Design | Menyesuaikan tampilan desktop, tablet, dan mobile | High | Done |
| Sticky Navbar | Navigasi tetap tersedia saat scrolling | High | Done |
| Mobile Nav Toggle | Tombol hamburger untuk navigasi mobile | High | Done |
| Smooth Scrolling | Perpindahan antar-section secara halus | Medium | Done |
| Download CV | Mengunduh CV dalam format PDF | High | Planned (file belum ada) |
| Project Showcase | Menampilkan proyek kandidat | High | Done |
| Active Nav Highlight | Menandai section yang sedang aktif | Medium | Done |
| Hover Effect | Efek sederhana pada tombol dan kartu proyek | Low | Done |
| Fade-in Animation | Animasi ringan ketika section terlihat | Low | Done |
| Dynamic Year | Menampilkan tahun di footer secara otomatis | Low | Done |

## 8. Folder Structure

```text
portofolio/
│
├── index.html          ✅ Sudah dibuat
├── overview.md         ✅ Dokumen ini
│
├── css/
│   └── style.css       ✅ Sudah dibuat
│
├── js/
│   └── script.js       ✅ Sudah dibuat
│
└── assets/
    ├── images/         ⬜ Kosong
    │   └── profile.jpg
    │
    └── documents/      ⬜ Kosong
        └── cv.pdf
```

## 9. Current Status

| Komponen | Status |
|---|---|
| `index.html` | ✅ Selesai — struktur HTML lengkap (navbar + 7 section + footer) |
| `css/style.css` | ✅ Selesai — dark theme, responsive, sticky navbar |
| `js/script.js` | ✅ Selesai — nav toggle, smooth scroll, reveal, active link, dynamic year |
| Foto profil | ✅ Tersedia & teroptimasi |
| CV (PDF) | ⬜ Belum tersedia |
| Link GitHub/LinkedIn asli | ⬜ Masih placeholder |

## 10. Development Roadmap

### Phase 1 — Planning
- [x] Menentukan informasi profil.
- [ ] Menyiapkan foto profil.
- [ ] Menyiapkan CV.
- [x] Memilih proyek terbaik.

### Phase 2 — UI Development
- [x] Membuat navbar.
- [x] Membuat Home section.
- [x] Membuat About section.
- [x] Membuat Skills section.
- [x] Membuat Projects section.
- [x] Membuat Experience section.
- [x] Membuat Education section.
- [x] Membuat Contact section.
- [x] Membuat `css/style.css`.

### Phase 3 — Functionality
- [x] Implementasi navigasi & mobile toggle.
- [x] Implementasi smooth scrolling.
- [x] Implementasi active nav highlight.
- [ ] Implementasi Download CV (file PDF belum ada).
- [x] Implementasi hover effect.
- [x] Implementasi fade-in animation.
- [x] Implementasi dynamic year.

### Phase 4 — Optimization
- [x] Responsive desktop.
- [x] Responsive tablet.
- [x] Responsive mobile.
- [ ] Optimasi gambar.
- [ ] Pengujian seluruh tautan.
- [ ] Pengujian performa website.

### Phase 5 — Deployment
- [ ] Membuat repository GitHub.
- [ ] Mengunggah source code.
- [ ] Mengaktifkan GitHub Pages.
- [ ] Melakukan pengujian website secara online.

## 11. Final Project Goals

Hasil akhir yang diharapkan adalah website portofolio pribadi yang:

1. Memiliki tampilan sederhana dan profesional.
2. Mudah digunakan dan responsif.
3. Menampilkan informasi kandidat secara terstruktur.
4. Menunjukkan kemampuan melalui proyek nyata.
5. Mempermudah HR melakukan evaluasi awal.
6. Dapat diakses secara online melalui GitHub Pages.

---

**Project Name:** Ariel Personal Portfolio

**Role:** Software Developer

**Development:** HTML, CSS, JavaScript

**Deployment:** GitHub Pages

**Design Direction:** Minimalist Professional Portfolio

**Primary Goal:** Personal Branding & HR Screening
