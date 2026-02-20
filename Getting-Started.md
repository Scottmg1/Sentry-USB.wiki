# Getting Started

Get SentryUSB running on your Raspberry Pi in about 20 minutes.

## What You Need

| Part | Details |
|------|---------|
| **Raspberry Pi** | Pi 4B, Pi 5, Pi Zero 2 W, or Pi Zero W |
| **MicroSD card** | 128 GB+ recommended (64 GB minimum) |
| **USB cable** | Pi 4/5: USB-A → USB-C · Pi Zero: USB-A → Micro-USB (**data** port, not PWR) |
| **Computer** | With an SD card reader |
| **WiFi** | Internet access for initial setup |

## Quick Start (Pre-built Image)

### 1. Flash the Image

1. Download the latest [SentryUSB image](https://github.com/Scottmg1/Sentry-USB/releases/latest)
2. Download [Raspberry Pi Imager](https://www.raspberrypi.com/software/)
3. In Pi Imager:
   - **Operating System** → scroll down → **Use custom** → select the `.img.gz` file
   - **Storage** → select your SD card
   - Click the **⚙️ settings gear** and configure:
     - **Hostname**: `sentryusb`
     - **Enable SSH**: Yes, with password authentication
     - **Username**: `pi`
     - **Password**: choose a strong password
     - **WiFi**: your home SSID and password
     - **Locale**: your timezone and country
   - Click **Write**

### 2. First Boot

1. Insert the SD card into your Pi
2. Power on with a USB power supply — **do NOT plug into the Tesla yet**
3. Wait 2–3 minutes for WiFi to connect
4. Verify: `ping sentryusb.local`

### 3. Configure via Web UI

1. Open **http://sentryusb.local** in your browser
2. Go to **Settings** → **Open Wizard**
3. Walk through all 9 steps:
   - **Welcome** → **Network** → **Storage** → **Archive** → **Keep Awake** → **Notifications** → **Security** → **Advanced** → **Review**
4. Click **Apply & Run Setup**
5. Wait 10–20 minutes — the Pi reboots several times (this is normal). Do not power off.

### 4. Plug Into Your Tesla

1. Disconnect the Pi from its power supply
2. Connect to your Tesla's USB port with a **data** cable
3. Wait 1–2 minutes — the dashcam icon should appear on the Tesla screen

## Alternative: Install on Existing Raspberry Pi OS

If you already have Raspberry Pi OS Bookworm (64-bit Lite) installed:

```bash
sudo -i
curl -fsSL https://usb.sentry-six.com | bash
```

Then open **http://sentryusb.local** and complete the Setup Wizard.

## Accessing the Web UI

| Location | How to Connect |
|----------|---------------|
| **At home** | `http://sentryusb.local` (Pi auto-connects to your WiFi) |
| **On the road** | Connect to the WiFi AP you configured, then `http://192.168.66.1` |
| **Via USB** | Plug Pi into your computer via USB, then `ssh pi@169.254.x.x` |

## Next Steps

- [Setup Wizard Guide](Setup-Wizard-Guide) — detailed walkthrough of every wizard step
- [Archive Methods](Archive-Methods) — choose how to back up your clips
- [Troubleshooting](Troubleshooting) — common issues and fixes

For the full detailed guide, see [Raspberry Pi Setup Guide](https://github.com/Scottmg1/Sentry-USB/blob/main-dev/doc/RaspberryPiSetup.md).