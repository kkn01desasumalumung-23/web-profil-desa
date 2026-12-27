# Panduan Pengelolaan Website Desa Sumalumung

## Pembagian tanggung jawab

- Pemerintah desa: memverifikasi data, menyetujui publikasi, dan menunjuk operator.
- Operator desa: mengumpulkan materi perubahan teks/foto.
- Pengembang/mahasiswa pendamping: memperbarui kode, menguji tampilan, dan menerbitkan perubahan.

## Pembaruan sederhana

1. Buat salinan cadangan folder website.
2. Edit teks pada `index.html`.
3. Letakkan foto baru pada `assets/images/` dengan nama file yang jelas.
4. Ganti path gambar di `index.html` atau `styles.css`.
5. Buka website di browser dan periksa tampilan desktop serta ponsel.
6. Minta pemeriksaan/approval dari penanggung jawab desa.
7. Publikasikan perubahan melalui repository dan hosting.

## Sebelum mengubah konten

- Pastikan informasi berasal dari sumber resmi.
- Pastikan foto boleh dipublikasikan.
- Jangan memasukkan data pribadi sensitif.
- Jangan menghapus file penting tanpa backup.
- Catat tanggal dan nama penanggung jawab perubahan.

## Batasan sistem

Website ini adalah website statis. Konten tidak bisa diedit melalui dashboard admin. Perubahan memerlukan pengeditan file HTML/CSS/JS dan publikasi ulang. Jika kelak desa membutuhkan operator yang dapat memperbarui berita tanpa menyentuh kode, pertimbangkan CMS atau sistem pengelolaan konten terpisah dengan pengamanan yang memadai.
