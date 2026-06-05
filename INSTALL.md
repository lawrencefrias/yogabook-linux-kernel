# Lenovo YogaBook Linux 7 Kernel Installation Guide

This guide explains how to install the custom Linux 7 YogaBook kernel with working internal audio.

---

## ⚠️ Disclaimer

This is a development kernel build intended for testing on the Lenovo YogaBook YB1-X91F.  
Use at your own risk.

---

## ✅ Requirements

- Lenovo YogaBook YB1-X91F
- Ubuntu / Debian-based distribution
- sudo/root access

---

## 📦 Required Files

From this release:

- ✅ `linux-image-7.0.10-yogabook7_*.deb`
- ✅ `linux-headers-7.0.10-yogabook7_*.deb` (recommended)

---

## 📦 Additional YogaBook Support Packages

To get **full hardware functionality**, you also need userspace support packages maintained upstream.

Download them from:

👉 [Jekhor YogaBook DEB release](https://github.com/jekhor/yogabook-linux/releases/tag/debs-20251026)

Required packages:

- `alsa-ucm-conf-yogabook_*.deb`
- `touch-keyboard_*.deb`
- `yogabook-support_*.deb`

---

## 📌 What these packages do

| Package | Purpose |
|--------|--------|
| `alsa-ucm-conf-yogabook` | Audio routing + speaker/mic configuration |
| `touch-keyboard` | Enables the Halo touch keyboard (otherwise acts as a touchpad) |
| `yogabook-support` | Device-specific scripts (rotation, integration, quirks) |

👉 Without these:
- Audio may not route correctly
- Keyboard will not work properly
- Device quirks will be missing

---

## 🚀 Recommended Installation (Full Setup)

Download ALL required `.deb` files:

- Your kernel (`linux-image`, `linux-headers`)
- Jekhor packages (`alsa-ucm-conf-yogabook`, `touch-keyboard`, `yogabook-support`)

Then run:

```bash
sudo dpkg -i *.deb
sudo apt -f install
