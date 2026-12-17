---

🌐  [English](assets/readme-es.md) | Español

---


# Hola, soy Miguel Cerrato 👋

**Ingeniero de Software · C#/.NET y Avalonia UI · Utilidades de sistema para Linux**

[![Paquetes en AUR](https://img.shields.io/badge/AUR-5%20paquetes-1793d1?logo=archlinux&logoColor=white)](https://aur.archlinux.org/packages?O=0&SeB=m&K=cerratonix&outdated=&SB=m&SO=d&PP=50&submit=Go) <!-- LATEST_RELEASE_START --> [![Última versión](https://img.shields.io/github/v/release/mijocecr/clean-util?label=%C3%BAltima%20versi%C3%B3n)](https://github.com/mijocecr/clean-util/releases/latest) <!-- LATEST_RELEASE_END --> [![GitHub](https://img.shields.io/badge/GitHub-mijocecr-181717?logo=github&logoColor=white)](https://github.com/mijocecr)

Desarrollo aplicaciones multiplataforma de escritorio, móviles y web, además de utilidades de sistema limpias y centradas en el usuario para Linux. Mi filosofía de ingeniería se enfoca en la simplicidad, la longevidad del hardware y en convertir subsistemas complejos de línea de comandos en herramientas intuitivas, fiables y autocontenidas.

---

### 🛠️ Stack Tecnológico y Ecosistema

* **Lenguajes y Frameworks:** C# (.NET 8 / .NET 10), Avalonia UI, Java, Python, APIs REST
* **Plataformas:** Linux (Arch / Wayland), Escritorio, Android, WebAssembly (WASM)
* **Infraestructura y DevOps:** Docker, Cloudflare Workers & Tunnels, Tailscale, QEMU/KVM, SMB / iSCSI / `mdadm`

---

### 🐧 La Suite de Administración de Linux `-Util`

Utilidades de administración de sistemas de código abierto construidas con C# y Avalonia UI, con **paridad total entre GUI y CLI**, distribuidas a través de **Arch User Repository (AUR)**, **AppImages** portables y archivos tar autocontenidos.

| Proyecto | Qué hace | Versión | AUR |
| --- | --- | --- | --- |
| **[raid-util](https://github.com/mijocecr/raid-util)** | RAID por software con `mdadm`: arreglos, discos, SMART, reconstrucciones y recuperación de arreglos detenidos | [![release](https://img.shields.io/github/v/release/mijocecr/raid-util?label=&color=2ea44f)](https://github.com/mijocecr/raid-util/releases/latest) | [![AUR](https://img.shields.io/aur/version/raid-util-bin?label=&color=1793d1)](https://aur.archlinux.org/packages/raid-util-bin) |
| **[samba-util](https://github.com/mijocecr/samba-util)** | Recursos compartidos de Samba, usuarios, impresión, configuración y control de servicios | [![release](https://img.shields.io/github/v/release/mijocecr/samba-util?label=&color=2ea44f)](https://github.com/mijocecr/samba-util/releases/latest) | [![AUR](https://img.shields.io/aur/version/samba-util-bin?label=&color=1793d1)](https://aur.archlinux.org/packages/samba-util-bin) |
| **[iscsi-util](https://github.com/mijocecr/iscsi-util)** | Descubrimiento iSCSI, sesiones, LUNs, CHAP y montajes persistentes | [![release](https://img.shields.io/github/v/release/mijocecr/iscsi-util?label=&color=2ea44f)](https://github.com/mijocecr/iscsi-util/releases/latest) | [![AUR](https://img.shields.io/aur/version/iscsi-util-bin?label=&color=1793d1)](https://aur.archlinux.org/packages/iscsi-util-bin) |
| **[rdesk-util](https://github.com/mijocecr/rdesk-util)** | Escritorio remoto punto a punto (P2P) para Wayland a través de LAN o Tailscale | [![release](https://img.shields.io/github/v/release/mijocecr/rdesk-util?label=&color=2ea44f)](https://github.com/mijocecr/rdesk-util/releases/latest) | [![AUR](https://img.shields.io/aur/version/rdesk-util-bin?label=&color=1793d1)](https://aur.archlinux.org/packages/rdesk-util-bin) |
| **[clean-util](https://github.com/mijocecr/clean-util)** | Herramienta transparente de limpieza del sistema para Linux (GUI + CLI) | [![release](https://img.shields.io/github/v/release/mijocecr/clean-util?label=&color=2ea44f)](https://github.com/mijocecr/clean-util/releases/latest) | [![AUR](https://img.shields.io/aur/version/clean-util-bin?label=&color=1793d1)](https://aur.archlinux.org/packages/clean-util-bin) |

Inicio rápido en Arch Linux / Manjaro / EndeavourOS:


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

### 💡 Principios de Ingeniería

1. **Diseño Centrado en las Personas:** Los subsistemas complejos de Linux no deberían requerir memorizar *flags* (opciones) para la administración diaria.
2. **Hacer Una Cosa y Hacerla Bien:** Herramientas enfocadas y ligeras, sin sobrecarga (*bloat*) ni expansión innecesaria del alcance.
3. **Autoalojado y Abierto:** Priorizando estándares abiertos, conectividad punto a punto (P2P) y el control total del usuario sobre el software y el hardware.

---

### 💼 Software Empresarial y Multiplataforma

* **Monitux POS** — Ecosistema completo de Punto de Venta (`Monitux_POS_M` + `Monitux_POS_API`) desarrollado en C# y Avalonia UI, que funciona en Escritorio, Android y WebAssembly. El código fuente es privado/comercial; hay una demo en vivo disponible en **[monitux-pos.cerratonix.workers.dev](https://monitux-pos.cerratonix.workers.dev/)**.

---

### 📫 Contacto

* **GitHub:** [@mijocecr](https://github.com/mijocecr)
* **Mantenedor en AUR:** [cerratonix](https://aur.archlinux.org/packages?O=0&SeB=m&K=cerratonix&outdated=&SB=m&SO=d&PP=50&submit=Go)
* **Demo en vivo:** [Monitux POS](https://monitux-pos.cerratonix.workers.dev/)
