# Layar Ghibli

Aplikasi Flutter untuk memilih film Studio Ghibli, mengenali tokoh dan lokasi cerita, serta mengatur rencana menonton. Proyek UAS Pemrograman Mobile oleh Muhammad Murtaqi Yahya (240605110115).

## Fitur utama dari UTS

Katalog mengambil film dari Studio Ghibli API. Cari judul, pilih sutradara, urutkan hasil, lalu ketuk kartu untuk membaca sinopsis, tahun rilis, durasi dan skor.

## Pengembangan UAS

- Pilih **Jelajah** pada navigasi bawah. Cari karakter atau lokasi, pilih filter, lalu ketuk entri untuk melihat informasi dan judul film terkait jika tersedia.
- Pilih **Simpan Watchlist** di detail film. Buka **Watchlist** untuk menandai film selesai ditonton, menulis catatan atau memasang pengingat.
- Ketuk lonceng untuk membuka riwayat notifikasi dan rekomendasi. Untuk mencoba pengingat, pilih opsi 5 detik dan biarkan aplikasi terbuka.

Daftar simpan, status, catatan dan pengingat disimpan di memori selama sesi aplikasi. Pengingat berjalan di dalam aplikasi. Jika pengambilan data gagal, periksa koneksi lalu tekan **Coba lagi**.

## Teknologi dan data

Flutter Material 3, Dart sesuai pubspec.yaml, http untuk permintaan jaringan, cupertino_icons untuk aset ikon, flutter_test dan flutter_lints untuk pemeriksaan. Data publik berasal dari https://ghibliapi.vercel.app melalui /films, /people dan /locations. Tidak diperlukan kunci API.

## Menjalankan aplikasi

1. Pasang Flutter (versi pengembangan 3.47.2 dengan Dart 3.13.2) dan Android SDK. Periksa instalasi dengan `flutter doctor`.
2. Unduh atau clone repositori. Buka terminal di folder yang berisi pubspec.yaml.
3. Aktifkan emulator atau sambungkan perangkat Android dengan USB debugging. Pastikan perangkat muncul di `flutter devices` dan memiliki akses internet.
4. Jalankan perintah berikut secara berurutan.

    flutter pub get
    flutter run

## Pemeriksaan

Jalankan `flutter analyze` dan `flutter test`. Tes menggunakan MockClient agar kondisi sukses, kosong, data rusak dan kegagalan HTTP dapat diulang. Jalankan `flutter build apk --debug` untuk membuat APK pengujian Android.
