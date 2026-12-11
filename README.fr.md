# ABSyncs UVD — Stockage Virtuel Unifié Multi-Disques (Windows & Linux)

🌐 **Langues :** [English](README.md) | **Français** | [العربية](README.ar.md)

**ABSyncs UVD** étend ABSyncs vers une architecture **multi-disques virtuels illimitée** pour serveurs et postes **Windows** et **Linux**, propulsée par le moteur de lecteur virtuel natif ABSyncs.

Montez simultanément plusieurs disques virtuels indépendants (`U:` / `/mnt/absyncs-work` en mode **Miroir**, `V:` / `/mnt/absyncs-media` en mode **Pool combiné**) sur vos stockages **Locaux**, **SMB**, **NFSv3**, **FTP et SFTP**, **WebDAV**, **S3**, **Google Drive**, **OneDrive** et **Dropbox** avec accélération **Turbo Copy**. FTP n'est pas chiffré ; utilisez-le uniquement sur un réseau de confiance.

---

## Fonctionnalités UVD

- **Disques Virtuels Multiples Simultanés :** Lettre Windows ou point de montage Linux dédié, nom de volume, base SQLite, mode Miroir ou Pool, et destinations indépendantes par disque.
- **10 Protocoles Cloud & NAS Unifiés :** Local, SMB, NFSv3, FTP et SFTP, WebDAV/WebDAVS (Nextcloud, ownCloud, Synology), S3 (AWS S3, R2, MinIO, Wasabi, B2), **Google Drive**, **OneDrive** et **Dropbox** (OAuth 2.0 navigateur & CLI `cloud-auth`).
- **Distribution Linux (`absyncs-uvd`) :** Archive `.tar.gz`, paquet `.deb` Debian/Ubuntu et service `systemd`.
- **Guide de configuration des destinations :** [ABSyncs UVD](docs/ABSyncs-UVD-Destination-Setup-Guide.md)
- **Essai Gratuit 14 Jours & Licence RSA-2048 :** Illimité pendant 14 jours, puis 1 disque virtuel & 2 destinations en mode gratuit jusqu'à activation `.abslic`.
- **Interface Multilingue :** Anglais, Français et Arabe (RTL inclus).

---

## Démarrage rapide

### Windows

Utilisez l’installateur pour installer l’application et son prérequis de lecteur virtuel : `ABSyncs-UVD-Setup-1.0.3.exe`.

Les exécutables portables sont aussi disponibles dans `windows/` : tableau de bord `absyncsuvd_ui.exe` et CLI `abs_cli.exe`.

### Linux (Debian / Ubuntu)

```bash
sudo dpkg -i ./absyncs-uvd_1.0.3_amd64.deb
absyncs-uvd init
absyncs-uvd doctor
```

Vous pouvez aussi extraire `absyncs-uvd-1.0.3-linux-amd64.tar.gz` et lancer son script `install.sh`. Linux fournit la CLI et le service ; le tableau de bord est réservé à Windows.

Guides : `docs/ABSyncs-UVD-CLI-Guide.md`, `docs/ABSyncs-UVD-Destination-Setup-Guide.md` et `docs/ABSyncs-User-Guide.md`.

---
## Tarifs & Contact

| Édition | Tarif USD | Tarif DZD | Inclus |
| :--- | :--- | :--- | :--- |
| **Starter (Gratuit)** | **0 $** | **0 DZD** | Essai illimité 14 jours puis 2 destinations gratuites |
| **Personal** *(V1, 1 PC)* | **19 $** *(+3,99 $/slot)* | **4 500 DZD** *(+1 000 DZD)* | 4 destinations (les 10 backends) |
| **Pro** *(V1, PC/An)* | **39 $ / an** | **9 500 DZD / an** | Destinations illimitées, Turbo Copy & blocs parallèles |
| **UVD** *(Poste/An)* | **79 $ / an** | **19 500 DZD / an** | **Disques virtuels illimités**, **Windows + Linux**, Google Drive, Dropbox, S3 & WebDAV |

- **Email :** `Walid.ouadfeul@gmail.com`
- **Téléphone :** `0541 12 05 39` (`+213 541 12 05 39`)
- **Site web :** [https://absyncs.xyz](https://absyncs.xyz)
- **Créateur :** ouadfeul walid — © 2026 ABSyncs Software



