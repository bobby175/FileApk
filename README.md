# FileApk

Repository penyimpanan terpusat untuk file APK Android — dirapikan dengan **folder terpisah untuk masing-masing aplikasi**.

## Struktur Folder

```text
FileApk/
├── Catalyst/
│   ├── Catalyst-v3.9.8-release.apk
│   └── version.json
└── NontonYukk/
    └── NontonYukk.apk
```

---

## 1. Catalyst (Keuangan, Bisnis & Resepsi AI)

- **Folder:** [`Catalyst/`](./Catalyst)
- **File APK:** [`Catalyst-v3.9.8-release.apk`](https://raw.githubusercontent.com/bobby175/FileApk/main/Catalyst/Catalyst-v3.9.8-release.apk)
- **Manifest Update:** [`Catalyst/version.json`](https://raw.githubusercontent.com/bobby175/FileApk/main/Catalyst/version.json)
- **Versi:** `v3.9.8` (`versionCode 34`)
- **Ukuran:** 37.53 MB
- **Minimum Android:** Android 7.0 (API 24)
- **Package:** `com.catalyst.allinone`
- **SHA-256:** `4c05f8df857135dbc371570dc8b0ea87de05864bfc0024a480a1cd235fda7a82`

### Fitur Utama Catalyst
- Pencatatan keuangan pribadi, Mode Bisnis (Laba Rugi), dan Rekap Amplop & Kado Resepsi (Cloud Google Sheets / Lokal Offline).
- Scan struk AI, Floating AI Finance Coach, Kantong Bank & Deposito (Krom Bank dll.), Kartu Kredit, Crypto, dan Widget Layar Utama.
- Ekspor Laporan PDF bergaya Private Banking & Excel Multi-Sheet (`.xlsx`).
- **Update langsung di dalam aplikasi** (cek otomatis dari `Catalyst/version.json`, unduh in-app, dan **hapus otomatis file APK sementara setelah terpasang**).

---

## 2. NontonYukk

- **Folder:** [`NontonYukk/`](./NontonYukk)
- **File APK:** [`NontonYukk.apk`](https://raw.githubusercontent.com/bobby175/FileApk/main/NontonYukk/NontonYukk.apk) · ([Releases Latest](https://github.com/bobby175/FileApk/releases/latest/download/NontonYukk.apk))
- **Versi:** `v1.1.0`
- **Ukuran:** 1.9 MB
- **Minimum Android:** Android 7.0 (API 24)
- **Package:** `com.nontonyukk.app`
- **SHA-256:** `0b67b06e2adae1a3a651938a47e4f4ad67b58a7d0f9cf81e0ee534cfd8a7b3dc`

### Fitur Utama NontonYukk
- Daftar situs sinkron otomatis secara berkala (tiap 30 menit, plus saat dibuka ulang setelah >15 menit) dari web NontonYukk dengan cache offline.
- Halaman **Pengaturan** native yang bersih (toggle auto-refresh, status sinkronisasi terakhir, pengecualian situs, salin Private DNS AdGuard, cek update APK).
- Browser streaming bawaan dengan **Anti-Iklan** (3.865+ domain iklan/tracker/popunder), pemblokir popup tab baru, pemblokir redirect berbahaya, dan filter kosmetik/overlay.
- Pemutar video fullscreen otomatis landscape.
- Mendukung HP, tablet, dan **Android TV** (navigasi D-pad + Leanback launcher).
