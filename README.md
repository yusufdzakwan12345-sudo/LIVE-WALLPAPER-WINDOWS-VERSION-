
✨ 𝐀𝐮𝐫𝐚𝐃𝐞𝐬𝐤-𝐅𝐗

<img width="1344" height="756" alt="image_5fc59cdb" src="https://github.com/user-attachments/assets/eb655d01-e5f0-4f6b-a57b-f7476e76bcaf" />


Hardware-Accelerated Live Wallpaper, Telemetry & Transparent Taskbar Engine for Windows
A lightweight, standalone live wallpaper, transparent taskbar, and real-time system telemetry monitor (CPU & RAM) built and optimized specifically for Windows 10 and Windows 11.
Designed to run smoothly even on low-spec hardware by completely halting UI rendering overhead when minimized to the System Tray and automatically pausing playback or freezing web rendering when playing games or running fullscreen applications.
(Note: This application was built with the assistance of AI. If you encounter any issues or bugs, please report them via GitHub Issues.)


<img width="1344" height="756" alt="image_963a8baf" src="https://github.com/user-attachments/assets/1299eec4-41ff-44bd-8497-af8bc6a47731" />


⚡ Key Features

• Multi-Format Support: Supports standard video formats (.mp4, .mkv, .webm, .avi, .mov, .m4v) as well as interactive HTML5 wallpapers (.html, .htm).
• Smart Auto-Pause Fullscreen: Automatically detects when a game or application enters fullscreen mode—pausing the video decoder or actively freezing the HTML5 page lifecycle (LifecycleState.Frozen) to save CPU and GPU resources.
• Ultra-Low Resource Usage (0% UI Overhead): When minimized to the System Tray, all interface timers, seekbars, and sparkline graph updates stop completely, keeping background resource consumption near zero.
• Real-Time Telemetry: Features an OLED Dark UI monitoring panel displaying live CPU load, RAM usage (including QtWebEngine child processes), active threads, screen resolution, and monitor refresh rate.

<img width="1365" height="766" alt="Screenshot 2026-12-24 115205" src="https://github.com/user-attachments/assets/af237ef4-93df-48fa-85ce-058d1bbac70a" />



• 🧪 Experimental Transparent Taskbar: Event-driven taskbar transparency (Clear, Blur, and Acrylic on Windows 10; Clear on Windows 11 XAML taskbars) using lightweight WinEvent Hooks with zero polling overhead.
• Windows 10 & Windows 11 (24H2+) Compatible: Uses native Win32 API (Progman / WorkerW) to embed wallpapers cleanly behind desktop icons without altering your original static Windows wallpaper.
• Quick History & Startup Management: Saves up to 12 recent media items with locally cached thumbnails, logarithmic volume/mute controls, and an optional Run at Windows startup toggle.

📥 Installation

1. Go to the Releases page on the right side of this repository.
2. Download the latest .exe setup installer (e.g., LiveWallpaperMonitor_Setup_v3.1.0.exe).
3. Run the installer and follow the on-screen setup instructions—no Python or additional dependencies required.
⚠️ Windows SmartScreen Notice: Because this application is independently released without a paid code-signing certificate, Windows may display a "Windows protected your PC" warning. Click More info and then select Run anyway to proceed with the installation.

🐛 Bug Reports & Feedback

Found a bug or have a feature request? Please report it on our GitHub Issues page.
