# TouchPlay

<p align="center">
  <img src="screen1.png" width="48%" alt="TouchPlay Controller Screen" />
  <img src="screen2.png" width="48%" alt="TouchPlay Menu & Features" />
</p>

## 🌐 Official Website

Visit our live download portal at [**shantoshdurai.github.io/touchplay-releases**](https://shantoshdurai.github.io/touchplay-releases/).

**TouchPlay — Cloud & PC Controller for Android. Turn your phone into a wireless PC gamepad, Bluetooth controller, optional cloud gaming controller, trackpad, and second screen.**

This repository hosts the official PC server releases for TouchPlay, the official website, and serves as our public issue tracker.

---

## 🚀 Quick Download & Setup

### 📱 Android Phone App

**[Get TouchPlay on Google Play](https://play.google.com/store/apps/details?id=com.touchplay.app)**

The Android app is distributed **only** through Google Play. There is no APK
download here — Play handles the install and every future update. Alongside PC
Wi-Fi/USB and Bluetooth modes, the app also includes an optional Cloud Gaming
controller mode (no PC required; connects directly to official cloud platforms
on-device with zero TouchPlay data collection).

---

### 💻 PC Server (Windows & Linux)

| Platform | How to Run | Highlights |
| :--- | :--- | :--- |
| **🪟 Windows (10 / 11)** | Download and run [**TouchPlay.exe**](https://github.com/shantoshdurai/touchplay-releases/releases/latest/download/TouchPlay.exe) | Bundled ViGEmBus driver, GUI window with drag-and-drop, tray support |
| **🐧 Linux (Arch / Ubuntu / Fedora / Omarchy)** | Download [**touchplay-linux-source.tar.gz**](https://github.com/shantoshdurai/touchplay-releases/releases/latest/download/touchplay-linux-source.tar.gz), extract, then `./setup.sh` and `./TouchPlay-Server.sh` | Native `/dev/uinput` evdev, Wayland (`grim`) & X11 capture, Rich terminal dashboard, `touchplay-send` CLI |

The source bundle is the supported Linux path: `setup.sh` sets up a virtual
environment, so nothing is installed system-wide and uninstalling is `rm -rf`.

> **Linux requires Python 3.10+**, the `python3-venv` package, and your user in the
> `input` group (`sudo usermod -aG input "$USER"`, then log out and back in) so the
> virtual gamepad can open `/dev/uinput`. `setup.sh` checks all of this and tells you
> exactly what to fix if something is missing.

---

## ⚖️ Platform Differences: Windows vs Linux

| Feature | 🪟 Windows | 🐧 Linux |
| :--- | :--- | :--- |
| **Server Interface** | Minimal GUI window with drag-and-drop | Performance terminal dashboard (Rich TUI) |
| **Gamepad Driver** | Bundled ViGEmBus (Xbox 360 & DualShock 4) | Kernel `/dev/uinput` (evdev native, zero install) |
| **Screen Streaming** | DirectX Desktop Duplication (DXGI) | Wayland via `grim` on wlroots (Hyprland/Sway); `mss` on X11 and GNOME/KDE Wayland |
| **Virtual 2nd Display** | Bundled usbmmidd virtual display | Headless Wayland output (`phone-display` in Hyprland) |
| **Media / File Drop** | `%USERPROFILE%\Downloads\TouchPlay` (GUI drop-zone) | `~/Downloads/TouchPlay` + `touchplay-send` CLI tool |

Both platforms support **8 players**: slots 1-4 appear as Xbox 360 pads, and slots
5-8 as DualShock 4 pads, because Windows only exposes four XInput slots.

---

## 🔒 Privacy & Networking

TouchPlay collects **no personal data**, has **no TouchPlay accounts**, and has **no backend servers**.
- **PC Wi-Fi/USB & Bluetooth:** 100% local between your phone and your PC. The PC server has **no authentication** and trusts your local network — don't run it on shared or public Wi-Fi.
- **Cloud Gaming (optional):** Opens official third-party cloud gaming websites directly in Android's browser so you can use TouchPlay's controller overlay. TouchPlay never reads or stores your logins or cookies. Independent app, not affiliated with Microsoft/Xbox, NVIDIA, or Amazon. See our [Privacy Policy](https://shantoshdurai.github.io/touchplay-releases/privacy-policy/).

---

## 💬 Support & Feedback

- Have an idea or need help? Join the [Discussions](https://github.com/shantoshdurai/touchplay-releases/discussions).
- Found a bug? Open an [Issue](https://github.com/shantoshdurai/touchplay-releases/issues).
