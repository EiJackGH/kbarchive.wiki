# 🏢 Windows NT & 2000 Archive
*Focus: Pre-emptive Multitasking & Enterprise Stability*

Documentation for the "Professional" branch of the EiJack Lab. These systems represent the foundation of modern Windows 11/2026 kernel architecture.

### 🔍 Core Technical Themes
* **HAL (Hardware Abstraction Layer):** Ensuring kernel stability across different CPU architectures.
* **NTFS 3.0/3.1:** Journaling, permissions, and the birth of Active Directory.
* **NTVDM:** The NT Virtual DOS Machine (running legacy 16-bit apps in a protected bubble).



### 🏗️ Architecture Overview
Unlike the 9x line, NT 4.0 and 2000 removed direct hardware access for applications, moving driver interaction into the **Kernel Mode**.

| Feature | Windows NT 4.0 | Windows 2000 (NT 5.0) |
| :--- | :--- | :--- |
| **Kernel** | NT 4.0 Hybrid | NT 5.0 (First to include PnP) |
| **File System** | NTFS 1.2 | NTFS 3.0 |
| **Drivers** | Legacy NT Drivers | WDM (Windows Driver Model) |

---
### 📚 Featured NT Articles
* [KB244677](https://github.com/EiJackGH/kbarchive/wiki/KB244677): Windows 2000 Stop 0x1E Troubleshooting
* [KB155197](https://github.com/EiJackGH/kbarchive/wiki/KB155197): Configuring NT 4.0 Dual-Boot with Win95