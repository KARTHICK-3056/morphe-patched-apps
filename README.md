# Morphe Patches PreBuild

Pre-patched YouTube, YouTube Music, Reddit, Twitter (Piko) and Google Photos builds, for both rooted and non-rooted devices.

Download the latest builds from the [Releases page](https://github.com/KARTHICK-3056/morphe-patched-apps/releases/latest).

## Available Apps

| App | Patches | Non-Root (APK) | Root (Module) | Needs microG |
|-----|---------|:--------------:|:-------------:|:------------:|
| YouTube | [Morphe](https://github.com/MorpheApp/morphe-patches) | ✅ | ✅ | ✅ |
| YouTube Music | [Morphe](https://github.com/MorpheApp/morphe-patches) | ✅ (arm64-v8a / arm-v7a) | ✅ (arm64-v8a / arm-v7a) | ✅ |
| Reddit | [Morphe](https://github.com/MorpheApp/morphe-patches) | ✅ | ❌ | ❌ |
| Twitter | [Piko](https://github.com/crimera/piko) | ✅ | ❌ | ❌ |
| Google Photos | [De-Vanced](https://github.com/RookieEnough/De-Vanced) | ✅ | ✅ | ✅ |

> For YouTube Music, pick the build that matches your device's architecture. Most modern phones are **arm64-v8a**.

## Installation Guide

### Rooted Devices

Download the `*-module-*.zip` file for your app from the Releases page and flash it in Magisk / KernelSU. The original app must be installed first.

Reddit and Twitter have no root module, so install their APKs normally.

To prevent automatic updates from the Play Store, use one of these methods:

**Option 1: Zygisk Detach** (Magisk Module)
- [Download Zygisk Detach](https://github.com/j-hc/zygisk-detach/releases)

**Option 2: Update Locker** (Recommended - Requires LSPosed)
- [Download Update Locker](https://github.com/Xposed-Modules-Repo/ru.mike.updatelocker)

- **LSPosed Variants:**
    - [ReLSPosed](https://nightly.link/ThePedroo/ReLSPosed/workflows/core/master)
    - [LSPosed JingMatrix](https://nightly.link/JingMatrix/LSPosed/workflows/core/master)
    - [LSPosed-Irena](https://nightly.link/re-zero001/LSPosed-Irena/workflows/core/dev)

### Non-Rooted Devices

Download the `*.apk` for your app from the Releases page and install it.

YouTube, YouTube Music and Google Photos require microG on non-rooted devices, so install MicroG-RE first. Reddit and Twitter don't need it.

- [Download MicroG-RE](https://github.com/WSTxda/MicroG-RE/releases)

## Credits🤍

- **[MorpheApp](https://github.com/MorpheApp)** - Main project
- **[LisoUseInAIKyrios](https://github.com/LisoUseInAIKyrios)** - [Patches](https://github.com/MorpheApp/morphe-patches) & [Morphe Manager](https://github.com/MorpheApp/morphe-manager)
- **[inotia00](https://github.com/inotia00)** - Contributions
- **[crimera](https://github.com/crimera)** - [Piko](https://github.com/crimera/piko) (Twitter patches)
- **[RookieEnough](https://github.com/RookieEnough)** - [De-Vanced](https://github.com/RookieEnough/De-Vanced) (Google Photos patches)
- **[Jman](https://github.com/Jman-Github)** - [URV Manager](https://github.com/Jman-Github/Universal-ReVanced-Manager)
- **[j-hc](https://github.com/j-hc)** - [Module template](https://github.com/j-hc/revanced-magisk-module)