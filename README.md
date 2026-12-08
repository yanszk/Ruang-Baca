# Ruang Baca di Android dan offline

## Pasang di Android

1. Unggah **isi folder `Ruang Baca`** ke direktori publik/root hosting yang memakai HTTPS, bukan hanya berkas `README.md`.
2. Pastikan `index.html`, `Rak Buku.html`, `manifest.webmanifest`, `sw.js`, kedua ikon, dan folder `vendor` berada langsung di direktori publik yang sama.
3. Buka alamat HTTPS direktori tersebut. `index.html` akan mengarahkan ke aplikasi; tunggu halaman selesai dimuat dan service worker selesai memasang cache.
4. Pilih **Install app / Pasang aplikasi** dari menu Chrome, atau gunakan tombol instalasi di halaman jika browser menampilkannya.
5. Setelah pemasangan awal berhasil, buka aplikasi saat online sekali untuk memastikan semua file pembaca telah tersimpan. Sesudah itu, coba mode pesawat.

Service worker dan pemasangan PWA memerlukan HTTPS (atau `localhost` untuk pengujian). Membuka file HTML langsung melalui `file://` tidak mendukung instalasi PWA/offline.

## Yang dapat digunakan offline

- Rak, pencarian, sampul, metadata, penanda, dan progres tersimpan lokal di browser perangkat.
- Membaca berkas PDF dan EPUB yang sudah ditambahkan ke rak.
- Sampul dan seluruh library pembaca dicache bersama aplikasi.

Koleksi tersimpan khusus di profil browser/perangkat tempat file ditambahkan. Bersihkan data situs atau hapus penyimpanan browser dapat menghapus koleksi dan progres. Buat cadangan file asli secara terpisah.

Terjemahan otomatis memerlukan internet. CSS/font Google Fonts dicache setelah berhasil dimuat saat online; bila belum pernah dimuat, aplikasi tetap dapat digunakan dengan font sistem.

## Lisensi library

Library pembaca dibundel lokal di `vendor/` agar PDF/EPUB tetap dapat dibuka offline. Lisensi library terkait ada di `vendor/LICENSES.txt`.
