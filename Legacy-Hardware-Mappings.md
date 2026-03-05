# 📟 Legacy Hardware Resource Mappings
*Project: Digital Archaeology / Resource Management*

In the era of ISA (Industry Standard Architecture), hardware resources were finite and static. This document provides the "Gold Standard" mapping for an IBM-compatible PC to ensure system stability and prevent hardware deadlocks.

---

### 🚦 Interrupt Requests (IRQ)
IRQs are the "priority lanes" the CPU uses to talk to hardware. Overlapping these without **PCI IRQ Steering** (see [[KB149177]]) will cause system hangs or "Blue Screen of Death" errors.

| IRQ | Standard Assignment | Lab Notes |
| :--- | :--- | :--- |
| **0** | System Timer | Reserved. System heartbeat. |
| **1** | Keyboard | Reserved. |
| **2** | Cascade to IRQ 9 | Bridge for the second Interrupt Controller. |
| **3** | **COM2 / COM4** | Standard for internal modems. |
| **4** | **COM1 / COM3** | Standard for the serial mouse. |
| **5** | **Sound Card / LPT2** | **Lab Standard** for Sound Blaster 16/AWE32. |
| **6** | Floppy Disk Controller | Reserved. |
| **7** | **LPT1** | Standard Parallel Port for printers. |
| **8** | Real-Time Clock | Reserved. |
| **9** | Redirection of IRQ 2 | Preferred for Network Cards (NIC). |
| **10** | Available | Preferred for SCSI or USB Controllers. |
| **11** | Available | Preferred for Video Cards (VGA). |
| **12** | **PS/2 Mouse** | Only if a PS/2 port is present. |
| **13** | Numeric Data Processor | Math Co-processor (FPU). |
| **14** | Primary IDE Controller | Hard Drive (Primary). |
| **15** | Secondary IDE Controller | CD-ROM Drive (Secondary). |



---

### 🌊 Direct Memory Access (DMA) Channels
DMA channels allow peripherals to transfer data directly to RAM without taxing the CPU.

* **DMA 0:** Available (Used for high-speed voice in late-era ISA cards).
* **DMA 1:** **Sound Card (8-bit)** — Required for SB16 compatibility.
* **DMA 2:** Floppy Disk Controller.
* **DMA 3:** **LPT1 (ECP Mode)** — Parallel port data transfer.
* **DMA 4:** Cascade to First DMA Controller (Reserved).
* **DMA 5:** **Sound Card (16-bit)** — Required for high-quality audio.
* **DMA 6:** Available.
* **DMA 7:** Available.

---

### 💻 Validation Logic (Python)
The **BotBuilder-js** uses the following Python logic during VM provisioning to ensure a requested configuration doesn't violate the physical limitations of the 80486 or Pentium architecture.

```python
class HardwareValidator:
    """Ensures legacy hardware resources do not conflict."""
    
    # These IRQs are hard-wired to system functions and cannot be reassigned.
    RESERVED_IRQS = [0, 1, 2, 6, 8, 13, 14]
    
    def __init__(self, current_config):
        # current_config is a list of dicts: {'device': str, 'irq': int}
        self.config = current_config 

    def validate_resources(self, new_device, requested_irq):
        # 1. Check against System Reserved IRQs
        if requested_irq in self.RESERVED_IRQS:
            return False, f"IRQ {requested_irq} is reserved by System BIOS."

        # 2. Check for existing overlaps in the current build
        for item in self.config:
            if item['irq'] == requested_irq:
                return False, f"Conflict: IRQ {requested_irq} already used by {item['device']}."

        return True, "Resource Available"

# Example Usage for EiJack Lab:
# validator = HardwareValidator([{'device': 'COM1', 'irq': 4}])
# status, msg = validator.validate_resources("SoundBlaster", 5)