<div align="center">
  <img src="https://www.superwao.cn/apps/wowomanga/brand/wowo-appicon-light.svg" width="88" height="88" alt="Wovum Logo" />
  <h1>Wovum (喔喔漫画) 2.0.4 — Cross-Platform Local &amp; NAS Comic Reader Handbook</h1>
  <p>A local-first comic, manga &amp; e-book library for iOS, iPadOS, and Android. Over 4 years of continuous craft since late 2022 (first launched March 2023). Zero server lock-in, native cloud drives, and on-device offline AI colorization &amp; 2× upscaling.</p>

  <p>
    <a href="https://www.superwao.cn/en/apps/wowomanga"><img src="https://img.shields.io/badge/Official%20Site-Wovum-FFC21A?style=flat-square&logoColor=16171B" alt="Website" /></a>
    <a href="https://apps.apple.com/us/app/id6446871528"><img src="https://img.shields.io/badge/App%20Store-iOS%20%2F%20iPadOS-0D96F6?style=flat-square&logo=apple&logoColor=white" alt="App Store" /></a>
    <a href="https://play.google.com/store/apps/details?id=com.comics.wowomanga"><img src="https://img.shields.io/badge/Google%20Play-Android-34A853?style=flat-square&logo=googleplay&logoColor=white" alt="Google Play" /></a>
    <a href="https://www.superwao.cn/en/apps/wowomanga/guides"><img src="https://img.shields.io/badge/Guides-20%20Tutorials-16171B?style=flat-square" alt="Guides" /></a>
    <a href="https://www.superwao.cn/apps/wowomanga/roadmap"><img src="https://img.shields.io/badge/Roadmap-Live-22C55E?style=flat-square" alt="Roadmap" /></a>
  </p>

  <p>
    <strong>English</strong> · <a href="./README_ZH.md">简体中文</a> ·
    <a href="https://www.superwao.cn/en/apps/wowomanga">Website</a> ·
    <a href="https://www.superwao.cn/en/apps/wowomanga/guides">Setup Guides</a> ·
    <a href="https://www.superwao.cn/en/apps/wowomanga/changelog">Changelog</a>
  </p>
</div>

---

> **Summary**: **Wovum (喔喔漫画)** is a private local and self-hosted comic/manga reader for **iOS, iPadOS, and Android** conceived in late 2022 and continuously maintained since March 2023. It streams **SMB, WebDAV, OPDS/PSE (Komga, Kavita, Calibre-Web, LANraragi), OpenList, iCloud Drive, OneDrive, Dropbox, Aliyun Drive, and Baidu Netdisk**, opens **CBZ/CBR/RAR5/7Z/CB7/EPUB/MOBI/AZW3/PDF** directly without extraction, syncs progress across iOS and Android via your own storage (`.wowo-sync`), and runs a **100% offline 3-tier AI Manga Colorizer + 2× Super-Resolution** strictly on your device. **No comic content or online piracy sources are bundled.**

## Key Capabilities (v2.0.4)

- **Cross-Platform From Day One**: Tailored experiences for iPhone, iPad (sidebar workbench, `⌘K` quick search, 7-column catalog table), and Android phones, tablets, and foldables.
- **9 Formats Without Repacking**: Direct streaming support for `.cbz`, `.zip`, `.cbr`, `.rar` (RAR4 &amp; RAR5), `.cb7`, `.7z`, `.epub`, `.mobi`, `.azw3`, `.pdf`, and local image folders. Includes **Archive Password Vault** (auto-unlocks encrypted multi-volume series), on-demand nested archive expansion, natural numeric sorting, and **Library Health Toolbox** (duplicate scan, cover repair, lossless Shift-JIS/GBK garbled filename fix).
- **Zero-Copy Local Storage**: Import folders in **Reference Original Files** mode without duplicating gigabytes into app storage, paired with **Watch Folders** for one-tap rescanning.
- **Zero-Server Cross-OS Sync (`.wowo-sync`)**: Stores reading progress, bookmarks, series grouping, and lightweight cover indexes inside your own writable SMB or WebDAV directory—syncing seamlessly between iOS and Android without sending your library to third-party servers.
- **100% On-Device Offline AI Colorizer &amp; 2× Upscaling**: Lite, Pro, and Ultra offline tiers with live split-screen compare, watercolor reveal, silent next-page prefetch, and zero artwork uploads.
- **Tactile Reading &amp; Bookshelf**: Real-cover **3D Spine Wall** with share posters, realistic 3D page curl, RTL manga spreads (single cover + ±1 page offset), seamless webtoon strip, Warm Paper eye-care (filters never tint UI bars), 40 canvas shades, Wi-Fi transfer, and PIN + biometric App Lock with screen-recording/screenshot protection.

## Pricing &amp; Why We Maintain a Cross-Platform Account System

- **Free Forever (No Account Required)**: Unlimited local reading across all 9 formats, 3D Spine Wall, Wi-Fi transfer, App Lock, read-only cloud restore, and **1 free NAS/cloud connection**.
- **PRO Membership**: Flexible **monthly / quarterly / annual subscriptions** plus a **one-time lifetime unlock** (see App Store, Google Play, or in-app for current regional pricing; eligible channels also offer a free trial pass) — unlocks unlimited cloud connections, `.wowo-sync` auto sync, full AI colorizer/upscaler tiers, and an ad-free experience.
- **One Account Across iOS &amp; Android**: We intentionally built and fund our own lightweight account server every year for one purpose: so dual-platform readers pay once and unlock PRO across both iOS and Android (up to 3 active devices, self-managed in-app). Your account never stores or touches your comics, library list, or NAS credentials. Lapsed subscriptions downgrade gently without ever deleting your data.

## Self-Hosted Server &amp; Cloud Matrix

| Protocol / Service | Tested Compatibility | Notes |
| --- | --- | --- |
| **SMB (v2/v3)** | Synology DSM, fnOS (飞牛), UGREEN, ZSpace, QNAP, Unraid, Windows/macOS | Page-by-page streaming; optional write permission for `.wowo-sync` |
| **WebDAV** | Synology, Nextcloud, OpenList (AList), 123Pan, PikPak, InfiniCLOUD | Built-in presets + HTTP 302 redirect streaming for cloud aggregators |
| **OPDS / OPDS-PSE** | **Komga**, **Kavita**, **Calibre-Web**, **LANraragi** | Read-only catalog browsing + Page Streaming Extension (PSE) |
| **Native Cloud Drives** | Apple iCloud Drive (iOS), OneDrive, Dropbox, Aliyun Drive, Baidu Netdisk | Direct client auth; credentials stored strictly in OS secure storage |

See full compatibility notes in [`docs/nas-and-opds-compatibility.md`](./docs/nas-and-opds-compatibility.md) and sync privacy architecture in [`docs/wowo-sync-overview.md`](./docs/wowo-sync-overview.md).

## Official Documentation &amp; Setup Guides

- [How to Choose a Local &amp; NAS Manga Reader in 2026](https://www.superwao.cn/en/apps/wowomanga/guides/local-nas-manga-reader-buying-guide-2026)
- [SMB, WebDAV, OPDS &amp; OpenList Protocol Guide](https://www.superwao.cn/en/apps/wowomanga/guides/nas-smb-webdav-opds)
- [Komga, Kavita, Calibre-Web &amp; OpenList Client Setup](https://www.superwao.cn/en/apps/wowomanga/guides/komga-kavita-openlist-opds-comic-client)
- [Cross-Platform iOS &amp; Android Sync via `.wowo-sync`](https://www.superwao.cn/en/apps/wowomanga/guides/ios-android-cross-platform-manga-sync)
- [Opening 7Z, Encrypted RAR &amp; Fixing Garbled Filenames](https://www.superwao.cn/en/apps/wowomanga/guides/rar-cbr-7z-password-garbled-filename-fix)
- [Browse All 20 Bilingual Guides](https://www.superwao.cn/en/apps/wowomanga/guides)
