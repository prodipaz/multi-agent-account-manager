# Multi-Agent Account Manager (Diehao)

[简体中文](README.md) | [English](README.en.md) | **Bahasa Indonesia**

[![Website](https://img.shields.io/badge/Website-diehao.ldjx7.qzz.io-1556e8?style=flat-square)](https://diehao.ldjx7.qzz.io)
[![Guide](https://img.shields.io/badge/Guide-Panduan%20Visual-0ea5e9?style=flat-square)](https://diehao.ldjx7.qzz.io/guide)
[![Upstream](https://img.shields.io/badge/Upstream-ldjx7%2Fmulti--agent--account--manager-24292f?style=flat-square)](https://github.com/ldjx7/multi-agent-account-manager)
[![Platforms](https://img.shields.io/badge/Platforms-macOS%20%7C%20Windows%20%7C%20Android%20%7C%20iOS-2ea44f?style=flat-square)](#unduh--instalasi)
[![License](https://img.shields.io/badge/License-Apache--2.0-blue?style=flat-square)](LICENSE)

> **Website Resmi**: [diehao.ldjx7.qzz.io](https://diehao.ldjx7.qzz.io) | **Panduan Visual**: [diehao.ldjx7.qzz.io/guide](https://diehao.ldjx7.qzz.io/guide) | **Repo Utama**: [ldjx7/multi-agent-account-manager](https://github.com/ldjx7/multi-agent-account-manager)

[Mulai Cepat](#mulai-cepat-3-menit) · [Fitur Tambahan Fork](#fitur-tambahan-di-fork-ini) · [Fitur Utama](#fitur-utama) · [Tangkapan Layar](#tangkapan-layar) · [Pengembangan Lokal](#pengembangan-lokal)

---

**Diehao** adalah workbench multi-akun AI lintas platform berbasis Tauri 2 (macOS / Windows / Android / iOS). Kelola banyak akun secara terisolasi dalam satu aplikasi, atur obrolan grup multi-AI, ikat IP keluar per akun melalui proxy/VLESS, dan sinkronkan antar perangkat desktop & seluler.

## Perbedaan Fork Ini dengan Repo Utama (`ldjx7/multi-agent-account-manager`)

| Aspek | Repo Utama (`upstream`) | Fork Ini (`prodipaz`) |
| --- | --- | --- |
| **Bahasa Antarmuka** | Hanya `简体中文` & `English` (default Mandarin/Inggris) | Ditambahkan **Bahasa Indonesia (`id`)** sebagai default (UI, error backend, tray desktop, & HTML awal), tetap bisa ganti ke `English` / `简体中文` |
| **Timezone Pool Proxy / VLESS** | Hanya pilihan timezone statis (manual / mengikuti sistem) | Ditambahkan mode **`auto` (Ikuti Timezone IP Proxy / VLESS)** & tombol **Deteksi dari IP** (mendukung node VLESS/VMess/Trojan/SS via `sing-box` & proxy manual) |
| **Pewarisan Timezone Akun** | Timezone pool hanya disalin saat akun pertama kali diikat | Akun terikat otomatis mewarisi & memperbarui timezone pool (termasuk mode `auto`) |
| **HUD IP & Timezone Realtime** | Tidak tersedia di header WebView | Tersedia **HUD IP keluar & Timezone aktif** di header WebView, tersinkron langsung ke `Emulation.setTimezoneOverride` & `Intl.DateTimeFormat` (klik untuk refresh) |
| **Sinkronisasi Update Upstream** | — | Dilengkapi GitHub Actions ([`sync-upstream.yml`](.github/workflows/sync-upstream.yml)) untuk auto-merge pembaruan dari repo utama tanpa menghapus fitur fork |

## Fitur Tambahan di Fork Ini

- **Antarmuka Bahasa Indonesia (`id`)**: Seluruh UI, pengaturan, pesan backend, dan tray sistem telah diterjemahkan ke Bahasa Indonesia sebagai bahasa default (tetap dapat diganti ke English / 简体中文 di Pengaturan).
- **Timezone Pool Proxy Otomatis (`auto`) & Deteksi IP VLESS**:
  - Preset **Ikuti Timezone IP Proxy / VLESS** (`auto`) dan tombol **Deteksi dari IP** pada pengaturan Pool Proxy.
  - Mendukung deteksi timezone IANA langsung dari node langganan VLESS/VMess/Trojan/SS (`sing-box`) maupun proxy manual, dan otomatis diterapkan ke WebView akun.
- **HUD IP & Timezone Realtime**:
  - Pill HUD langsung di header WebView akun yang menampilkan **IP keluar & lokasi** serta **Timezone aktual yang dikirim ke WebView** (`Emulation.setTimezoneOverride` + `Intl.DateTimeFormat`), dengan klik untuk refresh & sinkronisasi ulang seketika.
- **Auto-Sync Upstream**:
  - Dilengkapi workflow GitHub Actions ([`.github/workflows/sync-upstream.yml`](.github/workflows/sync-upstream.yml)) untuk menarik pembaruan dari `ldjx7/multi-agent-account-manager` secara berkala sambil mempertahankan seluruh fitur kustom di fork ini.

## Mulai Cepat 3 Menit

1. **Instal & jalankan**: Unduh dari Releases atau bangun langsung secara lokal (lihat [Pengembangan Lokal](#pengembangan-lokal)). Di macOS, seret ke `/Applications` dan jalankan `xattr -rd com.apple.quarantine /Applications/叠号.app` jika diblokir; di Windows, klik **More info → Run anyway**.
2. **Tambahkan akun pertama**: Pilih platform di sebelah kiri → klik **+ Tambah** untuk masuk. Jika login Google diblokir, ekspor cookie dari Chrome lalu tempel di pengaturan akun.
3. **Jelajahi fitur lainnya**: Gunakan **Pool Proxy** untuk IP keluar terpisah, **Sinkronisasi QR** untuk seluler, atau **Obrolan Grup** untuk mengoordinasikan beberapa AI sekaligus.

## Platform yang Didukung

| Platform | Keunggulan |
| --- | --- |
| **Muse · Meta** | Isolasi native, protokol Noise/Protobuf langsung, sinkronisasi media & kuota |
| **Hark** | Isolasi native, protokol langsung, OAuth browser, sinkronisasi kuota harian/bulanan |
| **Cue · Manus** | Protokol streaming, multi-peran (Agen cloud resmi + persona lokal terisolasi), sinkronisasi kredit |
| **Xiaodou · Doubao** | Protokol langsung via kode SMS, pindai QR, atau Cookie |
| **ChatGPT · Dot** | Login OAuth resmi, protokol native, kuota 5 jam / mingguan / Kredit |
| **Gemini · Google** | Mendukung impor Cookie |
| **Situs Kustom / API / CLI** | Preset untuk ChatGPT, Claude, Gemini, DeepSeek, Kimi & Grok, serta web app atau API kompatibel OpenAI |

## Fitur Utama

- **Isolasi Akun & Kuota Langsung**: Kontainer terisolasi native OS (penyimpanan SQLite), pelacakan kuota ringkas, serta peralihan cepat antara mode ringan (protokol) dan WebView.
- **Obrolan Grup Multi-AI & Media**: Mode **Paralel / Tinjauan / A2A Relay / Komandan**, `@channel` otomatis, unggah video hingga 500MB, ekstraksi teks PDF / DOCX / XLSX, pratinjau PDF langsung, dan unduhan media lintas platform.
- **Creative Studio / Kanvas Tak Terbatas (Pro)**: Image-to-video multi-referensi, durasi kustom, dan pembuatan alur kerja kanvas berbasis AI langsung dari obrolan.
- **Siaran Sekali Klik**: Kirim prompt ke semua akun yang sudah masuk di saluran terpilih secara bersamaan.
- **Pool Proxy 4-Platform (sing-box)**: Terintegrasi di macOS, Windows, iOS, dan Android dengan impor langganan (VLESS, VMess, Trojan, SS, Hysteria2), uji latensi per target platform, bypass-TUN, rotasi IP Resin, proxy berantai 2-hop, dan dukungan Clash Verge.
- **Sinkronisasi Terenkripsi Zero-Knowledge**: Transfer QR LAN sekali pakai, relay Cloudflare opsional, sinkronisasi WebSocket Docker / CF Workers, WebDAV, dan snapshot `.maam`.
- **Server MCP Lokal & Kontrol Desktop**: Server MCP lokal terautentikasi Bearer `127.0.0.1` untuk integrasi agen eksternal, 10 alat desktop dengan persetujuan berjenjang, dan kontrol jarak jauh E2EE.

## Tangkapan Layar

<p align="center">
  <img src="docs/screenshots/desktop-v05-overview.png" alt="Tampilan Desktop" width="90%" />
</p>

<p align="center">
  <img src="docs/screenshots/desktop-group-chat.png" alt="Obrolan Grup Multi-AI" width="49%" />
  <img src="docs/screenshots/desktop-v05-proxy-pool.png" alt="Pool Proxy Bawaan" width="49%" />
</p>

## Unduh & Instalasi

| Platform | File | Catatan |
| --- | --- | --- |
| macOS | `account-manager-macos-universal.dmg` | Apple Silicon & Intel (macOS 14+); seret ke `/Applications` |
| Windows | `account-manager-windows-x64-setup.exe` | x64 (Win 10 / 11); membutuhkan WebView2 |
| Android | `account-manager-android-universal-release.apk` | Android 7.0+ |
| iOS | `account-manager-ios-unsigned.ipa` | IPA unsigned iOS 17.0+; sign mandiri via Sideloadly / SideStore / AltStore |
| Ekstensi Browser | `account-manager-browser-extension.zip` | Muat unpacked di Mode Pengembang Chrome / Edge |

## Pengembangan Lokal

Persyaratan: Node.js 22+, Rust 1.85+, Go 1.25+ (sing-box seluler), Android SDK/NDK 26+, macOS + Xcode (iOS).

```bash
npm ci
node scripts/fetch-sing-box.mjs
npm run tauri -- dev
npm run tauri -- build
```

## Kredit & Lisensi

- Referensi: [qybaihe/botark](https://github.com/qybaihe/botark), [Resinat/Resin](https://github.com/Resinat/Resin).
- Dililisensikan di bawah [Apache-2.0](LICENSE).
