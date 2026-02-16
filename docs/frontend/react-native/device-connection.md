# React Native - Physical Device Setup & Connection

> **Quick Start:** For detailed ADB wireless connection setup, see [ADB Wireless Connection Guide](../../android/adb-wireless-connection.md)

## Table of Contents
- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Quick Setup Steps](#quick-setup-steps)
- [Running Your App](#running-your-app)
- [Metro Bundler Configuration](#metro-bundler-configuration)
- [Device-Specific Commands](#device-specific-commands)
- [Troubleshooting React Native Specific Issues](#troubleshooting-react-native-specific-issues)
- [Development Tips](#development-tips)
- [Hot Reloading & Fast Refresh](#hot-reloading--fast-refresh)

---

## Overview

Running React Native on a physical device is better than emulators for:
- ✅ **Low-end PCs** - No emulator overhead
- ✅ **Real-world testing** - Actual device performance
- ✅ **Faster builds** - Less resource consumption
- ✅ **True user experience** - Real gestures, sensors, camera

---

## Prerequisites

### 1. ADB Wireless Connection
First, set up ADB wireless connection following the [ADB Wireless Connection Guide](../../android/adb-wireless-connection.md).

**Quick verification:**
```bash
adb devices
```

Should show your device:
```
List of devices attached
192.168.1.105:5555      device
```

### 2. React Native Environment
- Node.js installed
- React Native CLI or Expo CLI
- Android SDK and build tools

**Verify React Native setup:**
```bash
npx react-native --version
```

---

## Quick Setup Steps

### Step 1: Connect Device Wirelessly

**For Android 11+:**
```bash
# Pair once (first time only)
adb pair YOUR_PHONE_IP:PAIRING_PORT

# Connect
adb connect YOUR_PHONE_IP:PORT
```

**For Android 10 and below:**
```bash
# Connect via USB first
adb tcpip 5555

# Disconnect USB and connect wirelessly
adb connect YOUR_PHONE_IP:5555
```

### Step 2: Verify Connection

```bash
adb devices
```

✅ **Must show only your device, no emulators**

### Step 3: Run Your App

```bash
# Start Metro bundler
npm start

# In another terminal, run on Android
npm run android
```

Or run both together:
```bash
npm run android
```

---

## Running Your App

### Basic Command

```bash
npm run android
# or
npx react-native run-android
```

### Specify Device Explicitly

If multiple devices are connected or emulator auto-launches:

```bash
# Get device ID
adb devices

# Run on specific device
npx react-native run-android --deviceId=192.168.1.105:5555
```

### Run with Specific Architecture (Faster Builds)

```bash
# For 64-bit devices (most modern phones)
npx react-native run-android --active-arch-only
```

### Run in Release Mode

```bash
# Build and install release APK
npx react-native run-android --variant=release
```

### Custom Port for Metro

```bash
# If port 8081 is busy
npx react-native start --port 8088

# In another terminal
npx react-native run-android
```

---

## Metro Bundler Configuration

Metro bundler needs to know how to reach your device over the network.

### Configure Device to Connect to Metro

**Method 1: Using Dev Menu (Recommended)**

1. **Open Dev Menu:**
   - Shake your device
   - Or run: `adb shell input keyevent 82`

2. **Go to Settings**

3. **Debug server host & port for device**

4. **Enter your PC's IP and port:**
   ```
   192.168.1.100:8081
   ```
   *(Replace with your PC's actual IP address)*

5. **Reload** the app

**Method 2: Using ADB Command**

```bash
# Find your PC's IP address
# Windows: ipconfig
# Mac/Linux: ifconfig or ip addr

# Set debug server (replace with your PC's IP)
adb shell settings put global debug_server_host "192.168.1.100:8081"

# Reload app
adb shell input text "RR"
```

**Method 3: Via Reverse Proxy (Easiest)**

```bash
# Set up reverse proxy (no need to configure device)
adb reverse tcp:8081 tcp:8081

# Now device's localhost:8081 → PC's localhost:8081
npm run android
```

### Finding Your PC's IP Address

**Windows:**
```cmd
ipconfig
```
Look for `IPv4 Address` under your WiFi adapter (e.g., `192.168.1.100`)

**Mac:**
```bash
ifconfig | grep "inet " | grep -v 127.0.0.1
```

**Linux:**
```bash
ip addr show | grep "inet " | grep -v 127.0.0.1
```

---

## Device-Specific Commands

### Check Device Architecture

```bash
# Check CPU architecture
adb shell getprop ro.product.cpu.abi

# Common outputs:
# arm64-v8a (64-bit ARM - most modern devices)
# armeabi-v7a (32-bit ARM)
# x86_64 (64-bit x86 - rare)
```

### Install APK Manually

```bash
# Build APK
cd android
./gradlew assembleDebug
cd ..

# Install on device
adb install -r android/app/build/outputs/apk/debug/app-debug.apk
```

### Uninstall App

```bash
# Find package name in android/app/src/main/AndroidManifest.xml
adb uninstall com.yourapp.package
```

### Clear App Data

```bash
# Clear app data and cache
adb shell pm clear com.yourapp.package
```

### View Logs

```bash
# View all logs
adb logcat

# Filter React Native logs
adb logcat *:S ReactNative:V ReactNativeJS:V

# Save logs to file
adb logcat > logs.txt
```

---

## Troubleshooting React Native Specific Issues

### 1. Emulator Opens Instead of Physical Device

**Problem:** Running `npm run android` opens emulator instead of using connected device.

**Solution:**

```bash
# Close all emulators first
adb devices  # Check what's connected
adb -s emulator-5554 emu kill  # Kill emulator

# Verify only your phone is connected
adb devices

# Should show only:
# 192.168.1.105:5555      device

# Now run
npm run android
```

**Alternative - Specify device explicitly:**
```bash
npx react-native run-android --deviceId=192.168.1.105:5555
```

### 2. "Could not connect to development server"

**Problem:** App shows red screen with connection error.

**Solutions:**

**A) Configure Debug Server:**
```bash
# Shake device → Settings → Debug server host & port
# Enter: YOUR_PC_IP:8081

# Or use ADB reverse
adb reverse tcp:8081 tcp:8081
```

**B) Check Firewall:**
- Ensure port 8081 is not blocked by firewall
- Windows: Allow Metro bundler through Windows Firewall
- Mac: System Preferences → Security & Privacy → Firewall → Allow Metro

**C) Restart Metro:**
```bash
# Kill Metro and restart
npx react-native start --reset-cache
```

### 3. "error: more than one device/emulator"

**Problem:** Multiple devices detected.

**Solution:**
```bash
# List all devices
adb devices

# Kill emulator if present
adb -s emulator-5554 emu kill

# Or specify your device
npx react-native run-android --deviceId=YOUR_DEVICE_ID
```

### 4. App Installs but Shows White Screen

**Solutions:**

```bash
# Option 1: Enable debug mode
adb reverse tcp:8081 tcp:8081
adb shell input keyevent 82  # Open dev menu
# Enable "Debug" option

# Option 2: Clear cache and rebuild
npm start -- --reset-cache
# In another terminal:
npm run android

# Option 3: Clean and rebuild
cd android
./gradlew clean
cd ..
npm run android
```

### 5. "Unable to load script from assets 'index.android.bundle'"

**Solution:**

```bash
# Create assets folder if it doesn't exist
mkdir -p android/app/src/main/assets

# Bundle the JS
npx react-native bundle --platform android --dev false \
  --entry-file index.js \
  --bundle-output android/app/src/main/assets/index.android.bundle \
  --assets-dest android/app/src/main/res

# Rebuild and install
npm run android
```

### 6. Build Fails with Gradle Errors

**Solutions:**

```bash
# Clean Gradle cache
cd android
./gradlew clean
./gradlew cleanBuildCache
cd ..

# Clear npm cache
npm cache clean --force
rm -rf node_modules
npm install

# Rebuild
npm run android
```

### 7. Metro Bundler Port Already in Use

**Solutions:**

```bash
# Find and kill process on port 8081
# Windows:
netstat -ano | findstr :8081
taskkill /PID <PID> /F

# Mac/Linux:
lsof -ti:8081 | xargs kill -9

# Or use different port
npx react-native start --port 8088
```

### 8. "Execution failed for task ':app:installDebug'"

**Solutions:**

```bash
# Verify device is connected
adb devices

# Check ADB connection
adb kill-server
adb start-server
adb connect YOUR_IP:5555

# Try manual install
cd android
./gradlew installDebug
cd ..
```

### 9. Permission Denied Errors

**For Mac/Linux:**
```bash
# Make gradlew executable
chmod +x android/gradlew

# If ADB permission issues
sudo adb kill-server
sudo adb start-server
```

### 10. App Crashes on Startup

**Debug steps:**

```bash
# View crash logs
adb logcat | grep -i error

# Or view all React Native logs
adb logcat *:S ReactNative:V ReactNativeJS:V

# Check for common issues:
# - Missing permissions in AndroidManifest.xml
# - Native module linking issues
# - Incorrect package names
```

---

## Development Tips

### 1. Enable Fast Refresh

Fast Refresh (Hot Reloading) automatically updates your app when you save changes.

**Enable via Dev Menu:**
```bash
# Open dev menu
adb shell input keyevent 82

# Select "Enable Fast Refresh"
```

**Enable via ADB:**
```bash
adb shell settings put global debug_app com.yourapp.package
```

### 2. Use ADB Reverse for Easy Connection

```bash
# Set up once per session
adb reverse tcp:8081 tcp:8081
adb reverse tcp:8097 tcp:8097  # For inspector

# Now device can reach Metro via localhost
# No need to configure Debug Server Host
```

### 3. Debug with Chrome DevTools

```bash
# Open dev menu
adb shell input keyevent 82

# Select "Debug"
# Chrome will open at: chrome://inspect
```

### 4. Performance Monitor

```bash
# Open dev menu
adb shell input keyevent 82

# Select "Show Perf Monitor"
# Shows FPS, JS thread, UI thread performance
```

### 5. Create Quick Connect Script

**connect-and-run.sh (Mac/Linux):**
```bash
#!/bin/bash
echo "Connecting to device..."
adb connect 192.168.1.105:5555
adb reverse tcp:8081 tcp:8081
echo "Starting Metro..."
npm start &
sleep 5
echo "Running on Android..."
npm run android
```

**connect-and-run.bat (Windows):**
```batch
@echo off
echo Connecting to device...
adb connect 192.168.1.105:5555
adb reverse tcp:8081 tcp:8081
echo Starting Metro...
start npm start
timeout /t 5
echo Running on Android...
npm run android
```

Make executable and run:
```bash
chmod +x connect-and-run.sh
./connect-and-run.sh
```

### 6. Package.json Scripts

Add helpful scripts to your `package.json`:

```json
{
  "scripts": {
    "android": "react-native run-android",
    "android:device": "react-native run-android --deviceId=192.168.1.105:5555",
    "android:release": "react-native run-android --variant=release",
    "android:clean": "cd android && ./gradlew clean && cd ..",
    "android:build": "cd android && ./gradlew assembleDebug && cd ..",
    "adb:connect": "adb connect 192.168.1.105:5555",
    "adb:reverse": "adb reverse tcp:8081 tcp:8081",
    "adb:menu": "adb shell input keyevent 82",
    "adb:reload": "adb shell input text 'RR'",
    "logs": "adb logcat *:S ReactNative:V ReactNativeJS:V"
  }
}
```

Usage:
```bash
npm run adb:connect
npm run android:device
npm run adb:menu
```

### 7. Use Static IP on Phone

To avoid IP changes:
1. Phone Settings → WiFi → Your Network → Advanced
2. IP Settings: **Static**
3. Set IP: `192.168.1.105` (choose unused IP)
4. Gateway: Your router IP (usually `192.168.1.1`)
5. DNS: `8.8.8.8`

Now your device always has the same IP!

### 8. Keep Device Awake

```bash
# Prevent screen from sleeping during development
adb shell settings put global stay_on_while_plugged_in 3

# Or enable in: Settings → Developer Options → Stay awake
```

### 9. Bypass SSL Pinning for Testing

If testing with local HTTPS servers:

**android/app/src/main/res/xml/network_security_config.xml:**
```xml
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <base-config cleartextTrafficPermitted="true">
        <trust-anchors>
            <certificates src="system" />
            <certificates src="user" />
        </trust-anchors>
    </base-config>
</network-security-config>
```

**android/app/src/main/AndroidManifest.xml:**
```xml
<application
    android:networkSecurityConfig="@xml/network_security_config"
    ...>
```

### 10. Test Deep Links

```bash
# Test deep link on device
adb shell am start -W -a android.intent.action.VIEW \
  -d "yourapp://path/to/screen" com.yourapp.package
```

---

## Hot Reloading & Fast Refresh

### Enable Fast Refresh

**Recommended for React Native 0.61+:**

Fast Refresh is enabled by default. If not working:

```bash
# Open dev menu
adb shell input keyevent 82

# Check "Enable Fast Refresh" is ON
```

### Manual Reload

```bash
# Reload app via ADB
adb shell input text "RR"

# Or open dev menu and select "Reload"
adb shell input keyevent 82
```

### When to Reload Manually

Fast Refresh doesn't work for:
- New native dependencies (need `npm run android`)
- AndroidManifest.xml changes (need rebuild)
- Gradle configuration changes (need rebuild)
- New assets (images, fonts) - may need reload

### Disable Fast Refresh

If causing issues:
```bash
# Open dev menu
adb shell input keyevent 82

# Uncheck "Enable Fast Refresh"
```

---

## Performance Optimization

### 1. Enable Hermes Engine

Hermes reduces app size and improves startup time.

**android/app/build.gradle:**
```gradle
project.ext.react = [
    enableHermes: true  // Set to true
]
```

Rebuild:
```bash
cd android
./gradlew clean
cd ..
npm run android
```

### 2. Enable ProGuard for Release

**android/app/build.gradle:**
```gradle
buildTypes {
    release {
        minifyEnabled true
        shrinkResources true
        proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
    }
}
```

### 3. Use Release Build for Testing

```bash
# Build release APK
cd android
./gradlew assembleRelease
cd ..

# Install release build
adb install android/app/build/outputs/apk/release/app-release.apk
```

---

## Useful ADB Commands for React Native

```bash
# Device Management
adb devices                              # List connected devices
adb connect IP:5555                      # Connect wirelessly
adb disconnect                           # Disconnect all devices

# App Management
adb install -r app.apk                   # Install/reinstall app
adb uninstall com.package.name           # Uninstall app
adb shell pm clear com.package.name      # Clear app data

# React Native Specific
adb shell input keyevent 82              # Open dev menu
adb shell input text "RR"                # Reload app
adb reverse tcp:8081 tcp:8081            # Reverse proxy for Metro

# Debugging
adb logcat                               # View all logs
adb logcat *:S ReactNative:V ReactNativeJS:V  # Filter RN logs
adb logcat | grep -i error               # Show only errors

# File Operations
adb push local/file /sdcard/file         # Copy file to device
adb pull /sdcard/file local/file         # Copy file from device
adb shell ls /sdcard/                    # List files on device

# Screen Capture
adb shell screencap -p /sdcard/screen.png  # Take screenshot
adb pull /sdcard/screen.png                # Pull screenshot to PC
adb shell screenrecord /sdcard/demo.mp4    # Record screen

# Network
adb shell netstat                        # Network statistics
adb shell ping google.com                # Test internet connection

# System Info
adb shell getprop ro.build.version.release  # Android version
adb shell getprop ro.product.model          # Device model
adb shell getprop ro.product.cpu.abi        # CPU architecture
adb shell dumpsys battery                   # Battery info
```

---

## Build Variants

### Debug Build (Default)
```bash
npm run android
# Fast build, includes dev tools, connects to Metro
```

### Release Build
```bash
npx react-native run-android --variant=release
# Optimized, no dev tools, standalone APK
```

### Staging Build (Custom)

**android/app/build.gradle:**
```gradle
buildTypes {
    staging {
        initWith debug
        matchingFallbacks = ['debug', 'release']
        applicationIdSuffix ".staging"
        // Custom config for staging
    }
}
```

Run staging:
```bash
npx react-native run-android --variant=staging
```

---

## Common Errors Reference

| Error | Solution |
|-------|----------|
| `Could not connect to development server` | Run `adb reverse tcp:8081 tcp:8081` or configure Debug Server Host |
| `Unable to load script` | Bundle JS: `npx react-native bundle --platform android...` |
| `Execution failed for task ':app:installDebug'` | Check `adb devices`, reconnect device |
| `Port 8081 already in use` | Kill Metro: `lsof -ti:8081 \| xargs kill -9` |
| `INSTALL_FAILED_UPDATE_INCOMPATIBLE` | Uninstall old app: `adb uninstall com.package.name` |
| `Gradle build failed` | Clean: `cd android && ./gradlew clean` |
| White screen on launch | Clear cache: `npm start -- --reset-cache` |
| App crashes immediately | Check logs: `adb logcat \| grep -i error` |

---

## Quick Start Checklist

Before starting development:

- [ ] Phone and PC on same WiFi
- [ ] USB Debugging enabled on phone
- [ ] ADB wireless connection established (`adb devices` shows device)
- [ ] No emulators running
- [ ] Metro bundler started (`npm start`)
- [ ] Debug server configured on device OR `adb reverse` executed
- [ ] Fast Refresh enabled

---

## Additional Resources

### Official Documentation
- [React Native - Running On Device](https://reactnative.dev/docs/running-on-device)
- [React Native - Debugging](https://reactnative.dev/docs/debugging)
- [Metro Bundler](https://facebook.github.io/metro/)

### Related Guides
- [ADB Wireless Connection Guide](../../android/adb-wireless-connection.md) - Complete ADB setup
- [Android Developer Options](../../android/developer-options.md) - All developer settings explained
- [React Native Debugging](./debugging.md) - Advanced debugging techniques

---

## Framework Versions

This guide is tested with:
- React Native 0.70+
- Android 10+ (API 29+)
- Node.js 16+
- ADB Platform Tools 34+

For older versions, some commands may differ slightly.

---

**Last Updated:** February 2026

**Version:** 1.0