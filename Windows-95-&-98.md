# 💾 Windows 95 & 98 Archive
*Focus: 16/32-bit Hybrid Architecture & DOS Compatibility*

This section of the EiJack Lab archive documents the stability challenges and hardware evolution of the consumer Windows line (1995–2000).

### 🔍 Core Technical Themes
* **VMM32.VXD:** Managing Virtual Device Drivers and memory protection.
* **Registry Evolution:** The transition from `.ini` files to `SYSTEM.DAT` and `USER.DAT`.
* **Plug and Play (PnP):** Troubleshooting IRQ steering and I/O conflicts (e.g., [[KB130511]]).

### 🛠️ Common Troubleshooting Areas
| Component | Key Issue | Legacy Solution |
| :--- | :--- | :--- |
| **Memory** | General Protection Faults (GPF) | `Stacker` or `HIMEM.SYS` tuning |
| **Graphics** | DirectX 1.0 - 6.1 Compatibility | Manual `.vxd` replacement |
| **Startup** | "Himem.sys is missing" | `IO.SYS` and `MSDOS.SYS` editing |



---
### 📚 Featured 9x Articles
* [[KB130510]]: Windows 95 Setup Errors
* [[KB130511]]: Sound Blaster MIDI Conflicts