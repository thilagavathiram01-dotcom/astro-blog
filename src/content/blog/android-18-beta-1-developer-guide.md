---
title: "Android 18 Beta 1 Developer Guide: Soft Memory Limits & Photo Picker"
description: "Step-by-step Android 18 Beta 1 guide covering soft memory limits for background services, Photo Picker HEIF conversion, and key developer changes."
pubDate: 2026-12-07T23:11:00
heroImage: "https://images.unsplash.com/photo-1605379399642-870262d3d051?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "developer", "tutorials", "how-to"]
noindex: false
---

Android 18 Beta 1 arrived on December 4, 2026, earlier than many developers expected. It kicks off a biweekly beta cycle while Android 17 QPR3 wraps up. This guide covers the practical changes that affect app development, with a focus on memory management and Photo Picker updates.

The build is DP21.261120.006. It targets API level 38 and is available on Pixel 7 and newer devices, including Fold and Tablet, plus the Android Emulator. Platform Stability is targeted for February 2027, with the major SDK release in Q2.

## Soft Memory Limits for Background Services

Android 18 introduces per-process soft memory limits that apply when an app process runs a service with no visible UI. These limits scale by service role and device RAM. Crossing a soft limit does not terminate the app. The kernel reclaims cold file-backed pages and compresses idle private heap pages into zRAM.

Covered roles include most foreground service types such as dataSync, mediaPlayback, location, connectedDevice, and specialUse, plus persistent system-bound services like NotificationListenerService. Processes with visible UI, or real-time types like camera, microphone, and phoneCall, stay exempt.

For most apps that share a process between a background service and leftover UI state, the system pages out unused allocations automatically. No code changes are required in typical cases. Background tasks slow only if the service’s active working set exceeds its soft limit.

You can inspect current status on a Beta 1 device with ADB:

```
adb shell am memory-limiter status
adb shell dumpsys activity processes <package-name>
adb shell dumpsys meminfo <package-name>
```

The memory-limiter and Memory Budget section in dumpsys meminfo roll out gradually. If they are not yet active, you can test a limit manually:

```
adb shell am memory-limiter manual -p <pid> <size>MB
```

Clear it with `none`. Manual overrides set both soft and hard limits, so dropping below the active working set can terminate the process.

![Android phone showing settings next to a laptop with code](https://images.unsplash.com/photo-1778146476147-5f8d4bd03c79?auto=format&fit=crop&w=800&q=80)

## Photo Picker Updates in Beta 1

Photo Picker gains practical improvements. Users can convert HEIF/HEIC photos to JPEG on the fly via a “Use supported format” option in the preview menu. The conversion uses a temporary system cache and leaves the original gallery item unchanged.

New `android.widget.photopicker` APIs let host apps customize embedded Photo Picker sessions. You can set allowed navigation tabs (Photos, Collections, Search), control expanded-mode navigation and search bars, and add an inline camera tile.

These changes help apps that receive images from the system picker handle modern camera formats without extra conversion code on their side.

## Other Key Changes

- **Lock-free MessageQueue**: The legacy monitor-locked implementation is removed. `android.os.MessageQueue` runs lock-free for every app, regardless of targetSdkVersion.
- **Time-based garbage collection**: Enabled by default in ART to reclaim unused heap memory when apps go idle.
- **System I/O APIs**: New `Os.posix_fadvise` support for file access hints from managed code.
- **AppSearch**: Pre-quantized embedding vectors and multi-signer PackageIdentifier support.
- **Rust PNG codec**: Skia replaces the legacy C++ libpng with a memory-safe Rust implementation.

Desktop windowing and adaptive form factor refinements continue. The beta also strengthens privacy controls around implicit URI permission grants.

## How to Install Android 18 Beta 1

1. Enroll a supported Pixel (Pixel 7 or newer, including Fold and Tablet) at g.co/androidbeta.
2. Devices already on Android 17 QPR3 Beta receive the OTA automatically if enrolled.
3. Factory images and OTA packages are available from the Android developers download page for manual flashing.
4. Emulator system images (64-bit) are available through the SDK Manager in Android Studio.

If you are on Android 17 QPR3 Beta and want the final stable QPR3 without wiping data, skip the Android 18 Beta 1 OTA and wait for the stable release.

Early Beta builds do not have a standard API level. Target the beta configuration in your build.gradle if you need the new APIs. Expect API changes until Platform Stability.

![Smartphone displaying programming-related content](https://images.unsplash.com/photo-1650234083227-74c0700b295a?auto=format&fit=crop&w=800&q=80)

## Tips for Developers

Release hidden UI state promptly in `Activity.onStop()`. Decode bitmaps to exact display sizes and release caches when the app backgrounds. Move long-running UI-free work into a lightweight process (`android:process=":bg"`) or WorkManager.

Monitor memory with the new dumpsys commands and ApplicationExitInfo reasons such as REASON_MEMORY_LIMITER from earlier Android 17 work. Pair this with existing MemoryBudgetManager tools if you already declare budgets.

Test Photo Picker flows with HEIF images. Confirm that the conversion option appears and that your app handles the resulting JPEG correctly.

Report issues through the Android Preview issue tracker. Feedback during the early biweekly cycle helps shape the final behaviors before Platform Stability in February.

## Related Reading

If you are optimizing for Android 17’s memory features, see our guide on [Android 17 per-app memory limits](/blog/android-17-per-app-memory-limits-guide/).

## Sources

- Android Developers Blog: The first beta of Android 18 (December 4, 2026)
- Android 18 release notes and overview pages on developer.android.com
- Official announcements from Android team members on X

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/xVcMW5HE5wg"
    title="Android 18 Beta 1 Released EARLY! Everything New & First Impressions"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

Android 18 Beta 1 prioritizes under-the-hood efficiency so more apps stay warm in RAM on mainstream devices. Start testing your background services and Photo Picker integrations now to prepare for the February Platform Stability milestone.
