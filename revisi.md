Perbaiki tampilan bagian **University** pada card **Quick Facts** di website portofolio saya berdasarkan screenshot yang diberikan.

**Masalah saat ini:**
Tulisan `University` menempel langsung dengan nilai `Universitas Dinamika (STIKOM Surabaya)`, sehingga keduanya terlihat menyatu dan tidak rapi. Selain itu, teks nama universitas membungkus ke baris kedua dengan posisi yang kurang konsisten.

**Instruksi perbaikan:**

1. Pisahkan label `University` dan nilai `Universitas Dinamika (STIKOM Surabaya)` agar memiliki jarak yang jelas.
2. Pertahankan tata letak seperti baris Role, Major, dan Focus, yaitu label berada di sebelah kiri dan nilai berada di sebelah kanan.
3. Gunakan CSS Flexbox dengan `justify-content: space-between`, `align-items: flex-start`, dan `gap` yang sesuai.
4. Atur lebar kolom label dan nilai agar teks panjang tidak bertabrakan.
5. Pastikan teks nama universitas tetap rata kanan (`text-align: right`), termasuk ketika membungkus ke baris kedua.
6. Buat tampilan responsif agar tetap rapi pada perangkat desktop maupun mobile.
7. Jika layar terlalu kecil, perbolehkan label dan nilai tersusun secara vertikal dengan jarak yang konsisten.

**Batasan penting:**
- Jangan mengubah isi teks University.
- Jangan mengubah baris Role, Major, dan Focus.
- Jangan mengubah warna, font, ukuran card, border, padding, atau desain keseluruhan Quick Facts.
- Jangan melakukan redesign pada bagian lain website.
- Periksa kode HTML dan CSS yang sudah ada terlebih dahulu.
- Lakukan perubahan seminimal mungkin pada bagian yang bermasalah.

**Hasil yang diharapkan:**

Bagian University memiliki tampilan yang rapi, label berada di sebelah kiri, nama universitas berada di sebelah kanan, dan teks panjang dapat membungkus secara natural tanpa bertabrakan dengan label. Desainnya harus tetap konsisten dengan tiga baris Quick Facts lainnya.