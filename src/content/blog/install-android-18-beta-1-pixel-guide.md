---
title: "How to Install Android 18 Beta 1 on Pixel Devices"
description: "Install Android 18 Beta 1 on supported Pixel phones: eligible models, OTA enrollment steps, key features, and testing tips from Google's official notes."
pubDate: 2026-12-08T14:00:00
heroImage: "https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "pixel", "tutorials", "how-to"]
noindex: false
---

Android 18 Beta 1 arrived on 4 December 2026, earlier than many expected. Google released it while the Android 17 QPR3 beta cycle continues. The build introduces per-process soft memory limits for background services, Photo Picker improvements, and other under-the-hood changes aimed at performance and privacy.

This guide shows how to get Android 18 Beta 1 on a supported Pixel using the official Android Beta for Pixel program. It draws from the [Android Developers blog post](https://developer.android.com/blog/posts/the-first-beta-of-android-18) and the [Get Android 18](https://developer.android.com/about/versions/18/get) page.

![Person holding a modern smartphone outdoors](https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?auto=format&fit=crop&w=800&q=80)

## What Android 18 Beta 1 includes

Android 18 (API level 38) is the annual major SDK release. Beta 1 focuses on memory management and runtime improvements rather than flashy new user-facing features.

Key highlights from Google:

- Per-process soft memory limits for background services with no visible UI. Crossing a limit triggers kernel reclaim of cold pages and compression into zRAM instead of killing the app.
- New Photo Picker capabilities, including an inline camera tile and options to convert HEIC photos to JPEG.
- Lock-free MessageQueue for all apps.
- Default time-based garbage collection and verification updates in the Android Runtime.
- Continued work on desktop windowing and adaptive layouts.

Most changes require no immediate app updates for the majority of developers. Google plans biweekly beta drops going forward.

If you tested earlier Android 17 builds, review our guide to [Android 17 QPR2 Beta 5](/blog/android-17-qpr2-beta-5/) for related memory and testing context.

## Eligible Pixel devices

Google lists support starting from Pixel 7 and newer, plus Pixel Tablet and the original Pixel Fold. Check the official list before enrolling:

- Pixel 7, Pixel 7 Pro, Pixel 7a
- Pixel Tablet, Pixel Fold
- Pixel 8, Pixel 8 Pro, Pixel 8a
- Pixel 9, Pixel 9 Pro, Pixel 9 Pro XL, Pixel 9 Pro Fold, Pixel 9a
- Pixel 10 series and Pixel 11 series (including Pro and Fold models)

Pixel 6a is not included in the initial Android 18 beta device list. Confirm your exact model appears under "Your eligible devices" after signing in at the beta site.

## Prepare before installing

Back up your data first. Use Google Photos, Drive, or a computer copy for anything important. Beta software can introduce bugs that affect battery life, app stability, or banking features.

Most users do not need a full data wipe when enrolling via OTA. Leaving the beta program later can require a factory reset if you roll back to a stable build older than your current one.

Enable Developer options if you plan to use ADB or the Flash Tool later:

1. Go to Settings > About phone.
2. Tap Build number seven times.
3. Enter your PIN if prompted.
4. In Developer options, turn on USB debugging.

Keep the phone charged and on Wi-Fi for the download.

![Android phone showing software update screen](https://images.unsplash.com/photo-1556656793-08538906a9f8?auto=format&fit=crop&w=800&q=80)

## Install via the Android Beta for Pixel program

This is the recommended path for most testers. No computer is required.

1. On a browser, open [android.com/beta](https://www.android.com/beta/) and sign in with the Google account used on your Pixel.
2. Locate your device under Your eligible devices.
3. Tap Opt in and accept the terms. Select the Android 18 beta if prompted for a program.
4. Wait a few minutes. On the phone, open Settings > System > Software updates > System update.
5. Tap Check for update.
6. Download and install Android 18 Beta 1 when it appears. Restart when prompted.
7. After boot, go to Settings > About phone and confirm the Android version shows 18 and the build matches the expected DP21 series string.

The update usually arrives within minutes to a few hours. Keep the device powered and connected during installation.

## Alternative: Flash Tool or factory images

Developers who need a clean image can use the [Android Flash Tool](https://flash.android.com/). Enable OEM unlocking and USB debugging first. Flashing a factory image typically wipes the device.

OTA packages and factory images are available on Google's Pixel downloads page for manual sideloading in recovery. Only use official sources. Unofficial APKs claiming to install Android 18 do not exist because this is a full system update.

Emulator system images are also available in Android Studio for testing without a physical device.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/xVcMW5HE5wg"
    title="Android 18 Beta 1 Released EARLY! Everything New & First Impressions"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## What to test after installing

Focus on areas Google highlighted:

- Background services and memory. Run apps that use dataSync or mediaPlayback services, then switch away and return. Use `adb shell am memory-limiter status` and `dumpsys meminfo` to inspect limits if you have ADB set up.
- Photo Picker. Open an app that requests photos and check for the inline camera tile or HEIC-to-JPEG conversion option.
- Overall stability. Note battery drain, app crashes, or UI glitches.
- Adaptive layouts if you use foldables or desktop windowing.

File issues on the [Android issue tracker](https://issuetracker.google.com/) with the exact build number. Google expects biweekly updates, so check for newer betas regularly.

## Tips for a smoother beta experience

- Use a secondary device if possible. Daily-driver risks include broken banking apps or higher battery use.
- Monitor memory-related ANRs or slowdowns in apps with heavy background work.
- Test on both Wi-Fi and mobile data for update reliability.
- Opt out from the beta site if problems appear. Wait for the rollback OTA rather than manually flashing older images unless you accept a wipe.
- Pair testing with Android Studio's latest preview for emulator validation.

## Conclusion

Android 18 Beta 1 gives Pixel owners an early look at the next major platform release, with emphasis on smarter memory management for background services and Photo Picker refinements. Enroll at android.com/beta with a supported device, install the OTA, and test the new soft limits and picker features.

Google will continue biweekly drops. Check the Android Developers site for the latest notes and schedule toward Platform Stability in February.

## Sources

- [The first beta of Android 18](https://developer.android.com/blog/posts/the-first-beta-of-android-18) — Android Developers Blog, 4 December 2026
- [Get Android 18](https://developer.android.com/about/versions/18/get) — Android Developers
- [Android Beta Program](https://www.android.com/beta/) — Google
- [Android Flash Tool](https://flash.android.com/) — Google
