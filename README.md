# 🧩 Fix MSVCP140.dll Missing Error – Full Auto-Fix Guide

This repository provides a full solution for fixing the common **MSVCP140.dll is missing** error in Windows. It includes an auto-repair PowerShell script and direct links to official Microsoft installers.

> ✅ **SEO Keywords**: MSVCP140.dll missing, fix MSVCP140.dll, Visual C++ Redistributable error, DLL not found Windows, MSVCP140.dll fix download

---

## ❓ What Is MSVCP140.dll?

`MSVCP140.dll` is part of the **Microsoft Visual C++ Redistributable** package. It is required by many popular apps and games:

- Steam games
- Adobe products
- Zoom, Discord
- Python tools and more

---

## ⚠️ Common Error Messages

```
The program can't start because MSVCP140.dll is missing from your computer.
Try reinstalling the program to fix this problem.
```

or

```
MSVCP140.dll not found
```

---

## 🛠️ How to Fix the Error

### ✅ Option 1: Use Our Auto-Fix Script

We provide a PowerShell script that:

- Checks if MSVCP140.dll is missing
- Downloads the official Visual C++ Redistributable (x64 and x86)
- Installs both versions silently
- Prompts you to reboot

🔽 [Download Fix-MSVCP140.ps1](https://github.com/bootdevice/YOUR_REPO/releases/latest/download/Fix-MSVCP140.ps1)

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force
.\Fix-MSVCP140.ps1
```

![Downloads](https://img.shields.io/github/downloads/bootdevice/YOUR_REPO/Fix-MSVCP140.ps1/total?label=script%20downloads)

---

### ✅ Option 2: Manually Install Visual C++ Redistributable

Download and install **both x64 and x86** versions:

- [vc_redist.x64.exe](https://github.com/bootdevice/YOUR_REPO/releases/latest/download/vc_redist.x64.exe)
- [vc_redist.x86.exe](https://github.com/bootdevice/YOUR_REPO/releases/latest/download/vc_redist.x86.exe)

> These are official Microsoft redistributables. We provide them here for convenience.

---

## 📦 Repository Contents

- `Fix-MSVCP140.ps1` – PowerShell script for automatic repair
- `vc_redist.x64.exe` – 64-bit installer
- `vc_redist.x86.exe` – 32-bit installer
- `README.md` – You're reading it!

---

## 💬 Feedback

If this fixed your issue, please ⭐ star this repo and share it to help others.

Found a bug or have suggestions? Open an [Issue](https://github.com/bootdevice/YOUR_REPO/issues).

---

## 📎 Tags

`#MSVCP140.dll` `#VisualCpp` `#DLLfix` `#WindowsError` `#MissingDLL` `#FixScript` `#Redistributable`
