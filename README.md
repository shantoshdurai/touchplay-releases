# TouchPlay — Free Cloud & PC Controller for Android

<p align="center">
  <img src="assets/hero-cloud-pc.jpg" width="96%" alt="TouchPlay Cloud and PC Controller for Android — Xbox Cloud Gaming, GeForce NOW, Amazon Luna, and Windows/Linux Wireless Gamepad" />
</p>

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.touchplay.app"><img src="https://img.shields.io/badge/Google%20Play-4.8%E2%98%85%20%7C%205%2C000%2B%20Downloads-5AD1A6?style=for-the-badge&logo=google-play&logoColor=white" alt="Get TouchPlay on Google Play" /></a>
  <a href="https://shantoshdurai.github.io/touchplay-releases/"><img src="https://img.shields.io/badge/Official%20Site-Download%20PC%20Server-6FB6FF?style=for-the-badge&logo=githubpages&logoColor=white" alt="TouchPlay Official Download Website" /></a>
  <a href="https://github.com/shantoshdurai/touchplay-releases/releases/latest"><img src="https://img.shields.io/badge/Windows%20%26%20Linux-Free%20%C2%B7%20No%20Ads-141824?style=for-the-badge" alt="Latest TouchPlay PC Server Release" /></a>
</p>

**TouchPlay** turns any Android phone into a **Cloud Gaming controller**, a **low-latency wireless PC gamepad** (Wi-Fi, USB, or direct Bluetooth), a **Smart TV remote**, and an all-in-one PC companion (**trackpad, keyboard, second screen, file transfer, virtual webcam & projector**) — **100% free, ad-free, and no TouchPlay account required**.

- **Official Download Website:** [shantoshdurai.github.io/touchplay-releases](https://shantoshdurai.github.io/touchplay-releases/)
- **Android App (Google Play):** [Download TouchPlay on Google Play](https://play.google.com/store/apps/details?id=com.touchplay.app)
- **Languages:** English · Português · Español · हिन्दी · Bahasa Indonesia

---

## 🎮 Three Ways to Play

### 1. Cloud Gaming Controller (No PC Required)
Play browser-based cloud gaming services directly on your phone with TouchPlay's virtual Xbox/PlayStation controller overlay:
- **Xbox Cloud Gaming (xCloud)**, **NVIDIA GeForce NOW**, and **Amazon Luna**
- Full analog sticks, triggers, combo buttons, custom layouts, **Gyro Aim**, **progressive gas/brake pedals**, dual-motor haptics, and adjustable overlay opacity
- Connects directly to the official cloud websites in Android's WebView — TouchPlay never sees or stores your logins or cookies

### 2. PC Controller & Companion Suite (Wi-Fi & USB — Windows & Linux)
Pair with the free, portable TouchPlay PC server for ultra-low latency (**< 1 ms over USB**, **2–5 ms over Wi-Fi**, automatic LAN discovery):
- **Up to 8-Player Local Co-op on One PC:** Players 1–4 emulate **Xbox 360** pads and Players 5–8 emulate **DualShock 4** pads
- **FPS Gyro Aim Mode:** True angular-velocity gyroscope aiming (COD/FPS style) with *Always On* or *Hold Aim (LT)*, additive right-stick or direct PC mouse output, independent X/Y sensitivity, smoothing, invert toggles, and 1-tap zero calibration
- **Driving & Racing Controls (Forza Horizon, GTA & Racing):** Steering Wheel (270° lock-to-lock), Steering Slider, Tilt-to-Steer, or L/R Pads — plus **toggleable Progressive 0–100% Analog Gas & Brake Pedals** so you can smoothly feather throttle and braking
- **Built-in Game Presets & Custom Layout Editor:** Standard Xbox/PlayStation, Forza Horizon, Spider-Man, WWE, and Overcooked presets, plus a full drag-and-drop editor with multi-button combos, volume-button remapping, and shareable text layout codes
- **Dual-Motor Game Rumble:** Real force feedback forwarded straight from PC games to your phone
- **Precision Trackpad & Floating Keyboard:** Adjustable trackpad sensitivity & two-finger scroll speed, pinch-to-zoom, right-click, and auto-popup PC keyboard
- **Screen Mirror & Virtual 2nd Screen:** Stream your PC display to your phone or extend your desktop
- **Two-Way File Transfer:** Drop files onto the PC window (`Downloads/TouchPlay`) or send from phone over local Wi-Fi
- **Virtual Webcam & Phone Projector:** Use your phone camera as a PC webcam (OBS, Zoom, Discord, Meet) or mirror your phone screen to your PC

### 3. Bluetooth Mode for Smart TV & PC (No PC App Required)
Pair directly over Bluetooth HID (Android 9+):
- **Smart TV / Android TV Remote & Arrow/Racing Gamepad**
- **Direct Bluetooth PC Trackpad & Keyboard**

---

## 🖼️ Feature Showcase

<p align="center">
  <img src="assets/eight-player-coop.jpg" width="48%" alt="TouchPlay 8-Player Local Co-op PC Controller — 4 Xbox 360 and 4 DualShock 4 Virtual Pads" />
  <img src="assets/game-presets.jpg" width="48%" alt="TouchPlay Game Presets — Forza Horizon Steering Wheel, Spider-Man, WWE and Overcooked" />
</p>
<p align="center">
  <img src="assets/layout-editor.jpg" width="48%" alt="TouchPlay Custom Drag-and-Drop Controller Layout Editor with Shareable Layout Codes" />
  <img src="assets/haptics-mirror.jpg" width="48%" alt="TouchPlay PC Screen Mirror, Second Screen and Dual-Motor Haptic Rumble" />
</p>

---

## 🚀 Quick Download & Setup

### 📱 Android Phone App
**[Get TouchPlay on Google Play](https://play.google.com/store/apps/details?id=com.touchplay.app)** (Android 7.0+ · Bluetooth HID requires Android 9+)

### 💻 Free PC Server (Windows & Linux)

| Platform | Download & Run | Highlights |
| :--- | :--- | :--- |
| **🪟 Windows (10 / 11)** | [**Get it from Microsoft Store**](https://apps.microsoft.com/detail/9NJZ8CDSCXWG), or run [**TouchPlay.exe**](https://github.com/shantoshdurai/touchplay-releases/releases/latest/download/TouchPlay.exe) | Updates itself, ViGEmBus driver inside the `.exe` (the Store version guides you to it), dark GUI window, drag-and-drop file transfer, system tray |
| **🐧 Linux (Arch / Ubuntu / Fedora / Omarchy)** | Download [**touchplay-linux-source.tar.gz**](https://github.com/shantoshdurai/touchplay-releases/releases/latest/download/touchplay-linux-source.tar.gz), extract, run `./setup.sh` then `./TouchPlay-Server.sh` | Native kernel `/dev/uinput` evdev (zero driver install), Wayland (`grim`) & X11 capture, Rich TUI dashboard, `touchplay-send` CLI |

> **Windows browser warning or SmartScreen?** Chrome, Edge, and Windows SmartScreen often flag unsigned indie `.exe` builds. Click **Keep / Keep anyway** in your browser, then **More info → Run anyway** in SmartScreen. If the virtual gamepad doesn't activate after the first ViGEmBus install, **restart your PC once** (on Windows 11, also check **Windows Security → Device security → Core isolation** if Memory Integrity blocks ViGEmBus).

> **Linux requirements:** Python 3.10+, `python3-venv`, and your user in the `input` group (`sudo usermod -aG input "$USER"`, then log out and back in) for `/dev/uinput`. `setup.sh` creates an isolated venv so uninstalling is simply `rm -rf`.

---

## ⚖️ Windows vs Linux PC Server

| Feature | 🪟 Windows | 🐧 Linux |
| :--- | :--- | :--- |
| **Interface** | Minimal dark GUI window with drag-and-drop | Fast terminal dashboard (Rich TUI) |
| **Virtual Gamepad** | Bundled ViGEmBus (4 Xbox 360 + 4 DualShock 4) | Native kernel `/dev/uinput` (up to 8 pads) |
| **Screen Streaming** | DirectX Desktop Duplication (DXGI) | Wayland via `grim` (Hyprland/Sway) & X11 / GNOME / KDE via `mss` |
| **Virtual 2nd Display** | Bundled virtual display (Win 10; Win 11 requires signed IDD driver) | Headless Wayland output (`phone-display` on Hyprland) |
| **File Drop** | `%USERPROFILE%\Downloads\TouchPlay` | `~/Downloads/TouchPlay` + `touchplay-send` CLI |

---

## 🔒 Privacy & Transparency

- **100% free · No ads · No TouchPlay account required**
- **Local-first:** PC Wi-Fi/USB and Bluetooth gameplay, screen mirroring, webcam video, and file transfers stay 100% on your local network or direct Bluetooth link.
- **Cloud Gaming:** Loads official third-party cloud platforms directly on your device — TouchPlay never sees or stores your logins or cookies.
- **Diagnostics:** Uses anonymous Google Firebase Analytics & Crashlytics solely to fix crashes and improve connection reliability. See the full [Privacy Policy](https://shantoshdurai.github.io/touchplay-releases/privacy-policy/).

*Independent app. Not affiliated with or endorsed by Microsoft, Xbox, NVIDIA, or Amazon. All trademarks belong to their respective owners.*

---

## 💬 Support & Feedback

- Feature ideas & community help: [GitHub Discussions](https://github.com/shantoshdurai/touchplay-releases/discussions)
- Bug reports & troubleshooting: [GitHub Issues](https://github.com/shantoshdurai/touchplay-releases/issues)
