<div align="center">

# 🕹️ SavePoint Projects

**Release publik aplikasi-aplikasi SavePoint Lab.**
APK berversi, bertag per aplikasi, terverifikasi SHA-256.

![status](https://img.shields.io/badge/status-rilis%20resmi-yellow)
![platform](https://img.shields.io/badge/platform-Android-3ddc84)
![verifikasi](https://img.shields.io/badge/verifikasi-SHA--256-1abc9c)

</div>

---

## Aplikasi

| Aplikasi | Deskripsi | Release |
| --- | --- | --- |
| **SavePoint DL** | Downloader video Android lokal — yt-dlp + ffmpeg berjalan di HP, sesi login tidak pernah keluar perangkat | tag `savepoint-dl-v*` |
| **PixelQuest Player** | Pemutar video Android ala MX Player berkulit pixel (tema Gelap/Terang/Senja ala SPDL) — pustaka folder otomatis, dot merah file baru, kontrol lengkap + gesture, Pencari Duplikat internal/SD | tag `pixelquest-player-v*`, terbaru [v2.8](https://github.com/velunaprojects/SavePoint-Projects/releases/tag/pixelquest-player-v2.8) |
| **SavePoint Convert** | Konverter format video + trim/cut + efek echo/ghost trail "Tangan Ninja" lokal tanpa watermark — preset Ramah WA/HP, preset/slider/prompt kata kunci offline, pratinjau 3 detik | tag `savepoint-convert-v*`, terbaru [v1.1](https://github.com/velunaprojects/SavePoint-Projects/releases/tag/savepoint-convert-v1.1) |

Unduh APK dari [Releases](../../releases), pilih tag aplikasi dan
versi yang diinginkan. Nama file selalu menyertakan versi, dan
SHA-256-nya tercatat di catatan rilis serta `update.json`.

## Cara update bekerja

Setiap aplikasi mengecek update-nya sendiri ke repo ini:

1. Aplikasi meminta daftar release dari GitHub API.
2. Release disaring berdasarkan **prefix tag aplikasinya**
   (mis. `savepoint-dl-v`), jadi aplikasi tidak akan salah mengambil
   update aplikasi lain.
3. Berkas `update.json` pada release terbaru dibaca: berisi
   `versionCode`, `versionName`, nama APK, dan SHA-256.
4. Bila `versionCode` release lebih besar dari yang terpasang,
   aplikasi menawarkan download, memverifikasi SHA-256 file yang
   turun, lalu menampilkan prompt install Android.

## Catatan

- Semua build *debug-signed* untuk sideload pribadi, bukan Play
  Store; Android akan menampilkan peringatan aplikasi tidak dikenal
  saat pemasangan dan meminta izin install dari sumber ini.
- Source code dikembangkan di repo private. Komponen pihak ketiga
  mengikuti lisensinya masing-masing, tercatat di catatan rilis.
- Aplikasi bersifat local-first: tidak ada server kami, tidak ada
  analytics/telemetry, data sesi pengguna tidak dikirim ke mana pun
  selain situs tujuan pengguna sendiri.

---

<div align="center">
<sub>Dibangun dan dirawat oleh Andra & Kira · Medan, Indonesia</sub>
</div>
