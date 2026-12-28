# Changelog Lunari

## v0.0.12 — 2026-12-28 02:17 UTC
- Add files via upload

# Changelog — Lunari (Patch v13)

- **Sinkronisasi Otomatis Ganti Hari (Ikon & Widget)**: Menambahkan broadcast `DATE_CHANGED`, `TIME_SET`, `TIMEZONE_CHANGED`, dan `MY_PACKAGE_REPLACED` di `AndroidManifest.xml` + `BootReceiver.kt`, sehingga ikon `1–31`, Widget `2×1`, Quick Settings Tile, dan jadwal notifikasi ikut terbarui otomatis meski alarm tengah malam sempat ditunda penghemat baterai Android.
- **Kartu Hero Cerah & Bersih (Tanpa Efek Gelap)**: Menghapus overlay bayangan hitam/cokelat gelap di bagian bawah kedua kartu hero dan menggantinya dengan gradasi cerah beraksen *shadow* halus di luar kartu agar tetap tampak 3D mengambang namun terang dan bersih.
- **Tinggi Kartu Hero Kembali Kompak**: Menyelaraskan kembali padding dan ukuran angka (`68sp` Masehi / `48sp` Imlek Sans-Serif bold) sehingga tinggi kartu hero kembali proporsional seperti semula.
