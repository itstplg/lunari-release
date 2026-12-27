# Changelog Lunari

## v0.0.04 — 2026-12-27 11:35 UTC
- Add files via upload

# Changelog

## Patch v4 — Perbaikan URL Cek Update (`itstplg/lunari-release`)
- Mengisi `VERSION_JSON_URL` ke `https://raw.githubusercontent.com/itstplg/lunari-release/main/version.json` dengan *cache-busting*.
- Menambahkan status error yang jelas di Pengaturan jika `version.json` gagal diakses (HTTP error / offline) alih-alih menampilkan *"sudah versi terbaru"*.
