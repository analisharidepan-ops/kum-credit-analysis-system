# KUM Credit Analysis System — Website statis

Website browser-based untuk BPR Hari Depan. Tidak membutuhkan instalasi, Node.js, server aplikasi, database, atau login untuk pengunjung. File HTML/CSS/JavaScript dijalankan oleh browser dan dapat di-host gratis melalui GitHub Pages.

## Isi folder
- `index.html` — struktur halaman website.
- `style.css` — desain responsif untuk HP/tablet/desktop.
- `script.js` — navigasi, input, kalkulasi prototype, penyimpanan draft lokal, ekspor JSON, dan cetak PDF.
- `assets/logo.png.webp` — letakkan file logo BPR Hari Depan yang kamu unggah di sini dengan nama persis tersebut.
- `.github/workflows/deploy.yml` — otomatis menerbitkan website ke GitHub Pages setiap ada commit ke `main`.

## Penting tentang logo
File logo yang terlampir pada percakapan tidak berhasil disalin ke paket kerja ini. Sebelum upload, salin/unduh logo BPR Hari Depan ke folder `assets` dan beri nama `logo.png.webp`. Website punya fallback teks jika file logo belum ada, tetapi logo asli lebih baik disertakan.

## Penting tentang formula Excel
Workbook sumber yang tersedia mempunyai 7 sheet:
1. Checklist Dokumen
2. Penggunaan Dana Kredit
3. Analisis Pendahuluan
4. Analisis Lanjutan (nonkeuangan)
5. Analisis Keuangan - Arus kas
6. Analisis Keuangan - Neraca
7. Memorandum_Pengusulan

Workbook memiliki formula pada beberapa sheet, termasuk referensi antar-sheet. Prototype web ini belum mereplikasi seluruh formula, bobot, validasi, dan susunan memorandum dari workbook. Angka yang dihitung di `script.js` adalah kalkulasi dasar untuk menguji UI, bukan pengganti formula resmi. Jangan gunakan untuk keputusan kredit atau data debitur riil sebelum migrasi formula dan uji silang diselesaikan.

## Penyimpanan dan akses
- Draft disimpan pada `localStorage` browser/perangkat yang digunakan.
- Draft tidak otomatis dibagikan atau disinkronkan ke rekan kerja lain.
- GitHub Pages hanya menyajikan file website; tidak menyediakan database bersama.
- Karena tanpa login, siapa pun yang mengetahui URL publik dapat membuka website. Jangan menaruh data rahasia atau data debitur asli pada versi publik ini.

## Upload dari iPhone / Android
1. Ekstrak ZIP project menggunakan aplikasi Files (iPhone) atau file manager (Android).
2. Buat repository baru di `https://github.com/new`, misalnya `kum-credit-analysis-system`.
3. Pilih Public atau Private sesuai kebijakan organisasi. GitHub Pages gratis untuk repository public; private repository Pages bergantung pada jenis akun/plan dan pengaturan organisasi.
4. Upload isi folder project ke root repository. Jangan upload ZIP sebagai satu file.
5. Pastikan folder `.github/workflows` dan file `deploy.yml` ikut ter-upload. Pada beberapa pemilih file mobile, folder tersembunyi `.github` mungkin tidak tampil; aktifkan tampilan hidden files atau buat workflow lewat GitHub web editor.
6. Buka Settings → Pages. Jika diminta, pilih GitHub Actions sebagai Build and deployment source.
7. Buka tab Actions. Tunggu workflow “Deploy KUM website” berstatus hijau/success.
8. Buka Settings → Pages untuk melihat alamat website. Biasanya `https://USERNAME.github.io/NAMA-REPOSITORY/`.

## Update website
Edit file di repository lalu commit perubahan. Workflow otomatis build/deploy ulang. Untuk perubahan kecil, GitHub web editor cukup; untuk upload banyak file gunakan fitur Upload files.

## Pemeriksaan awal setelah terbit
- Buka link di Safari dan Chrome.
- Uji menu di layar HP.
- Uji simpan draft dan refresh browser.
- Uji tambah/hapus item penggunaan dana.
- Uji cetak / simpan PDF.
- Pastikan logo tampil.
