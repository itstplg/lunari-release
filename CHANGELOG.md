# Changelog Lunari

## v0.0.08 — 2026-12-27 14:04 UTC
- Add files via upload

# Changelog — Lunari (Patch v9)

- **Hero Tanggal Masehi**: Angka tanggal diperbesar (74sp) dan diposisikan lebih turun secara proporsional di tengah kartu; nama bulan (Desember, September, November, dll.) disesuaikan ke 14.5sp dengan ruang kartu kiri sedikit lebih lebar agar tampil penuh tanpa terpotong.
- **Sinkron Libur Nasional 1× Sebulan**: Interval sinkronisasi otomatis diubah dari 7 hari menjadi 30 hari agar lebih hemat daya dan tidak ada koneksi standby.
- **Cek Update Otomatis 1× Saat Pertama Dibuka**: Pengecekan otomatis hanya berjalan sekali per sesi aplikasi dibuka; tidak ada koneksi latar belakang di luar itu.
- **Langsung Install & Changelog Scrollable**: File APK yang sudah terunduh kini bisa langsung dipasang lewat tombol **Install Sekarang** tanpa download ulang 2× (tetap otomatis dibersihkan setelah terpasang atau saat batal/klik Nanti), dan daftar changelog bisa di-scroll dengan rapi.
- **Perbaikan Compile Kotlin**: Memperbaiki tanda kutip ganda di dalam teks kosong daftar ulang tahun keluarga pada `MainScreen.kt` (error `Unresolved reference: Tambah`).
