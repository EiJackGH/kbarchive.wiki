# ⚡ Visual Basic & Legacy Development
*Focus: Rapid Application Development (RAD), COM, and the ActiveX Era*

This section documents the history, runtimes, and "Digital Archaeology" of the Visual Basic family (VB 1.0 - 6.0), the precursor to the modern VBA automation used in the EiJack Lab.

---

### 🏛️ The "Thunder" Runtime Evolution
Visual Basic relies on a Virtual Machine library (Runtime) to execute P-Code or Native code. Managing these DLLs is critical for legacy software preservation.

| Version | Codename | Primary Runtime | Architecture |
| :--- | :--- | :--- | :--- |
| **VB 1.0** | Thunder | `VBRUN100.DLL` | 16-bit |
| **VB 3.0** | - | `VBRUN300.DLL` | 16-bit (Standard) |
| **VB 4.0** | - | `VB40032.DLL` | 16/32-bit Hybrid |
| **VB 6.0** | - | `MSVBVM60.DLL` | 32-bit (Native) |



---

### 🔬 Core Architecture: COM & ActiveX
The "Secret Sauce" of Visual Basic was **COM (Component Object Model)**. Understanding how components interact is vital for "Saying YES" to stability.

#### 1. The Registry Lifecycle
Every ActiveX control (`.ocx`) or DLL must be registered in the Windows Registry before use. 
* **Command:** `regsvr32.exe <filename>.ocx`
* **Common Error:** `Runtime Error 429: Component cannot create object` (Usually means the DLL is not registered or a dependency is missing).

#### 2. ByVal vs. ByRef
Visual Basic defaults to `ByRef`. When interfacing with the Windows API (written in C), passing a variable `ByRef` instead of `ByVal` often results in a memory access violation or a "General Protection Fault."

#### 3. Threading Models
Classic VB is **Single-Threaded Apartment (STA)**. Attempting to force multi-threading in VB6 without specialized hacks often leads to instability in the `MSVBVM60.DLL` stack.



---

### 🛠️ Common Troubleshooting (Archaeology)
* **ActiveX Licensing:** Use `VB6Cli.exe` to fix "License information not found" errors when the IDE is moved to a new machine.
* **Binary Compatibility:** When building DLLs, always set "Binary Compatibility" to prevent breaking the GUID link between the component and its callers.
* **The "Nothing" Keyword:** Unlike modern C++, COM objects must be manually set to `Nothing` to ensure the reference counter reaches zero and memory is released.

---

### 📚 Featured Articles
* [[KB194751]]: Fix for ActiveX Licensing issues.
* [[KB184687]]: Differences between Lightweight and Heavyweight controls.
* [[KB241896]]: Handling Threading in ActiveX Components.

---
*Archived by EiJack Lab | Project: Digital Archaeology v5.3*
*Status: [1e74e16d9b4379f9] GPT-5.3 Patch Verified*