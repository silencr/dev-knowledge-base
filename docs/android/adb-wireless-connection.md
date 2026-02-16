# ADB Wireless Connection Guide

> **Applies to:** All Android development (React Native, Flutter, Native Android, Cordova, Ionic, etc.)

## Table of Contents
- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Method 1: USB to Wireless (Android 10 and below)](#method-1-usb-to-wireless-android-10-and-below)
- [Method 2: Wireless Debugging (Android 11+)](#method-2-wireless-debugging-android-11)
- [Method 3: Third-Party Apps](#method-3-third-party-apps)
- [Verification and Testing](#verification-and-testing)
- [Troubleshooting](#troubleshooting)
- [Tips and Best Practices](#tips-and-best-practices)

---

## Overview

ADB (Android Debug Bridge) wireless connection allows you to debug and deploy apps to your Android device without a USB cable. This is especially useful for:
- Low-end PCs that struggle with emulators
- Testing on real devices during development
- Wireless freedom during testing
- Multiple device testing

---

## Prerequisites

### On Your Computer:
- ADB installed (comes with Android SDK Platform Tools)
- Computer and phone on the **same WiFi network**

**Check if ADB is installed:**
```bash
adb --version
```

**Install ADB if needed:**
- **Windows:** Download [Android SDK Platform Tools](https://developer.android.com/studio/releases/platform-tools)
- **Mac:** `brew install android-platform-tools`
- **Linux:** `sudo apt install adb` or `sudo pacman -S android-tools`

### On Your Android Device:
1. **Enable Developer Options:**
   - Go to `Settings` → `About Phone`
   - Tap `Build Number` **7 times**
   - You'll see "You are now a developer!"

2. **Enable USB Debugging:**
   - Go to `Settings` → `Developer Options`
   - Enable `USB Debugging`

---

## Method 1: USB to Wireless (Android 10 and below)

**Best for:** Android 10 and older versions, or when Wireless Debugging is not available.

### Step 1: Connect via USB First

```bash
# Connect your device with USB cable

# Verify device is connected
adb devices
```

**Expected output:**
```
List of devices attached
XXXXXXXX        device
```

### Step 2: Enable TCP/IP Mode

```bash
# Set device to listen on TCP/IP port 5555
adb tcpip 5555
```

**Expected output:**
```
restarting in TCP mode port: 5555
```

### Step 3: Find Your Device's IP Address

**Option A: Using ADB**
```bash
adb shell ip route | grep wlan0
```

**Option B: On Your Phone**
1. Go to `Settings` → `About Phone` → `Status` → `IP Address`
2. Or: `Settings` → `WiFi` → Tap connected network → View `IP Address`

**Example IP:** `192.168.1.105`

### Step 4: Disconnect USB and Connect Wirelessly

```bash
# Now you can disconnect the USB cable

# Connect wirelessly (replace with your phone's IP)
adb connect 192.168.1.105:5555
```

**Expected output:**
```
connected to 192.168.1.105:5555
```

### Step 5: Verify Connection

```bash
adb devices
```

**Expected output:**
```
List of devices attached
192.168.1.105:5555      device
```

✅ **You're now connected wirelessly!**

### Important Notes:
- ⚠️ **Connection resets after device reboot** - you'll need to repeat steps with USB
- ⚠️ **Connection resets after PC shutdown/restart** - reconnect using `adb connect IP:5555`
- ⚠️ **If IP changes** (DHCP), you'll need to reconnect with new IP

---

## Method 2: Wireless Debugging (Android 11+)

**Best for:** Android 11 and newer - No USB cable needed at all!

### Step 1: Enable Wireless Debugging on Phone

1. Go to `Settings` → `Developer Options`
2. Enable `Wireless Debugging`
3. Tap on `Wireless Debugging` to open settings

You'll see something like:
```
Device name: Pixel 5
IP address & Port
192.168.1.105:37847
```

### Step 2: Pair Your Device (One-Time Setup)

**On Your Phone:**
1. In Wireless Debugging screen, tap `Pair device with pairing code`
2. Note down:
   - **Pairing code:** (6 digits, e.g., `123456`)
   - **IP address and port:** (e.g., `192.168.1.105:45678`)

**On Your Computer:**
```bash
# Pair using the pairing IP and port
adb pair 192.168.1.105:45678
```

**When prompted, enter the 6-digit pairing code:**
```
Enter pairing code: 123456
```

**Expected output:**
```
Successfully paired to 192.168.1.105:45678 [guid=adb-XXXXXXX]
```

### Step 3: Connect to Device

```bash
# Use the main IP:PORT from Wireless Debugging screen
# (NOT the pairing port)
adb connect 192.168.1.105:37847
```

**Expected output:**
```
connected to 192.168.1.105:37847
```

### Step 4: Verify Connection

```bash
adb devices
```

**Expected output:**
```
List of devices attached
192.168.1.105:37847     device
```

✅ **You're now connected wirelessly without ever using USB!**

### Important Notes:
- ✅ **Pairing persists** - you only need to pair once
- ✅ **Survives PC restarts** - just run `adb connect IP:PORT` again
- ⚠️ **Port may change** when you toggle Wireless Debugging on/off
- ⚠️ **Must re-enable** Wireless Debugging after phone reboot

---

## Verification and Testing

### Check Connected Devices
```bash
adb devices
```

### Check Device Properties
```bash
adb shell getprop ro.product.model
adb shell getprop ro.build.version.release
```

### Test Shell Access
```bash
adb shell
# You should now be in device shell
# Type 'exit' to return
```

### Install Test APK
```bash
# Try installing any APK to verify connection works
adb install path/to/your/app.apk
```

---

## Troubleshooting

### 1. "Connection Refused" or "Unable to Connect"

**Check if both devices are on same WiFi:**
```bash
# On PC: Check your IP
ipconfig           # Windows
ifconfig           # Mac/Linux

# On Phone: Settings → WiFi → Connected network → IP address
```

**Restart ADB server:**
```bash
adb kill-server
adb start-server
adb connect YOUR_PHONE_IP:5555
```

### 2. Device Shows as "Offline"

```bash
# Disconnect and reconnect
adb disconnect
adb connect YOUR_PHONE_IP:5555

# If still offline, restart ADB
adb kill-server
adb start-server
```

### 3. Device Shows as "Unauthorized"

- Check your phone screen for authorization prompt
- Accept "Allow USB debugging" dialog
- Check "Always allow from this computer" option

### 4. Multiple Devices Connected (Emulator + Phone)

**List all devices:**
```bash
adb devices
```

**Target specific device:**
```bash
# Use -s flag with device ID
adb -s 192.168.1.105:5555 shell
adb -s 192.168.1.105:5555 install app.apk

# Kill emulator if not needed
adb -s emulator-5554 emu kill
```

### 5. Connection Keeps Dropping

**Possible causes:**
- Phone going to sleep (disable sleep in Developer Options)
- WiFi power saving mode (disable in WiFi settings)
- Router issues (use 5GHz band if available)
- IP address changed (check current IP and reconnect)

**Solutions:**
```bash
# Keep screen awake during development
adb shell sysui-demo command clock 1200

# Disable WiFi power saving (requires root)
adb shell settings put global wifi_sleep_policy 2
```

### 6. "error: more than one device/emulator"

```bash
# Specify device explicitly
adb -s YOUR_DEVICE_ID install app.apk
adb -s YOUR_DEVICE_ID logcat
```

### 7. Port 5555 Already in Use

```bash
# Use different port
adb tcpip 5556
adb connect YOUR_PHONE_IP:5556
```

### 8. Can't Find IP Address

```bash
# If device is connected via USB
adb shell ip addr show wlan0 | grep inet
```

---

## Tips and Best Practices

### 1. Save Connection Command
Create a script to reconnect quickly:

**Windows (connect-phone.bat):**
```batch
@echo off
adb connect 192.168.1.105:5555
adb devices
```

**Mac/Linux (connect-phone.sh):**
```bash
#!/bin/bash
adb connect 192.168.1.105:5555
adb devices
```

Make executable:
```bash
chmod +x connect-phone.sh
./connect-phone.sh
```

### 2. Use Static IP for Phone
Set static IP on your phone's WiFi settings to avoid IP changes:
1. WiFi Settings → Connected Network → IP Settings → Static
2. Set IP: `192.168.1.105` (or any available IP)
3. Gateway: Your router IP (usually `192.168.1.1`)
4. DNS: `8.8.8.8`

### 3. Keep Phone Awake During Development
```bash
# Prevent phone from sleeping
adb shell settings put global stay_on_while_plugged_in 7

# Or in Developer Options: Enable "Stay awake"
```

### 4. Create ADB Aliases
Add to your `.bashrc` or `.zshrc`:

```bash
# Quick connect
alias adb-connect='adb connect 192.168.1.105:5555'

# Quick disconnect all
alias adb-disconnect='adb disconnect'

# Restart ADB
alias adb-restart='adb kill-server && adb start-server'

# List devices
alias adb-list='adb devices -l'
```

### 5. Monitor Connection Status
```bash
# Watch device status in real-time
watch -n 1 adb devices
```

### 6. Optimize for Development

**Enable additional developer options:**
- `Settings` → `Developer Options` → `Stay awake` (keeps screen on while charging)
- `Settings` → `Developer Options` → `USB debugging notify` (shows when ADB is connected)
- `Settings` → `Developer Options` → `Wireless debugging` → `Disable adb authorization timeout`

### 7. Security Considerations

⚠️ **Important Security Notes:**
- Only use wireless ADB on trusted networks (home/office)
- Avoid using on public WiFi
- Disable wireless debugging when not needed
- Use Wireless Debugging (Android 11+) for better security (uses TLS)

### 8. Disconnect When Done
```bash
# Always disconnect when finished
adb disconnect

# Or disconnect specific device
adb disconnect 192.168.1.105:5555
```

---

## Quick Reference Commands

```bash
# Check ADB version
adb --version

# List connected devices
adb devices
adb devices -l              # Detailed list

# Connect via USB first method
adb tcpip 5555              # Enable TCP/IP mode
adb connect IP:5555         # Connect wirelessly

# Wireless Debugging (Android 11+)
adb pair IP:PORT            # Pair once
adb connect IP:PORT         # Connect

# Disconnect
adb disconnect              # Disconnect all
adb disconnect IP:PORT      # Disconnect specific

# Restart ADB
adb kill-server
adb start-server

# Target specific device
adb -s DEVICE_ID command

# Common operations
adb install app.apk         # Install app
adb uninstall com.package   # Uninstall app
adb shell                   # Access device shell
adb logcat                  # View logs
adb push local remote       # Copy file to device
adb pull remote local       # Copy file from device
adb reboot                  # Reboot device
```

---

## Framework-Specific Guides

After setting up ADB wireless connection, see framework-specific guides:

- **React Native:** [Device Connection Guide](../frontend/react-native/device-connection.md)
- **Flutter:** [Physical Device Setup](../flutter/device-setup.md)
- **Native Android:** Use Android Studio's "Running Apps" after ADB connection
- **Cordova/Ionic:** `cordova run android` or `ionic cordova run android`

---

## Additional Resources

- [Official ADB Documentation](https://developer.android.com/studio/command-line/adb)
- [Android Debug Bridge (ADB) Guide](https://developer.android.com/studio/debug)
- [Wireless Debugging Documentation](https://developer.android.com/studio/run/device#wireless)

---

**Last Updated:** February 2026

**Version:** 1.0