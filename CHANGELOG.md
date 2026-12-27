# Changelog Lunari

## v0.0.06 — 2026-12-27 12:07 UTC
- Add files via upload

# Changelog

## Patch v6 — Fix Auto-Updater Real-Time, Status Bar Crimson & Card Masehi Opsi B
- **Fix Auto-Updater (`AppUpdater.kt`)**: Membaca langsung dari **GitHub Releases API** (`releases/latest`) sehingga bebas cache CDN `raw.githubusercontent.com` yang sempat tertahan di `v0.0.04` (fallback ke `version.json` tetap aktif). Pesan toast juga menampilkan versi terpasang asli (`v0.0.05`, dst.).
- **Status Bar Menyatu Crimson**: Warna *status bar* atas otomatis mengikuti merah crimson hero (`#88101A` terang / `#7D1922` gelap) dengan ikon putih, plus *navigation bar* bawah serasi.
- **Card Masehi Opsi B (Tinggi Seimbang)**: Tinggi kartu kiri & kanan sama persis (`IntrinsicSize.Max`), ukuran font asli dipertahankan, ditambah garis tipis dan ringkasan **Hari • Pekan ke-X** serta **Hari ke-Y dari Z**.
- **Menu Bawah Serasi**: Indikator aktif `Beranda` / `Konverter` / `Pengaturan` diganti dari ungu bawaan ke merah crimson lembut (terang) / *soft rose* (gelap).
