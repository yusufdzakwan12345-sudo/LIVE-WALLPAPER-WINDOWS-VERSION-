<img width="1344" height="756" alt="image_a40462f7" src="https://github.com/user-attachments/assets/37b89088-1f9f-4d4b-8e36-4c5db6d50daf" />
# LIVE-WALLPAPER-WINDOWS-VERSION-
# Live Wallpaper Monitor v3.0

Aplikasi *live wallpaper* dan pemantau telemetri sistem (*CPU & RAM*) yang ringan, mandiri, dan dioptimalkan khusus untuk Windows 10 dan Windows 11.

Dirancang agar tetap mulus pada perangkat dengan spesifikasi terbatas dengan menghentikan beban UI saat berjalan di *System Tray* serta menjeda pemutaran secara otomatis saat Anda bermain game atau membuka aplikasi layar penuh (*fullscreen*).

![Preview Aplikasi](link-screenshot-anda.png)
*(Tip: Unggah screenshot aplikasi Anda ke GitHub Issues/Assets lalu tempelkan link-nya di sini)*

---

## Fitur Utama

* **Dukungan Multi-Format:** Mendukung berbagai format video (`.mp4`, `.mkv`, `.webm`, `.avi`, `.mov`, `.m4v`) serta wallpaper interaktif berbasis **HTML5** (`.html`, `.htm`).
* **Auto-Pause Fullscreen:** Mendeteksi otomatis ketika ada game atau aplikasi berjalan dalam mode *fullscreen* untuk menjeda *decoder* video maupun membekukan halaman HTML5 demi menghemat CPU dan GPU.
* **Sangat Hemat Resource (Zero UI Overhead):** Saat jendela ditutup ke *System Tray*, seluruh timer antarmuka dan pembaruan grafik otomatis dihentikan sehingga hampir tidak memakan resource di latar belakang.
* **Telemetri Real-Time:** Dilengkapi panel pemantau penggunaan CPU, RAM (termasuk proses turunan WebEngine), *thread*, serta informasi resolusi layar dan *refresh rate* monitor secara langsung.
* **Kompatibel dengan Windows 10 & Windows 11 (24H2+):** Menggunakan Win32 API (`Progman` / `WorkerW`) untuk menempelkan wallpaper secara presisi di belakang ikon desktop tanpa mengganggu *wallpaper* asli pengguna.
* **Manajemen Riwayat & Startup:** Menyimpan daftar riwayat media lengkap dengan *thumbnail* otomatis, kontrol volume/mute, serta opsi *Auto-Start* saat Windows menyala.

---

## Cara Instalasi (Pengguna)

1. Buka halaman **[Releases](../../releases)** di sebelah kanan repositori ini.
2. Unduh file installer **`LiveWallpaperMonitor_Setup_v3.0.0.exe`** (atau versi terbaru yang tersedia).
3. Jalankan installer dan ikuti petunjuk pemasangan hingga selesai.

> **Catatan Windows SmartScreen:** Karena aplikasi ini dirilis secara independen tanpa sertifikat berbayar, Windows mungkin menampilkan peringatan *"Windows protected your PC"*. Klik **More info** lalu pilih **Run anyway** untuk melanjutkan instalasi.

---

## Menjalankan dari Source Code (Developer)

Jika Anda ingin menjalankan atau memodifikasi kode sumbernya secara langsung:

### Prasyarat
* Windows 10 atau Windows 11
* Python 3.10 atau lebih baru

### Instalasi Dependensi
```bash
py -m pip install PyQt6 PyQt6-WebEngine
```

### Menjalankan Aplikasi
```bash
py live_wallpaper_monitor.py
```

### Argumen Opsional (CLI)
* `--tray` : Menjalankan aplikasi langsung dalam mode tersembunyi di *System Tray*.
* `--make-icon FILE.ico` : Mengekspor ikon aplikasi multi-ukuran ke format `.ico`.

---



