# ABSyncs UVD — Multi-Disk Unified Virtual Storage (Windows & Linux)

🌐 **Languages:** **English** | [Français](README.fr.md) | [العربية](README.ar.md)

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20%7C%20Linux-blue)](#quick-start)
[![Runtime](https://img.shields.io/badge/.NET-10.0-purple)](#quick-start)
[![Website](https://img.shields.io/badge/Website-absyncs.xyz-10b981)](https://absyncs.xyz)

**ABSyncs UVD** delivers an **unlimited multi-virtual-disk engine** for both **Windows** and **Linux** workstations and servers, driven by ABSyncs' proprietary native virtual drive technology.

Mount multiple isolated virtual drives simultaneously (for example `U:` / `/mnt/absyncs-work` in **Mirror Sync** mode alongside `V:` / `/mnt/absyncs-media` in **Combined Pool** mode), backed by local SSDs/HDDs, **SMB**, **NFSv3**, **FTP**, **SFTP**, **WebDAV**, **S3**, **Google Drive**, **OneDrive**, and **Dropbox** with **Turbo Copy** acceleration and RSA-2048 licensing.

---

## ABSyncs UVD Capabilities

- **Unlimited Simultaneous Virtual Disks:** Configure as many independent virtual drives as needed, each with its own Windows drive letter (`D:`–`Z:`) or Linux mount path (`/mnt/absyncs-*`), custom volume label, SQLite catalog, sync/pool mode, Turbo Copy pipeline, and destination list.
- **10 Unified Backends (NAS + Cloud):** Combine **Local Folders**, **SMB Shares**, **NFSv3**, **FTP**, **SFTP**, **WebDAV / WebDAVS** (Nextcloud, ownCloud, Synology, Hetzner), **S3** (AWS S3, Cloudflare R2, MinIO, Wasabi, Backblaze B2), **Google Drive**, **OneDrive**, and **Dropbox** (built-in OAuth 2.0 browser sign-in & headless CLI `cloud-auth`). FTP sends credentials and data without encryption; use it only on trusted networks.
- **Windows & Linux CLI (`absyncs-uvd`):** Includes the Windows multi-disk tray dashboard + cross-platform CLI + `.tar.gz`, Debian/Ubuntu `.deb`, and `systemd` service (`absyncs-uvd.service`). See the [CLI Guide](ABSyncs-UVD-CLI-Guide.md).
- **Destination setup:** See the [UVD Destination Setup Guide](docs/ABSyncs-UVD-Destination-Setup-Guide.md) for Local, SMB, NFS, FTP, SFTP, WebDAV, S3, Google Drive, OneDrive, and Dropbox.
- **Compatible Licensing & 14-Day Free Trial:** Uses RSA-2048 `.absreq` -> `.abslic` / `ABS1.` activation.
  - **14-Day Trial:** Unlimited virtual disks and destinations.
  - **Free Tier After Trial:** Up to **1 virtual disk** and **2 destinations** until activated.
- **Multilingual UI:** English, Français, and العربية (with RTL layout support on Windows).

---

## Quick Start

### Windows

Use the installer for the complete setup, including the virtual-drive prerequisite: `ABSyncs-UVD-Setup-1.0.3.exe`.

The portable binaries are also included under `windows/`:

- Dashboard: `windows/absyncsuvd_ui.exe`
- CLI: `windows/abs_cli.exe`

### Linux (Debian / Ubuntu)

Install the Debian package from this folder:

```bash
sudo dpkg -i ./absyncs-uvd_1.0.3_amd64.deb
absyncs-uvd init
absyncs-uvd doctor
```

Or unpack `absyncs-uvd-1.0.3-linux-amd64.tar.gz` and use its `install.sh`. Linux is CLI/service only; the Windows dashboard is Windows-only.

See `docs/ABSyncs-UVD-CLI-Guide.md`, `docs/ABSyncs-UVD-Destination-Setup-Guide.md`, and `docs/ABSyncs-User-Guide.md` for setup details.

---

## Pricing & Support

| Edition | USD Price | DZD Price | Highlights |
| :--- | :--- | :--- | :--- |
| **Starter (Free)** | **$0** | **0 DZD** | 14-day unlimited trial, then 2 destinations free (1 virtual disk) |
| **Personal** *(V1, 1 PC)* | **$19** *(+$3.99 extra dest)* | **4,500 DZD** *(+1,000 DZD)* | 4 base destinations (all 10 backends incl. Google Drive, Dropbox, S3, WebDAV) |
| **Pro** *(V1, Per PC/Year)* | **$39 / year** | **9,500 DZD / year** | Unlimited destinations, Turbo Copy & Parallel Chunks |
| **UVD** *(Per Machine/Year)* | **$79 / year** | **19,500 DZD / year** | **Unlimited Virtual Disks**, **Windows + Linux Edition**, Mirror & Pool, all 10 backends |

- **Email:** `Walid.ouadfeul@gmail.com`
- **Phone (Algeria):** `0541 12 05 39` (`+213 541 12 05 39`)
- **Website:** [https://absyncs.xyz](https://absyncs.xyz)
- **Author:** ouadfeul walid — Copyright © 2026 ABSyncs Software



