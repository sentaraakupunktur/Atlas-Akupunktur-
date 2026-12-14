ATLAS AKUPUNKTUR - PAKET PWA UNTUK DIJADIKAN APK
=========================================

Isi folder:
  index.html               aplikasi lengkap
  manifest.webmanifest     identitas aplikasi (nama, ikon, warna)
  sw.js                    service worker (bisa dibuka tanpa internet setelah dibuka sekali)
  icon-192.png, icon-512.png, icon-maskable-512.png   ikon aplikasi

LANGKAH
1. Buat repository baru di GitHub, misalnya "atlas-akupunktur" (Public).
2. Upload SEMUA file di folder ini ke repository (Add file > Upload files).
3. Settings > Pages > Source: "Deploy from a branch", Branch: main, folder / (root) > Save.
4. Tunggu 1-2 menit, buka https://NAMA-AKUN.github.io/atlas-akupunktur/ dan pastikan aplikasi tampil.
5. Buka https://www.pwabuilder.com, tempel alamat tadi, klik Start.
6. Pilih Android > Generate Package. Package ID misalnya io.github.NAMA-AKUN.atlasakupunktur.
7. Unduh hasilnya: file .apk untuk dipasang langsung, .aab untuk Play Store,
   dan assetlinks.json.
8. Supaya bilah alamat browser tidak muncul di APK: buat folder .well-known di repository,
   upload assetlinks.json ke dalamnya (alamat akhirnya .../.well-known/assetlinks.json).
   Jika GitHub Pages ada di subfolder (github.io/atlas-akupunktur), assetlinks.json harus ada di
   root domain: buat repository NAMA-AKUN.github.io dan taruh di sana.
9. SIMPAN baik-baik file signing key dari PWABuilder; dibutuhkan untuk setiap pembaruan APK.

MEMPERBARUI APLIKASI
- Ganti index.html di GitHub dengan versi baru, lalu ubah CACHE di sw.js
  (misalnya atlas-akupunktur-v4). APK yang sudah terpasang akan memuat versi baru
  saat dibuka dengan internet; tidak perlu membuat APK ulang.

DATA PENGGUNA
- Favorit, hafalan, catatan, produk, dan foto tersimpan di HP masing-masing.
- Sebelum pindah dari versi web ke APK (atau ganti HP): buka Tersimpan >
  Cadangan data > Salin cadangan / Unduh file, lalu di aplikasi baru pilih Pulihkan.
