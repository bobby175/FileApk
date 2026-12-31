# FileApk

Repository penyimpanan terpusat untuk file APK Android & installer aplikasi Windows — dirapikan dengan **folder terpisah untuk masing-masing aplikasi**.

## Struktur Folder

```text
FileApk/
├── Catalyst/
│   ├── Catalyst-v3.9.13-release.apk
│   └── version.json
├── NontonYukk/
│   ├── NontonYukk.apk
│   └── version.json
├── ScanPDF/
│   ├── ScanPDF.apk
│   ├── version.json
│   └── README.md
└── NusaCast/
    ├── NusaCast-Live.apk
    ├── version.json
    └── README.md
```

---

## 1. Catalyst (Keuangan, Bisnis & Resepsi AI)

- **Folder:** [`Catalyst/`](./Catalyst)
- **File APK:** [`Catalyst-v3.9.13-release.apk`](https://raw.githubusercontent.com/bobby175/FileApk/main/Catalyst/Catalyst-v3.9.13-release.apk)
- **Manifest Update:** [`Catalyst/version.json`](https://raw.githubusercontent.com/bobby175/FileApk/main/Catalyst/version.json)
- **Versi:** `v3.9.13` (`versionCode 39`)
- **Ukuran:** 37.62 MB
- **Minimum Android:** Android 7.0 (API 24)
- **Package:** `com.catalyst.allinone`
- **SHA-256:** `56d353283c6652046bb5e4724db03ae117202a7cd17231ab34f12fc0571b42c0`

### Fitur Utama Catalyst
- Pencatatan keuangan pribadi, Mode Bisnis (Laba Rugi), dan Rekap Amplop & Kado Resepsi (Cloud Google Sheets / Lokal Offline).
- Scan struk AI, Floating AI Finance Coach, Kantong Bank & Deposito (Krom Bank dll.), Kartu Kredit, Crypto, dan Widget Layar Utama.
- Ekspor Laporan PDF bergaya Private Banking & Excel Multi-Sheet (`.xlsx`).
- **Update langsung di dalam aplikasi** (cek otomatis dari `Catalyst/version.json`, unduh in-app, dan **hapus otomatis file APK sementara setelah terpasang**).

---

## 2. NontonYukk

- **Folder:** [`NontonYukk/`](./NontonYukk)
- **File APK:** [`NontonYukk.apk`](https://raw.githubusercontent.com/bobby175/FileApk/main/NontonYukk/NontonYukk.apk) · ([GitHub Release `v1.3.5`](https://github.com/bobby175/FileApk/releases/download/v1.3.5/NontonYukk.apk))
- **Manifest Update:** [`NontonYukk/version.json`](https://raw.githubusercontent.com/bobby175/FileApk/main/NontonYukk/version.json)
- **Versi:** `v1.3.5` (`versionCode 9`)
- **Ukuran:** 1.97 MB
- **Minimum Android:** Android 7.0 (API 24)
- **Package:** `com.nontonyukk.app`
- **SHA-256:** `c7000f800ab09db05b2dc621eca873c2fc2b6b072887a454f57c60f17d4dea90`

### Fitur Utama NontonYukk
- **Menu Nobar lintas jaringan (Wi-Fi/4G/5G)** dengan kode rahasia room (enkripsi **AES-256-GCM**): sinkron URL & episode, reload, scroll, ganti server/iframe player, kecepatan putar, **Play / Pause / Seek**, **auto layar penuh**, serta **sinkronisasi waktu film otomatis tiap 60 dtk + pemulihan buffering**.
- **Cast ke TV Android**: Mirror layar sistem, **Kirim ke NontonYukk TV via Nobar**, atau teruskan stream `.m3u8`/`.mp4` & link halaman ke aplikasi Cast eksternal (Web Video Cast / VLC).
- **Layar kecil (Picture-in-Picture / PiP)** otomatis saat aplikasi diminimize selama video diputar, lengkap dengan tombol Play/Pause dan menjaga layar tetap menyala selama video PiP berjalan.
- **Layar tetap menyala** saat aplikasi dibuka (otomatis kembali sleep saat di-close/minimize atau video PiP dijeda), dapat diatur melalui **Pengaturan**.
- **Update langsung di dalam aplikasi** (cek dari `NontonYukk/version.json` + verifikasi SHA-256, unduh dengan progress bar, dan **hapus otomatis file APK setelah update terpasang**).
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

---

## 4. NusaCast (Studio Windows, Lite Windows & Live Android)

- **Folder:** [`NusaCast/`](./NusaCast)
- **Manifest Update (Semua Edisi):** [`NusaCast/version.json`](https://raw.githubusercontent.com/bobby175/FileApk/main/NusaCast/version.json)
- **NusaCast Studio (Windows x64):** [`NusaCast-Studio-v1.8.8-beta-Setup.exe`](https://github.com/bobby175/FileApk/releases/download/nusacast-v1.8.8-beta/NusaCast-Studio-v1.8.8-beta-Setup.exe) — `v1.8.8-beta` (132.07 MB)
- **NusaCast Lite (Windows x64):** [`NusaCast-Lite-Setup.exe`](https://github.com/bobby175/FileApk/releases/download/nusacast-v1.8.8-beta/NusaCast-Lite-Setup.exe) — `v1.0.2-beta` (123.88 MB)
- **NusaCast Live (Android 7.0+):** [`NusaCast-Live.apk`](https://raw.githubusercontent.com/bobby175/FileApk/main/NusaCast/NusaCast-Live.apk) · ([GitHub Release `nusacast-v1.8.8-beta`](https://github.com/bobby175/FileApk/releases/download/nusacast-v1.8.8-beta/NusaCast-Live-v1.8.8-beta.apk)) — `v1.8.8-beta` (`versionCode 28`, 29.05 MB)
- **Package Android:** `com.nusacast.live`
- **SHA-256 Studio:** `aab22b517275a289fe168d9d557147cdce460261566b6f557a673f2f80c2a2d8`
- **SHA-256 Lite:** `cbd0f24892713b2d01a05945ccc67da4d015d5b2ea1418a3b547de481e300fc7`
- **SHA-256 Android:** `4b87a7381860c5f3c528fa2bc2230fab8929cf8a192b1b82e371059e9c4841d6`

### Fitur Utama NusaCast
- **NusaCast Studio & Lite (Windows)**: Server MediaMTX terintegrasi (RTMP, WebRTC low-latency, HLS, RTSP), USB Bridge Android, Tailscale, Multi-Restream, Recording MP4, OBS Virtual Camera, scrcpy control, dan desain konsol Obsidian Gelap/Terang yang ringan.
- **NusaCast Live (Android)**: Publisher kamera & screen share RTMP, perpindahan orientasi **Portrait <-> Landscape langsung saat live** beserta watermark, kontrol **Exposure langsung di layar**, dan **Crop Berbagi Layar** presisi.
- **Update langsung di dalam aplikasi** (cek otomatis dari `NusaCast/version.json`, verifikasi SHA-256, unduh in-app, fallback mirror APK, dan **hapus otomatis installer/APK sementara setelah terpasang**).
