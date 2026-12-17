# PC Controller Pro — Powered by CodeSpecter

**Your PC. Your Phone. Total Control.**

A free, zero-ads, zero-subscription Android-to-Windows gaming controller, precision PC remote, and local screen-streaming ecosystem developed by **Ehteshamul Haque** under **CodeSpecter**.

- **Website:** [codespecters.com](https://codespecters.com)
- **Developer Portfolio:** [eh.codespecters.com](https://eh.codespecters.com)
- **Downloads & Releases:** [Latest Release (v1.0.0)](https://github.com/Ehteshamul-Haq/PC-Controller-pro/releases/latest)

---

## Downloads (Release v1.0.0)

| Platform | Package | Notes |
| :--- | :--- | :--- |
| **Windows (Installer)** | `PCControllerSetup.exe` | Self-contained `.NET 8` installer with **auto-download & install for ViGEmBus v1.22.0** (Xbox 360 virtual gamepad driver). |
| **Windows (Portable)** | `PCController-Portable-win-x64.zip` | Extract and run `PCController.exe` anywhere—no `.NET` installation required; includes one-click ViGEmBus driver install in **Diagnostics**. |
| **Android (Signed Release)** | `PCController-release.apk` | Install directly on Android 8.0+ (`com.codespecter.pccontroller`). |
| **Android (Debug)** | `PCController-debug.apk` | Debug build for testing. |

---

## Key Features

- **Real Xbox 360 Virtual Controller:** Low-latency UDP (`42812`) gamepad input with up to 4 simultaneous Android slots, analog sensitivity curves, dead zones, gyro aiming, and PC-to-Android rumble feedback.
- **5 Controller Modes + Game Presets:** Standard Xbox, Racing Wheel & Pedals, FPS Tactical, Flight HOTAS, and Custom Layout Editor—plus presets for *Forza Horizon 5*, *GTA V*, *Minecraft*, *EA SPORTS FC*, *ETS2*, and *Call of Duty*.
- **Full PC Control Suite:** Ergonomic 3D Interactive Mouse, 2D Touchpad & Unicode Keyboard, Scroll/Page Remote, Media & YouTube/Browser Deck, App Launcher, System Power Controls (with confirmation), Authorized-Folder File Manager, Two-Way SHA-256 Chunked File Transfer, and Custom **My Remotes** workspace builder.
- **Local Wi-Fi Live Screen (`OFF` by default):** Stream your PC display + WASAPI system audio over local Wi-Fi with pinch-to-zoom, rotation lock, Fit/Fill scaling, Controller overlay, and Touchpad mode.
- **Persistent Background Connection:** Android `connectedDevice` Foreground Service keeps your session alive across app switches and screen lock with a live status notification (**Open App** / **Disconnect**).
- **LAN & Private VPN Support:** Pair via 5-minute expiring PIN, single-use QR code (camera or photo picker), LAN auto-discovery, or Tailscale/ZeroTier private VPN without paid cloud relays.

---

## Screenshots

### Windows Desktop Host
| Dashboard | Devices (Slots 1–4) |
| :---: | :---: |
| ![Windows Dashboard](screenshots/windows-dashboard.png) | ![Connected Devices](screenshots/windows-devices.png) |

| Controller Monitor | Live Screen Host |
| :---: | :---: |
| ![Controller Monitor](screenshots/windows-controller-monitor.png) | ![Live Screen](screenshots/windows-live-screen.png) |

| How to Connect | Network & VPN Policy |
| :---: | :---: |
| ![How to Connect](screenshots/windows-how-to-connect.png) | ![Network & VPN](screenshots/windows-network-vpn.png) |

---

## Quick Setup

1. Download and run **`PCControllerSetup.exe`** (or extract **`PCController-Portable-win-x64.zip`**) on Windows 10/11.
   - Keep **Auto-download & install ViGEmBus v1.22.0** checked during setup (or click **Install ViGEmBus Driver** under *Diagnostics* in the portable app) to enable Xbox 360 gamepad emulation.
2. Install **`PCController-release.apk`** on your Android phone.
3. Connect both devices to the **same Wi-Fi / Hotspot** (or **Tailscale / ZeroTier** for remote controller/PC control).
4. Open **Connection Center** on Android and scan the QR code or enter the LAN IP + 6-digit temporary PIN shown on Windows.

---

© 2026 CodeSpecter · Developed by Ehteshamul Haque
