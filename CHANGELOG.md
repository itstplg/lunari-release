# Changelog Lunari

## v0.0.20 — 2026-12-29 17:10 UTC
- Add files via upload

# Changelog — Patch v21 (Ganti Ikon, Widget & Tile Presisi 00:00:05)

- **Timer Senyap Presisi (`setExactAndAllowWhileIdle`):** Menambahkan kembali izin `SCHEDULE_EXACT_ALARM` di `AndroidManifest.xml` dan memperbarui `DynamicIconManager.kt` agar pergantian **ikon `1–31`, Widget `2×1`, dan Quick Settings Tile** berjalan tepat di `00:00:05` bila izin aktif—dengan *fallback* aman ke `setAndAllowWhileIdle` bila belum diizinkan (nol crash).
- **Sinkronisasi Quick Settings Tile:** `MidnightIconReceiver.kt` kini ikut memanggil `LunariTileService.requestTileUpdate(context)` setiap pergantian hari.
- **Tombol 1-Ketuk di Pengaturan:** Menambah tombol **`Aktifkan Ganti Ikon Tepat 00:00:05`** di *Pengaturan* (Android 12+) untuk membuka halaman izin *Alarm & pengingat* secara langsung.
