# Changelog Lunari

## v0.0.01 — 2026-12-27 11:04 UTC
- first build


## 0.0.01
- Rilis awal aplikasi **Lunari: Kalender Imlek Hokkien** (Kotlin + Jetpack Compose).
- Desain **Opsi 4 final**: hero merah melengkung, angka Masehi besar + kartu emas Imlek (badge Status & teks Hokkien), strip ramping Shio/Ciong.
- Toggle kalender **Minggu / Bulan** dimulai dari hari **Senin**.
- Perhitungan offline 100% menggunakan `cn.6tail:lunar:1.7.9` (Ce It, Cap Go, Lun Gwee, 24 Musim Hokkien, Hari Raya Hokkien, Tong Su).
- Konverter tanggal dua arah (Masehi ↔ Imlek).
- Alarm otomatis Ce It & Cap Go (`AlarmManager` + `BootReceiver`, bisa Hari H atau H-1).
- Auto-update APK 2 jalur (otomatis saat buka aplikasi & manual di Pengaturan dengan progress bar + langsung install + hapus APK otomatis setelah install/batal).
