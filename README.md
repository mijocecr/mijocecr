---

🌐  English | [Español](assets/readme-es.md)

---

# Hi there, I'm Miguel Cerrato 👋


**Software Engineer · C#/.NET & Avalonia UI · Linux system utilities**

[![AUR packages](https://img.shields.io/badge/AUR-5%20packages-1793d1?logo=archlinux&logoColor=white)](https://aur.archlinux.org/packages?O=0&SeB=m&K=cerratonix&outdated=&SB=m&SO=d&PP=50&submit=Go) <!-- LATEST_RELEASE_START -->
[![Latest samba-util](https://img.shields.io/github/v/release/mijocecr/samba-util?display_name=tag&label=latest%20samba-util&color=2ea44f)](https://github.com/mijocecr/samba-util/releases/latest)
[![Latest raid-util](https://img.shields.io/github/v/release/mijocecr/raid-util?display_name=tag&label=latest%20raid-util&color=2ea44f)](https://github.com/mijocecr/raid-util/releases/latest)
[![Latest iscsi-util](https://img.shields.io/github/v/release/mijocecr/iscsi-util?display_name=tag&label=latest%20iscsi-util&color=2ea44f)](https://github.com/mijocecr/iscsi-util/releases/latest)
[![Latest rdesk-util](https://img.shields.io/github/v/release/mijocecr/rdesk-util?display_name=tag&label=latest%20rdesk-util&color=2ea44f)](https://github.com/mijocecr/rdesk-util/releases/latest)
[![Latest clean-util](https://img.shields.io/github/v/release/mijocecr/clean-util?display_name=tag&label=latest%20clean-util&color=2ea44f)](https://github.com/mijocecr/clean-util/releases/latest)
<!-- LATEST_RELEASE_END --> [![GitHub](https://img.shields.io/badge/GitHub-mijocecr-181717?logo=github&logoColor=white)](https://github.com/mijocecr)

I build cross-platform desktop, mobile, and web applications, along with clean, human-centric Linux system utilities. My engineering philosophy focuses on simplicity, hardware longevity, and turning complex command-line subsystems into intuitive, reliable, self-contained tools.

---

### 🛠️ Tech Stack & Ecosystem

* **Languages & Frameworks:** C# (.NET 8 / .NET 10), Avalonia UI, Java, Python, REST APIs
* **Platforms:** Linux (Arch / Wayland), Desktop, Android, WebAssembly (WASM)
* **Infrastructure & DevOps:** Docker, Cloudflare Workers & Tunnels, Tailscale, QEMU/KVM, SMB / iSCSI / `mdadm`

---

### 🐧 The `-Util` Linux Administration Suite

Open-source system administration utilities built with C# and Avalonia UI, with full **GUI and CLI parity**, distributed through the **Arch User Repository (AUR)**, portable **AppImages**, and self-contained tarballs.

| Project | What it does | Release | AUR |
| --- | --- | --- | --- |
| **[raid-util](https://github.com/mijocecr/raid-util)** | `mdadm` software RAID: arrays, disks, SMART, rebuilds, and stopped-array recovery | [![release](https://img.shields.io/github/v/release/mijocecr/raid-util?label=&color=2ea44f)](https://github.com/mijocecr/raid-util/releases/latest) | [![AUR](https://img.shields.io/aur/version/raid-util-bin?label=&color=1793d1)](https://aur.archlinux.org/packages/raid-util-bin) |
| **[samba-util](https://github.com/mijocecr/samba-util)** | Samba shares, users, printing, configuration, and service control | [![release](https://img.shields.io/github/v/release/mijocecr/samba-util?label=&color=2ea44f)](https://github.com/mijocecr/samba-util/releases/latest) | [![AUR](https://img.shields.io/aur/version/samba-util-bin?label=&color=1793d1)](https://aur.archlinux.org/packages/samba-util-bin) |
| **[iscsi-util](https://github.com/mijocecr/iscsi-util)** | iSCSI discovery, sessions, LUNs, CHAP, and persistent mounts | [![release](https://img.shields.io/github/v/release/mijocecr/iscsi-util?label=&color=2ea44f)](https://github.com/mijocecr/iscsi-util/releases/latest) | [![AUR](https://img.shields.io/aur/version/iscsi-util-bin?label=&color=1793d1)](https://aur.archlinux.org/packages/iscsi-util-bin) |
| **[rdesk-util](https://github.com/mijocecr/rdesk-util)** | Peer-to-peer remote desktop for Wayland over LAN or Tailscale | [![release](https://img.shields.io/github/v/release/mijocecr/rdesk-util?label=&color=2ea44f)](https://github.com/mijocecr/rdesk-util/releases/latest) | [![AUR](https://img.shields.io/aur/version/rdesk-util-bin?label=&color=1793d1)](https://aur.archlinux.org/packages/rdesk-util-bin) |
| **[clean-util](https://github.com/mijocecr/clean-util)** | Transparent GUI + CLI system cleanup tool for Linux | [![release](https://img.shields.io/github/v/release/mijocecr/clean-util?label=&color=2ea44f)](https://github.com/mijocecr/clean-util/releases/latest) | [![AUR](https://img.shields.io/aur/version/clean-util-bin?label=&color=1793d1)](https://aur.archlinux.org/packages/clean-util-bin) |

Quick start on Arch Linux / Manjaro / EndeavourOS:

```bash
yay -S raid-util-bin
yay -S samba-util-bin
yay -S iscsi-util-bin
yay -S rdesk-util-bin
yay -S clean-util-bin
```
<p align="center"> <img src="assets/rdesk-util.png" width="760" alt="rdesk-util"> </p>

<p align="center"> <img src="assets/samba-util.gif" width="240" alt="samba-util"> <img src="assets/raid-util.gif" width="240" alt="raid-util"> <img src="assets/iscsi-util.gif" width="240" alt="iscsi-util"> </p>


<p align="center"> <img src="assets/clean-util.png" width="760" alt="clean-util"> </p>

---

### 💡 Engineering Principles

1. **Human-Centric Design:** Complex Linux subsystems shouldn't require memorizing flags for everyday administration.
2. **Do One Thing Well:** Focused, lightweight tools without bloat or unnecessary scope creep.
3. **Self-Hosted & Open:** Favoring open standards, peer-to-peer connectivity, and full user control over software and hardware.

---

### 💼 Business & Multiplatform Software

* **Monitux POS** — Full-featured Point of Sale ecosystem (`Monitux_POS_M` + `Monitux_POS_API`) engineered in C# and Avalonia UI, running across Desktop, Android, and WebAssembly. The source is private/commercial; a live demo is available at **[monitux-pos.cerratonix.workers.dev](https://monitux-pos.cerratonix.workers.dev/)**.

---

### 📫 Connect

* **GitHub:** [@mijocecr](https://github.com/mijocecr)
* **AUR Maintainer:** [cerratonix](https://aur.archlinux.org/packages?O=0&SeB=m&K=cerratonix&outdated=&SB=m&SO=d&PP=50&submit=Go)
* **Live demo:** [Monitux POS](https://monitux-pos.cerratonix.workers.dev/)
