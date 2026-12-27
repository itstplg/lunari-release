# Changelog Lunari

## v0.0.09 — 2026-12-27 14:24 UTC
- Add files via upload

# Changelog — Lunari (Patch v10)

- **Floating Ruby Glass Dock**: Panel navigasi bawah diganti menjadi kapsul melayang kaca merah ruby transparan dengan garis tepi emas champagne tipis, tab aktif gradasi emas satin + titik cahaya emas, dan animasi perpindahan halus antar tab. Seluruh daftar diberi ruang gulir ekstra di bawah agar tidak tertutup dock.
- **Ulang Tahun Imlek Keluarga (Input Masehi)**: Input cukup **Tanggal, Bulan, dan Tahun Masehi** lahir (tanpa bingung tanggal Imlek atau bulan kabisat). Aplikasi otomatis mengonversi ke Imlek Hokkien + Shio, menampilkan pratinjau langsung, dan menghitung perayaan tahunan beserta usia.
- **Optimasi RAM (Aktif & Latar Belakang)**: Menambahkan LRU cache terbatas (maks. 96 entri) di `LunarHelper` agar tidak membuat ulang objek kalender berulang saat scroll, memisahkan pemindaian agenda agar cache tetap ramping, dan otomatis mengosongkan cache saat `onStop` / `onTrimMemory`.
