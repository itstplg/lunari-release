# Changelog Lunari

## v0.0.07 — 2026-12-27 13:36 UTC
- Add files via upload

# Changelog

## Patch v7 — Perbaikan Lengkap Hero, Agenda, Tong Su Expandable, Notifikasi 09:00/14:00 & Optimasi Baterai
- **Hero Masehi & Imlek Diperbesar**: Angka Masehi kiri diperbesar ke `68.sp`, angka Imlek kanan ke `48.sp`, dan teks Hokkien dipisah menjadi 2 baris lebih besar (`Cap It Gwee` di atas, `Cap Kauw` di bawah).
- **Fix Hitungan Pekan**: Perhitungan pekan kini dihitung dari awal tahun (`1 Januari`), sehingga `27 Des 2026` tampil benar sebagai **Pekan ke-52** (bukan Pekan ke-1).
- **Widget `2×1` Lebih Besar**: Seluruh teks tanggal Masehi & Imlek pada widget diperbesar agar lebih mudah dibaca.
- **Agenda Penting Profesional**: Dipindah di atas Tong Su dengan **chip filter** (`Semua`, `Ce It/Cap Go`, `Kelenteng`, `Musim`, `Libur`) dan tombol **Lihat Semua Agenda** hingga 180 hari ke depan.
- **Pop-up Agenda Lebih Proporsional**: Tombol *Tutup* & *Lihat Tanggal* dirapikan sejajar satu baris, dan saat *Lihat Tanggal* diklik otomatis mengubah tanggal sekaligus **scroll mulus ke paling atas**.
- **Tong Su Expandable di Paling Bawah**: Tertutup secara default agar layar tetap ringkas, tinggal ketuk untuk membuka rincian *Baik & Hindari*.
- **Notifikasi Push Lembut (`09:00` & `14:00`)**: Menggantikan alarm dengan notifikasi hemat baterai (`setAndAllowWhileIdle`, tanpa wajib izin exact alarm), tetap bisa dimatikan per waktu.
- **Optimasi Baterai & Performa**: Guard sinkronisasi harian di `onResume` agar ikon/widget/tile tidak diperbarui berulang kali di hari yang sama, plus `key` stabil pada daftar Agenda.
- **Auto-Update Aman**: Handle redirect GitHub Releases lintas domain, validasi ukuran APK, dan hapus otomatis file APK sementara saat dibatalkan, gagal, izin ditolak, maupun kembali dari installer.
