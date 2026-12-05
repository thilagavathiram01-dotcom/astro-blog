---
title: "Android 18 Beta 1: Install Guide and Soft Memory Limits"
description: "Install Android 18 Beta 1 on Pixel 7+ via OTA or Flash Tool. Learn soft memory limits for background services and new Photo Picker upgrades."
pubDate: 2026-12-05T14:00:00
heroImage: "https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "how-to", "pixel", "developer"]
noindex: false
---

Google released the first beta of Android 18 on December 4, 2026. The build, DP21.261120.006, targets Pixel 7 and newer devices. It starts a biweekly beta cycle that runs alongside the end of the Android 17 QPR3 program. Platform Stability is planned for February 2027, with the major SDK release in Q2.

This guide shows how to install Android 18 Beta 1 on a supported Pixel and what the early changes mean for apps and users. Most updates stay under the hood. Soft memory limits for background services stand out as the main new control.

If you are still on Android 17, check our guide to the [Android 17 December update with custom colors and Auracast](/blog/android-17-december-update-color-auracast-guide/) before you jump to the next major version.

## Which Pixel devices support Android 18 Beta 1

Google lists support starting with the Pixel 7 series. The Pixel 6a is not included. Eligible devices include:

- Pixel 7, 7 Pro, 7a
- Pixel Tablet and original Pixel Fold
- Pixel 8 series (8, 8 Pro, 8a)
- Pixel 9 series (including Fold and 9a)
- Pixel 10 series (including Fold and 10a)
- Pixel 11 series (including Pro Fold)

You can also use the 64-bit Android Emulator system images. Confirm your device on the official Android Beta for Pixel page before you enroll.

![Pixel phone on a desk ready for a system update](https://images.unsplash.com/photo-1556656793-08538906a9f8?auto=format&fit=crop&w=800&q=80)

## How to install Android 18 Beta 1 via OTA

The simplest path keeps your data in most cases. Enroll through Google’s Android Beta for Pixel program.

1. Back up your phone. Use Google One or a local backup. Beta builds can contain defects.
2. Open a browser and go to google.com/android/beta. Sign in with the same Google account that is on your Pixel.
3. Find your device in the eligible list and tap Opt in. Accept the terms.
4. On the phone, open Settings > System > Software updates > System update.
5. Tap Check for update. The OTA may take a few minutes to appear.
6. Download and install. Restart when the system prompts you.

If you are already on Android 17 QPR3 Beta and want the stable QPR3 release without a wipe, do not install Android 18 Beta 1. Opt out of the program, ignore any downgrade OTA, and wait for the stable build.

## Install with the Android Flash Tool

Developers who need a clean image can use the browser-based Android Flash Tool. This method requires a factory reset.

1. On the Pixel, enable Developer options. Go to Settings > About phone and tap Build number seven times.
2. Open Developer options. Turn on USB debugging and OEM unlocking.
3. Connect the phone to a computer with a USB cable.
4. Open Chrome or Edge and go to flash.android.com. Allow the browser to access the device.
5. Select Android 18 Preview Releases and choose Beta 1.
6. Follow the on-screen steps. Do not disconnect the cable until the process finishes.

Factory images and OTA files are also available on Google’s Pixel downloads page. Flashing a factory image always wipes the device.

## Soft memory limits for background services

Android 18 Beta 1 introduces per-process soft memory limits. These apply when an app process runs a service with no visible UI. Limits scale by service role and device RAM.

Crossing a soft limit does not kill the process. The kernel reclaims cold file-backed pages and compresses idle private heap pages into zRAM. Visible UI processes, camera, microphone, and phone call services stay exempt.

Most apps need no code changes. The system pages out unused allocations automatically. If your background service hits pressure under its limit, release hidden UI state in onStop(), decode bitmaps to display size, and move long-running work to WorkManager or a separate lightweight process.

You can inspect the limits on a Beta 1 device with ADB:

```
adb shell am memory-limiter status
adb shell dumpsys meminfo <package-name>
```

The feature rolls out gradually. Your device may not show the Memory Budget section on day one. Future beta builds plan to add TRIM_MEMORY callbacks and more controls.

![Developer workspace with laptop and phone for testing Android beta builds](https://images.unsplash.com/photo-1601784551446-20c9e07cdbdb?auto=format&fit=crop&w=800&q=80)

## Other Beta 1 changes worth testing

Photo Picker gains an on-the-fly HEIF to JPEG conversion option and an inline camera tile. Embedded Photo Picker APIs let apps configure tabs, navigation, and search. A Rust-based PNG codec replaces the older libpng path for better memory safety.

ART enables time-based garbage collection by default. A lock-free MessageQueue applies to all apps. Desktop windowing and adaptive form factors continue to receive refinements.

These changes prepare apps for Google Play’s February 2027 memory quality thresholds. Test memory usage, bitmap caches, and cold starts on Beta 1 builds.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/EdcVpWIn-a4"
    title="Pixel Update Bulletin: December 2026"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips before you enroll

Beta software can contain bugs. Use a secondary device if possible. Expect biweekly OTAs once enrolled. Platform Stability in February locks most app-facing behaviors, giving you months to finish testing before the public release.

Monitor the official Android Developers Blog for new APIs and behavior changes. Report issues through the feedback app that ships with beta builds.

## Conclusion

Android 18 Beta 1 gives Pixel owners and developers an early look at the next major platform release. Soft memory limits help keep background apps warm without requiring code changes for most teams. Photo Picker upgrades improve sharing compatibility.

Install via the Android Beta program for the easiest path, or use the Flash Tool if you need a clean image. Test your apps against the new memory controls now so you are ready when Platform Stability arrives.

Sources: Android Developers Blog, “The first beta of Android 18” (December 4, 2026); Google Android Beta for Pixel program.
