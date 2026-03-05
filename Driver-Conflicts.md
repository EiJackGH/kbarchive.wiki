# 🔌 Hardware Conflicts & Resource Management
*Focus: IRQ Steering, I/O Addressing, and DMA Channels*

In the legacy environments of the EiJack Lab, hardware stability is governed by the successful allocation of limited system resources. This page documents the standard mappings and common "Address Space" collisions.

---

### 🚦 The Resource Trinity
Every legacy ISA or PCI device requires a combination of these three resources to communicate with the CPU:

1. **IRQ (Interrupt Request):** A signal line used to get the CPU's attention.
2. **I/O Address:** A specific hex memory range used for data exchange.
3. **DMA (Direct Memory Access):** A channel for high-speed data transfer bypassing the CPU.



---

### 📊 Standard IRQ Map (0-15)
Most conflicts occur because two devices (e.g., a Sound Blaster and a Network Card) attempt to claim the same IRQ.

| IRQ | Default Assignment | Common Conflict / Alternative |
| :--- | :--- | :--- |
| **0** | System Timer | (System Reserved) |
| **1** | Keyboard | (System Reserved) |
| **3** | COM2 / COM4 | Legacy Modems |
| **4** | COM1 / COM3 | Serial Mouse |
| **5** | **LPT2 / Sound Card** | **Primary conflict point for SB16** |
| **7** | LPT1 (Printer) | Often shared with Sound Cards |
| **9** | Video / MPU-401 | MIDI interfaces |
| **14** | Primary IDE | Hard Drive Controllers |
| **15** | Secondary IDE | CD-ROM Controllers |

---

### 🔍 Common I/O Address Collisions
I/O addresses are expressed in Hexadecimal. Overlapping ranges will cause a system "Hang" or "Blue Screen."

* **0x220 - 0x22F:** Standard Sound Blaster Pro / 16 Base Address.
* **0x300 - 0x31F:** Common NE2000 Ethernet Card address.
* **0x330 - 0x331:** **MPU-401 MIDI Interface** (Conflict target in [[KB130511]]).
* **0x3F8 - 0x3FF:** COM1 Serial Port.



---

### 🛠️ Troubleshooting Strategy (The Lab Method)
When a device shows a yellow "!" in the Windows 95 Device Manager:

1. **Check IRQ Steering:** Ensure the "PCI Bus IRQ Steering" is enabled in System Properties to allow shared interrupts on the PCI bus.
2. **BIOS Reservation:** In the CMOS Setup, set specific IRQs to "Legacy ISA" if the card does not support Plug and Play.
3. **The "Safe Mode" Cleanse:** Boot into Safe Mode, remove all duplicate Ghost Devices from the Device Manager, and reboot to let Windows re-enumerate the bus.

---

### 📚 Featured Articles
* [[KB130511]]: Conflict Between Sound Blaster and Built-in MIDI.
* [[KB133240]]: Troubleshooting Device Conflicts with Device Manager.
* [[KB149177]]: Description of PCI Bus IRQ Steering.

---
*Archived by EiJack Lab | Project: Digital Archaeology v5.3*
*Status: Hardware Abstraction Layer [Verified]*