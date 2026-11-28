CATATAN TPPK - VERSI PWA
========================

Isi folder ini:
  index.html             aplikasi
  manifest.webmanifest   data nama dan ikon aplikasi
  sw.js                  agar aplikasi bisa dibuka tanpa internet
  icons/                 ikon aplikasi

PENTING: PWA hanya bisa dipasang jika dibuka lewat alamat https://
(bukan dari file di HP). Jadi folder ini harus di-upload dulu ke layanan hosting gratis.

CARA 1 - NETLIFY DROP (paling mudah)
  1. Ekstrak file ZIP ini di komputer sampai terlihat folder "pwa".
  2. Buka https://app.netlify.com/drop lalu seret folder "pwa" ke halaman itu.
  3. Anda mendapat alamat seperti https://nama-acak.netlify.app

CARA 2 - GITHUB PAGES
  1. Buat repositori baru di GitHub, lalu upload semua isi folder "pwa" (index.html harus di tingkat paling atas).
  2. Settings > Pages > Source: Deploy from a branch > main > /(root) > Save.
  3. Alamatnya: https://NAMAANDA.github.io/NAMA-REPO/

CARA 3 - CLOUDFLARE PAGES
  Buat proyek Pages, pilih "Direct Upload", lalu upload folder "pwa".

MEMASANG DI ANDROID
  1. Buka alamat tadi di Chrome.
  2. Tunggu beberapa detik, lalu menu titik tiga > "Instal aplikasi" (atau "Tambahkan ke layar utama").
  3. Ikon "TPPK" muncul di layar utama dan terbuka seperti aplikasi biasa, juga tanpa internet.

MENJADI FILE APK (OPSIONAL)
  Buka https://www.pwabuilder.com, tempel alamat aplikasi Anda, pilih Android, lalu ikuti langkahnya.

CATATAN DATA
  - Data catatan tersimpan di HP yang memasang aplikasi, tidak di server hosting.
  - Siapa pun yang tahu alamatnya bisa membuka aplikasi KOSONG di perangkatnya sendiri,
    tetapi tidak bisa melihat data di HP Anda. Jangan memasukkan data siswa ke dalam file index.html.
  - Data terpisah dari versi lain. Untuk memindahkan data lama: Backup JSON di versi lama, lalu Restore di sini.
  - Buat Backup JSON secara berkala. Menghapus data Chrome, mencopot aplikasi, atau ganti HP menghapus catatan.
  - Jika Anda mengubah index.html, naikkan angka VERSI di sw.js (misal tppk-v2) lalu upload ulang.


