# Website Profil Desa Sumalumung — Versi Pengembangan

Website profil desa satu halaman (static landing page) menggunakan HTML5, CSS3, dan JavaScript murni. Tidak membutuhkan framework, backend, atau database untuk menampilkan konten.

## Menjalankan secara lokal

1. Ekstrak folder proyek.
2. Buka folder `website-desa-sumalumung-v2` menggunakan Visual Studio Code.
3. Buka `index.html` di browser, atau gunakan ekstensi Live Server.
4. Pastikan koneksi internet tersedia jika masih memakai Google Fonts dan foto ilustrasi eksternal.

## Struktur folder

```text
website-desa-sumalumung-v2/
├── index.html
├── styles.css
├── script.js
├── README.md
├── assets/
│   ├── favicon.svg
│   ├── logo-kkn-kelompok-01.png
│   └── images/
│       └── foto-kelompok-kkn.jpg
└── docs/
    └── PANDUAN-PENGELOLAAN.md
```

## Pengembangan pada versi ini

- Mempertahankan desain dasar dari file contoh.
- Menambahkan bagian visi dan misi.
- Menambahkan kerangka struktur organisasi pemerintahan desa.
- Menambahkan kartu perangkat desa yang siap diisi.
- Menambahkan area foto bersama KKN Kelompok 01.
- Mengganti angka penduduk yang belum terverifikasi menjadi status menunggu data resmi.
- Menambahkan catatan penggantian foto dan verifikasi konten.

## Foto kelompok KKN

Foto kelompok sudah dipasang pada `assets/images/foto-kelompok-kkn.jpg` dan ditampilkan pada bagian Tim KKN. Foto berasal dari file Sony ARW yang diberikan, menggunakan pratinjau JPEG tertanam beresolusi 1616 × 1080 piksel.

Untuk mengganti foto di kemudian hari, simpan foto baru dengan nama yang sama (`foto-kelompok-kkn.jpg`) di folder `assets/images/`, lalu timpa file lama.

## Cara menambahkan foto perangkat desa

1. Minta foto dan persetujuan publikasi dari pemerintah desa/perangkat terkait.
2. Simpan foto di `assets/images/`, misalnya `kepala-desa.jpg`.
3. Pada `index.html`, cari blok `official-card`.
4. Ganti elemen `official-photo-placeholder` dengan elemen gambar, misalnya:

```html
<div class="official-photo-placeholder">
  <img src="assets/images/kepala-desa.jpg" alt="Foto Kepala Desa"
       style="width:100%;height:210px;object-fit:cover;">
</div>
```

5. Ganti jabatan dan nama contoh setelah diverifikasi.

## Konten yang WAJIB diverifikasi sebelum publikasi resmi

- Nama kepala desa dan masa jabatan.
- Nama serta jabatan perangkat desa.
- Bagan struktur organisasi resmi.
- Visi dan misi resmi.
- Sejarah desa dan kondisi geografis.
- Luas wilayah dan jumlah penduduk.
- Potensi ekonomi, budaya, dan sumber daya desa.
- Alamat, nomor telepon, email, jam pelayanan, dan titik peta.
- Persyaratan dan alur pelayanan administrasi.

Jangan menampilkan NIK, nomor KK, data pribadi penduduk, atau dokumen internal. Pastikan foto warga dan perangkat desa boleh dipublikasikan.

## Catatan gambar

Beberapa gambar pada template awal masih menggunakan URL Unsplash sebagai ilustrasi. Ganti dengan foto asli desa yang sudah mendapat izin sebelum website dipublikasikan sebagai website resmi. Jangan menyajikan foto ilustrasi sebagai dokumentasi asli Desa Sumalumung.

## Cara mengubah konten

- Teks dan struktur: `index.html`.
- Warna, layout, dan tampilan: `styles.css`.
- Interaksi navigasi: `script.js`.
- Foto dan ikon: folder `assets/`.

## Publikasi dan serah terima

Website dapat dipublikasikan melalui layanan static hosting seperti GitHub Pages atau Cloudflare Pages. Untuk penggunaan resmi, repository, domain, dan akun hosting sebaiknya dimiliki atau dikendalikan pemerintah desa. Gunakan akun masing-masing, aktifkan autentikasi dua faktor, dan simpan salinan cadangan kode sumber.

Website ini belum menyediakan login admin, database, pengajuan surat online, atau penyimpanan formulir masyarakat.
\n\n## Foto Kelompok KKN\n\nFoto bersama KKN Kelompok 01 telah dipasang pada `assets/images/foto-kelompok-kkn.jpg` (1616 × 1080).\n

## Pembaruan versi ini

- Bagian **Kabar Desa/Informasi** dihapus dari halaman utama, termasuk tautan navigasinya dan fungsi pencarian berita contoh.
- Foto kelompok KKN menggunakan `assets/images/foto-kelompok-kkn.jpg` yang diekstrak dari file Sony ARW yang diberikan. File JPG berukuran 1616 × 1080 piksel.


## Pembaruan desain referensi KKN

Struktur halaman diperbarui dengan mengambil inspirasi susunan website KKN Pagenteran: profil, program kerja, dokumentasi, tim, dan kontak. Identitas, informasi desa, serta foto kelompok tetap khusus Desa Sumalumung. Bagian Kabar Desa tidak digunakan.

Bagian Program KKN saat ini berupa kerangka tiga kartu. Ganti judul dan uraian contoh dengan program yang benar-benar dilaksanakan. Foto ilustrasi di galeri juga perlu diganti dengan dokumentasi asli sebelum publikasi resmi.
