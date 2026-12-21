# NAS, Self-Hosted OPDS & Cloud Compatibility / NAS 与云盘兼容清单

| Category | Supported Services | Access Mode | Notes |
| --- | --- | --- | --- |
| **Home NAS (SMB v2/v3)** | Synology DSM, fnOS (飞牛), UGREEN, ZSpace, QNAP, Unraid, Windows/macOS shares | On-demand page streaming + full download | Optional write permission enables `.wowo-sync` cross-OS sync |
| **WebDAV** | Synology WebDAV, Nextcloud, OpenList (AList), 123Pan, PikPak, InfiniCLOUD | Built-in presets + HTTP 302 redirect streaming | Recommended for HTTPS remote access (never expose SMB port 445 publicly) |
| **OPDS / OPDS-PSE** | **Komga**, **Kavita**, **Calibre-Web**, **LANraragi** | Read-only catalog + Page Streaming Extension (PSE) | Works out of the box with the 1 free cloud connection slot |
| **Native Cloud Drives** | Apple iCloud Drive (iOS), OneDrive, Dropbox, Aliyun Drive, Baidu Netdisk | Direct OAuth / OS integration | Credentials remain strictly inside OS secure storage |

Setup guides:
- [SMB / WebDAV / OPDS / OpenList Guide](https://www.superwao.cn/en/apps/wowomanga/guides/nas-smb-webdav-opds)
- [Komga / Kavita / Calibre-Web / OpenList Setup](https://www.superwao.cn/en/apps/wowomanga/guides/komga-kavita-openlist-opds-comic-client)
- [飞牛 fnOS / 群晖 / 绿联 NAS 漫画库搭建教程](https://www.superwao.cn/apps/wowomanga/guides/fnos-synology-ugreen-nas-manga-setup)
