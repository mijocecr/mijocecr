# Hi there, I'm Miguel Cerrato 👋

**Software Engineer · C#/.NET & Avalonia UI · Linux system utilities**

[![AUR packages](https://img.shields.io/badge/AUR-4%20packages-1793d1?logo=archlinux&logoColor=white)](https://aur.archlinux.org/packages?K=cerratonix)
[![Latest release](https://img.shields.io/github/v/release/mijocecr/raid-util?label=latest%20release)](https://github.com/mijocecr/raid-util/releases/latest)
[![GitHub](https://img.shields.io/badge/GitHub-mijocecr-181717?logo=github&logoColor=white)](https://github.com/mijocecr)

I build cross-platform desktop, mobile and web applications, and clean,
human-centric Linux system utilities. My engineering philosophy focuses on
simplicity, hardware longevity, and turning complex command-line subsystems
into intuitive, reliable, self-contained tools.

---

### 🛠️ Tech Stack & Ecosystem

* **Languages & Frameworks:** C# (.NET 8 / .NET 10), Avalonia UI, Java, Python, REST APIs
* **Platforms:** Linux (Arch / Wayland), Desktop, Android, WebAssembly (WASM)
* **Infrastructure & DevOps:** Docker, Cloudflare Workers & Tunnels, Tailscale, QEMU/KVM, SMB / iSCSI / `mdadm`

---

### 🐧 The `-Util` Linux Administration Suite

Open-source system administration utilities built with C# and Avalonia UI, with
full **GUI and CLI parity**, distributed through the **Arch User Repository
(AUR)**, portable **AppImages** and self-contained tarballs.

| Project | What it does | Release | AUR |
|---|---|---|---|
| **[raid-util](https://github.com/mijocecr/raid-util)** | `mdadm` software RAID: arrays, disks, SMART, rebuilds and stopped-array recovery | [![release](https://img.shields.io/github/v/release/mijocecr/raid-util?label=&color=2ea44f)](https://github.com/mijocecr/raid-util/releases/latest) | [![AUR](https://img.shields.io/aur/version/raid-util-bin?label=&color=1793d1)](https://aur.archlinux.org/packages/raid-util-bin) |
| **[samba-util](https://github.com/mijocecr/samba-util)** | Samba shares, users, printing, configuration and service control | [![release](https://img.shields.io/github/v/release/mijocecr/samba-util?label=&color=2ea44f)](https://github.com/mijocecr/samba-util/releases/latest) | [![AUR](https://img.shields.io/aur/version/samba-util-bin?label=&color=1793d1)](https://aur.archlinux.org/packages/samba-util-bin) |
| **[iscsi-util](https://github.com/mijocecr/iscsi-util)** | iSCSI discovery, sessions, LUNs, CHAP and persistent mounts | [![release](https://img.shields.io/github/v/release/mijocecr/iscsi-util?label=&color=2ea44f)](https://github.com/mijocecr/iscsi-util/releases/latest) | [![AUR](https://img.shields.io/aur/version/iscsi-util-bin?label=&color=1793d1)](https://aur.archlinux.org/packages/iscsi-util-bin) |
| **[rdesk-util](https://github.com/mijocecr/rdesk-util)** | Peer-to-peer remote desktop for Wayland over LAN or Tailscale | [![release](https://img.shields.io/github/v/release/mijocecr/rdesk-util?label=&color=2ea44f)](https://github.com/mijocecr/rdesk-util/releases/latest) | [![AUR](https://img.shields.io/aur/version/rdesk-util-bin?label=&color=1793d1)](https://aur.archlinux.org/packages/rdesk-util-bin) |

Quick start on Arch Linux / Manjaro / EndeavourOS:

```bash
yay -S raid-util-bin samba-util-bin iscsi-util-bin rdesk-util-bin
```

<p align="center">
  <img src="https://github.com/user-attachments/assets/3834b865-ced6-4ed6-9feb-86e8ddcae1b2" width="420" alt="RDESK-Util">
  <img src="https://github.com/user-attachments/assets/a0f5a833-50f7-4513-809e-3d9479365e68" width="420" alt="RAID-Util">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/1063975b-6f3b-4d2a-81a3-a7ae1c4e7e8f" width="420" alt="SAMBA-Util">
  <img src="https://github.com/user-attachments/assets/dcf7d566-321e-429f-bfa3-91dcaf2e9297" width="420" alt="iSCSI-Util">
</p>

---

### 💼 Business & Multiplatform Software

* **Monitux POS** — Full-featured Point of Sale ecosystem (`Monitux_POS_M` +
  `Monitux_POS_API`) engineered in C# and Avalonia UI, running across Desktop,
  Android and WebAssembly. The source is private/commercial; a live demo is
  available at **[monitux-pos.cerratonix.workers.dev](https://monitux-pos.cerratonix.workers.dev/)**.

---

### 💡 Engineering Principles

1. **Human-Centric Design:** Complex Linux subsystems shouldn't require memorizing flags for everyday administration.
2. **Do One Thing Well:** Focused, lightweight tools without bloat or unnecessary scope creep.
3. **Self-Hosted & Open:** Favoring open standards, peer-to-peer connectivity, and full user control over software and hardware.

---

### 📫 Connect

* **GitHub:** [@mijocecr](https://github.com/mijocecr)
* **AUR Maintainer:** [cerratonix](https://aur.archlinux.org/packages?K=cerratonix)
* **Live demo:** [Monitux POS](https://monitux-pos.cerratonix.workers.dev/)
