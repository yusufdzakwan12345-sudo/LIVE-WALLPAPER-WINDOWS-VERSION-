<div align="center">

<img width="1344" height="756" alt="image_5fc59cdb" src="https://github.com/user-attachments/assets/eb655d01-e5f0-4f6b-a57b-f7476e76bcaf" />

# ✨ AuraDesk-FX

**Hardware-Accelerated Live Wallpaper, Telemetry & Transparent Taskbar Engine for Windows**

![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20(24H2%2B)-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Release](https://img.shields.io/badge/Version-v3.1.0-10B981?style=for-the-badge)
![Architecture](https://img.shields.io/badge/Architecture-x64%20Standalone-6366F1?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge)

[Key Features](#-key-features) • [Screenshots](#-screenshots) • [Taskbar Modes](#-transparent-taskbar-compatibility) • [Installation](#-installation) • [Feedback](#-bug-reports--feedback)

</div>

---

## 📖 Overview

**AuraDesk-FX** is a lightweight, standalone live wallpaper, transparent taskbar, and real-time system telemetry monitor (**CPU & RAM**) built and optimized specifically for **Windows 10** and **Windows 11**.

Designed to run smoothly even on low-spec hardware, AuraDesk-FX completely halts UI rendering overhead when minimized to the **System Tray** and automatically pauses video playback or freezes web rendering when playing games or running fullscreen applications.

> [!NOTE]
> This application was built with the assistance of AI. If you encounter any issues or bugs, please report them via **GitHub Issues**.

---

## 📸 Screenshots

<div align="center">
  <img width="1344" height="756" alt="image_963a8baf" src="https://github.com/user-attachments/assets/1299eec4-41ff-44bd-8497-af8bc6a47731" />
  <p><i>OLED Dark UI Control Panel with Live CPU/RAM Telemetry & Quick History</i></p>
</div>

<br/>

<div align="center">
  <img width="1365" height="766" alt="Screenshot 2026-12-24 115205" src="https://github.com/user-attachments/assets/af237ef4-93df-48fa-85ce-058d1bbac70a" />
  <p><i>Live Wallpaper running seamlessly behind desktop icons with Transparent Taskbar enabled</i></p>
</div>

---

## ⚡ Key Features

### 🎬 Wallpaper Engine
* **Multi-Format Support:** Plays standard video formats (`.mp4`, `.mkv`, `.webm`, `.avi`, `.mov`, `.m4v`) as well as interactive HTML5 wallpapers (`.html`, `.htm`).
* **Smart Auto-Pause Fullscreen:** Automatically detects when a game or application enters fullscreen mode—pausing the video decoder or actively freezing the HTML5 page lifecycle (`LifecycleState.Frozen`) to save CPU and GPU resources.
* **Native Desktop Integration:** Uses native Win32 API (`Progman` / `WorkerW`) to embed wallpapers cleanly behind desktop icons without altering your original static Windows wallpaper.

### 📊 Telemetry & Performance
* **Ultra-Low Resource Usage (`0%` UI Overhead):** When minimized to the System Tray, all interface timers, seekbars, and sparkline graph updates stop completely, keeping background resource consumption near zero.
* **Real-Time Telemetry:** Features an **OLED Dark UI** monitoring panel displaying live CPU load, RAM usage (including `QtWebEngine` child processes), active threads, screen resolution, and monitor refresh rate.
* **Quick History & Startup Management:** Saves up to **12 recent media items** with locally cached thumbnails, logarithmic volume/mute controls, and an optional **Run at Windows startup** toggle.

### 🧪 Transparent Taskbar Compatibility
Event-driven taskbar transparency using lightweight **WinEvent Hooks** with **zero polling overhead**.

| Operating System | Supported Effects | Implementation |
| :--- | :--- | :--- |
| **Windows 10** | `Clear`, `Blur`, `Acrylic` | Native Composition Attribute + WinEvent Hooks |
| **Windows 11 (incl. 24H2+)** | `Clear` | XAML Taskbar Hook + WinEvent Hooks |

---

## 📥 Installation

1. Go to the [**Releases**](../../releases) page on the right side of this repository.
2. Download the latest `.exe` setup installer (e.g., `LiveWallpaperMonitor_Setup_v3.1.0.exe`).
3. Run the installer and follow the on-screen setup instructions—**no Python or additional dependencies required**.

> [!WARNING]
> **Windows SmartScreen Notice:** Because this application is independently released without a paid code-signing certificate, Windows may display a *"Windows protected your PC"* warning. Click **More info** and then select **Run anyway** to proceed with the installation.

---

## 🐛 Bug Reports & Feedback

Found a bug, visual glitch on a specific Windows build, or have a feature request? 

* Open a new ticket on our [**GitHub Issues**](../../issues) page.
* Include your **Windows Version** (e.g., Windows 11 24H2) and media format used when reporting issues.

---

<div align="center">
  <sub>Built with  by the <b>AuraDesk-FX Development Team</b></sub>
</div>
