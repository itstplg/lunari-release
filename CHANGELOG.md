# Changelog Lunari

## v0.0.18 — 2026-12-28 17:31 UTC
- Add files via upload

# Changelog — Patch v19 (Optimasi Performa & Background Widget 2×1 24K Gold)

- **Optimasi RAM & UI Thread (Poin 1 & 2):**
  - `LunarHelper.getInfoRaw()` ditambahkan agar pemindaian 370 hari di `LunarAlarmScheduler` tidak menimpa cache 96 entri kalender layar utama.
  - Perhitungan `fullAgenda` (180 hari), `yearAgenda` (365 hari), dan penjadwalan ulang notifikasi di `MainScreen.kt` dipindahkan ke `Dispatchers.Default` agar tombol & animasi tetap mulus tanpa *stutter*.
  - `DynamicIconManager.scheduleNextMidnight()` tetap memakai `RTC_WAKEUP` agar pergantian ikon tengah malam tidak tertunda.
- **Latar Widget `2×1` Tanpa Bingkai (Selaras Halaman Utama):**
  - `widget_bg_gold_right_festival.xml`: Diagonal **24K Imperial Gold Foil** bersih tanpa garis tepi (`#FFF8DC → #F4CB5E → #C68A1E`).
  - `widget_bg_gold_right.xml` & `widget_bg_ivory_left.xml`: *champagne-gold matte* kalem & *ivory cotton-paper* bersih tanpa bingkai.
  - Tata letak, ukuran font, dan teks `widget_lunari_2x1.xml` **tidak diubah**.
