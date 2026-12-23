LIVE WALLPAPER MONITOR (WINDOWS VERSION)
<img width="1344" height="756" alt="image_a40462f7" src="https://github.com/user-attachments/assets/37b89088-1f9f-4d4b-8e36-4c5db6d50daf" />
A lightweight, standalone *live wallpaper* and system telemetry monitor (*CPU & RAM*) built and optimized specifically for Windows 10 and Windows 11.

Designed to run smoothly on low-spec hardware by halting UI rendering overhead when minimized to the *System Tray* and automatically pausing playback when playing games or running fullscreen applications.

*(Note: This application was built with the assistance of AI. If you encounter any issues or bugs, please report them to our development team via GitHub Issues.)*

---

## Key Features

* **Multi-Format Support:** Supports various video formats (`.mp4`, `.mkv`, `.webm`, `.avi`, `.mov`, `.m4v`) as well as interactive **HTML5** wallpapers (`.html`, `.htm`).
* **Auto-Pause Fullscreen:** Automatically detects when a game or application enters *fullscreen* mode, pausing the video decoder or freezing the HTML5 page to save CPU and GPU resources.
* **Ultra-Low Resource Usage (Zero UI Overhead):** When minimized to the *System Tray*, all interface timers and graph updates stop completely, keeping background resource consumption near zero.
* **Real-Time Telemetry:** Includes a live monitoring panel displaying CPU load, RAM usage (including WebEngine child processes), active threads, screen resolution, and monitor refresh rate.
* **Windows 10 & Windows 11 (24H2+) Compatible:** Uses native Win32 API (`Progman` / `WorkerW`) to embed wallpapers cleanly behind desktop icons without altering your original Windows wallpaper.
* **History & Startup Management:** Saves recent media history with automatic thumbnails, volume/mute controls, and an optional *Auto-Start* toggle on Windows boot.

---

## Installation

1. Go to the **[Releases](../../releases)** page on the right side of this repository.
2. Download the **`LiveWallpaperMonitor_Setup_v3.0.0.exe`** installer (or the latest available version).
3. Run the installer and follow the on-screen setup instructions—**no Python or additional dependencies required**.

> **Windows SmartScreen Notice:** Because this application is independently released without a paid code-signing certificate, Windows may display a *"Windows protected your PC"* warning. Click **More info** and then select **Run anyway** to proceed with the installation.

---

## Bug Reports & Feedback

Found a bug or have a feature request? Please report it on our **[GitHub Issues](../../issues)** page.

---



