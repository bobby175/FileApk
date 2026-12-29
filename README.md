# FileApk

Repository penyimpanan terpusat untuk file APK Android — dirapikan dengan **folder terpisah untuk masing-masing aplikasi**.

## Struktur Folder

```text
FileApk/
├── Catalyst/
│   ├── Catalyst-v3.9.11-release.apk
│   └── version.json
├── NontonYukk/
│   ├── NontonYukk.apk
│   └── version.json
└── ScanPDF/
    ├── ScanPDF.apk
    ├── version.json
    └── README.md
```

---

## 1. Catalyst (Keuangan, Bisnis & Resepsi AI)

- **Folder:** [`Catalyst/`](./Catalyst)
- **File APK:** [`Catalyst-v3.9.11-release.apk`](https://raw.githubusercontent.com/bobby175/FileApk/main/Catalyst/Catalyst-v3.9.11-release.apk)
- **Manifest Update:** [`Catalyst/version.json`](https://raw.githubusercontent.com/bobby175/FileApk/main/Catalyst/version.json)
- **Versi:** `v3.9.11` (`versionCode 37`)
- **Ukuran:** 37.58 MB
- **Minimum Android:** Android 7.0 (API 24)
- **Package:** `com.catalyst.allinone`
- **SHA-256:** `094d0c3fa37c34dc6e516b5ea8ba4f002f6dc8ce2c2d6cb80d49d18ec2c33688`

### Fitur Utama Catalyst
- Pencatatan keuangan pribadi, Mode Bisnis (Laba Rugi), dan Rekap Amplop & Kado Resepsi (Cloud Google Sheets / Lokal Offline).
- Scan struk AI, Floating AI Finance Coach, Kantong Bank & Deposito (Krom Bank dll.), Kartu Kredit, Crypto, dan Widget Layar Utama.
- Ekspor Laporan PDF bergaya Private Banking & Excel Multi-Sheet (`.xlsx`).
- **Update langsung di dalam aplikasi** (cek otomatis dari `Catalyst/version.json`, unduh in-app, dan **hapus otomatis file APK sementara setelah terpasang**).

---

## 2. NontonYukk

- **Folder:** [`NontonYukk/`](./NontonYukk)
- **File APK:** [`NontonYukk.apk`](https://raw.githubusercontent.com/bobby175/FileApk/main/NontonYukk/NontonYukk.apk) · ([GitHub Release `v1.2.0`](https://github.com/bobby175/FileApk/releases/download/v1.2.0/NontonYukk.apk))
- **Manifest Update:** [`NontonYukk/version.json`](https://raw.githubusercontent.com/bobby175/FileApk/main/NontonYukk/version.json)
- **Versi:** `v1.2.0` (`versionCode 3`)
- **Ukuran:** 1.92 MB
- **Minimum Android:** Android 7.0 (API 24)
- **Package:** `com.nontonyukk.app`
- **SHA-256:** `c217d00916578a90f28c1b843f311284708ef0fcf07b99424e1553ace89484d3`

### Fitur Utama NontonYukk
- **Update langsung di dalam aplikasi** (cek rilis otomatis tiap 6 jam & manual dari Pengaturan, unduh dengan progress bar, dan **hapus otomatis file APK setelah update terpasang**).
- Daftar situs sinkron otomatis secara berkala (tiap 30 menit, plus saat dibuka ulang setelah >15 menit) dari web NontonYukk dengan cache offline.
- Halaman **Pengaturan** native yang bersih (toggle auto-refresh, status sinkronisasi terakhir, pengecualian situs, salin Private DNS AdGuard, cek update APK).
- Browser streaming bawaan dengan **Anti-Iklan** (3.865+ domain iklan/tracker/popunder), pemblokir popup tab baru, pemblokir redirect berbahaya, dan filter kosmetik/overlay.
- Riwayat terakhir dibuka dengan tombol Hapus yang responsif & tahan chip untuk menghapus satu item.
- Pemutar video fullscreen otomatis landscape.
- Mendukung HP, tablet, dan **Android TV** (navigasi D-pad + Leanback launcher).
---

## 3. ScanPDF (Scanner Dokumen AI, Alat PDF & Brankas Terenkripsi)

- **Folder:** [`ScanPDF/`](./ScanPDF)
- **File APK:** [`ScanPDF.apk`](https://raw.githubusercontent.com/bobby175/FileApk/main/ScanPDF/ScanPDF.apk) · ([GitHub Release `scanpdf-v1.1.1`](https://github.com/bobby175/FileApk/releases/download/scanpdf-v1.1.1/ScanPDF.apk))
- **Manifest Update:** [`ScanPDF/version.json`](https://raw.githubusercontent.com/bobby175/FileApk/main/ScanPDF/version.json)
- **Versi:** `v1.1.1` (`versionCode 3`)
- **Ukuran:** 40.52 MB (`arm64-v8a`, `armeabi-v7a`)
- **Minimum Android:** Android 7.0 (API 24)
- **Package:** `com.scanpdf.app`
- **SHA-256:** `9c1eb72352e6468caa09c3e35d8edb6a117db7a6180fe4c51a0b96dcfff9fdb7`

### Fitur Utama ScanPDF
- **Scanner Dokumen Presisi & AI**: Google ML Kit Document Scanner + Kamera Live dengan 8-point mesh dewarp, auto-deskew, ukuran kertas kustom (A4, F4, Letter, Legal, KTP, mm/cm/inch), filter AI & penyesuaian real-time 60 FPS.
- **OCR → File Digital Asli**: Ubah hasil scan menjadi PDF vektor asli, dokumen Word (`.docx`), serta tabel siap salin ke Excel/CSV.
- **PDF Viewer & Menu Tools**: Muncul langsung saat membuka PDF dari WhatsApp/File Manager lengkap dengan menu Tools & pembuka PDF ber-password.
- **Edit Teks PDF, Tanda Tangan & Watermark**: Deteksi & ubah teks pada halaman PDF, Tip-Ex, tanda tangan transparan + impor foto TTD, dan watermark live.
- **Alat PDF Lengkap**: Gabung PDF & setarakan ukuran seluruh halaman, ubah ukuran kertas, kompres PDF, rotasi, hapus, urutkan ulang, dan ekstrak halaman ke PDF/PNG.
- **Brankas Berkas Penting (AES-256-GCM)**: Simpan KTP, KK, Ijazah, NPWP, BPJS dengan kunci Sidik Jari / Kunci Layar HP / PIN Custom, blokir screenshot (`FLAG_SECURE`), dan **Bagikan ke WhatsApp / Drive dalam bentuk PDF ber-password AES-256** (+ watermark verifikasi opsional).
- **Update langsung di dalam aplikasi** (cek otomatis dari `ScanPDF/version.json`, verifikasi SHA-256, unduh in-app, dan **hapus otomatis file APK setelah selesai diinstal**).
