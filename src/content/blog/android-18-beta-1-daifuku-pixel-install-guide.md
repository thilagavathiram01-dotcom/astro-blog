---
title: "Android 18 Beta 1 Daifuku: Install on Pixel Guide"
description: "Install Android 18 Beta 1 (Daifuku) on Pixel 7+ via OTA or Flash Tool. Soft memory limits, Photo Picker HEIF-to-JPEG, ART updates."
pubDate: 2026-12-05T14:00:00
heroImage: "https://images.unsplash.com/photo-1556656793-08538906a9f8?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "pixel", "how-to", "developer"]
noindex: false
---

Google released Android 18 Beta 1 on December 3, 2026, with build DP21.261120.006 and API level 38. The internal codename is Daifuku, after the Japanese mochi dessert. This early beta arrives months ahead of the usual schedule and starts a biweekly update cadence aimed at Platform Stability in February 2027.<grok type="render_inline_citation" citation_id="129" />

Pixel owners on supported devices can enroll now through the Android Beta Program for an over-the-air update that usually preserves data. Developers get early access to memory management changes and Photo Picker improvements while Android 17 QPR3 wraps up.<grok type="render_inline_citation" citation_id="135" />

## Supported Pixel Devices

Android 18 Beta 1 supports Pixel 7 and newer, including the Pixel Tablet and original Pixel Fold. The Pixel 6 series and Pixel 6a are not eligible.<grok type="render_inline_citation" citation_id="151" />

Eligible devices include:

- Pixel 7, 7 Pro, 7a
- Pixel Tablet, Pixel Fold
- Pixel 8, 8 Pro, 8a
- Pixel 9, 9 Pro, 9 Pro XL, 9 Pro Fold, 9a
- Pixel 10, 10 Pro, 10 Pro XL, 10 Pro Fold, 10a
- Pixel 11, 11 Pro, 11 Pro XL, 11 Pro Fold

This is the first major Android release that drops Pixel 6a support, consistent with Google’s update promises.<grok type="render_inline_citation" citation_id="133" />

![Google Pixel smartphone on a surface](https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?auto=format&fit=crop&w=800&q=80)

## What’s New in Android 18 Beta 1

Beta 1 focuses on under-the-hood improvements rather than major user-facing features. Soft memory limits for background services roll out in stages. When an app process runs a service with no visible UI, the system applies a per-process soft limit scaled by service role and device RAM. Crossing the limit does not kill the app; the kernel reclaims cold file-backed pages and compresses idle heap pages into zRAM.<grok type="render_inline_citation" citation_id="129" />

Photo Picker gains on-the-fly HEIF-to-JPEG conversion. When previewing a HEIF or HEIC photo, users can choose “Use supported format” to convert it to JPEG in a temporary system cache without changing the original gallery item. Converted copies keep key EXIF data.<grok type="render_inline_citation" citation_id="129" />

ART receives time-based garbage collection by default and verification updates. The MessageQueue becomes lock-free for every app, regardless of targetSdkVersion. Apps that reflect on private MessageQueue fields will see null values and should migrate to public Looper logging or ProfilingManager.<grok type="render_inline_citation" citation_id="135" />

Other notes include continued desktop windowing refinements, adaptive form-factor work, and a Rust-based PNG codec in Skia for better security against untrusted images. The Web App Installer is enabled by default for Trusted Web Activities.<grok type="render_inline_citation" citation_id="140" />

These changes build on Android 17’s memory budgets and per-app limits. If you followed the [Android 17 December update guide](/blog/android-17-december-update-color-auracast-guide/), the memory work here continues that direction.<grok type="render_inline_citation" citation_id="129" />

## How to Install Android 18 Beta 1 on Pixel (OTA Method)

The recommended way for most users is the Android Beta for Pixel program. It delivers the update over the air and typically does not wipe data. Back up first anyway.<grok type="render_inline_citation" citation_id="175" />

1. On a browser, go to [google.com/android/beta](https://www.google.com/android/beta) and sign in with the same Google account used on your Pixel.
2. Find your device in the eligible list and tap **Opt in**. Accept the terms.
3. On the phone, open **Settings > System > Software updates > System update**.
4. Tap **Check for update**. The OTA may take a few minutes to appear.
5. Download and install, then restart when prompted.

If you are currently on Android 17 QPR3 Beta and want the stable Android 17 QPR3 release without wiping data, do not install Android 18 Beta 1. Opt out first on the beta site and wait for the stable QPR3.<grok type="render_inline_citation" citation_id="129" />

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/0P9PQLpLdg8"
    title="How to install Android Beta + Material 3 Expressive in Pixel Phones"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Alternative: Android Flash Tool

Developers or users who need a clean install can use the browser-based Android Flash Tool at flash.android.com. This method installs a factory image and requires a full data wipe.<grok type="render_inline_citation" citation_id="151" />

1. Enable Developer options: go to **Settings > About phone** and tap **Build number** seven times.
2. In **Developer options**, enable **OEM unlocking** and **USB debugging**.
3. Connect the Pixel to a computer with Chrome or Edge.
4. Open the Android Flash Tool, allow USB access, select the Android 18 Beta 1 build under preview releases, and follow the prompts.

Factory images and OTA packages are also available on the official downloads page for manual sideloading.<grok type="render_inline_citation" citation_id="146" />

![Android phone showing software update screen](https://images.unsplash.com/photo-1598327105666-5b89351aff97?auto=format&fit=crop&w=800&q=80)

## Developer Tips and Warnings

Test apps on the emulator (x86 64-bit and ARM v8-A supported) or a supported Pixel. Check soft limits with `adb shell am memory-limiter status` and `adb shell dumpsys meminfo PACKAGE_NAME`. You can force a manual limit for testing with `adb shell am memory-limiter manual -p PID SIZE_MB`.<grok type="render_inline_citation" citation_id="129" />

Update UI testing libraries such as Espresso and Robolectric because of the lock-free MessageQueue. Avoid calling System.gc() manually; ART’s time-based collector handles idle reclamation. Do not lock on value-based classes like Integer when targeting API 38.<grok type="render_inline_citation" citation_id="137" />

Beta builds can break banking apps, affect battery, or contain bugs. Use a secondary device if possible. Security patch level is 2026-11-05 and Google Play services is 26.41.31.<grok type="render_inline_citation" citation_id="129" />

## Release Schedule

Expect biweekly Beta drops. Platform Stability is targeted for February 2027, after which APIs and app-facing behaviors stabilize. Stable Android 18 is expected in Q2 2027. The program runs in parallel with the end of Android 17 QPR3 Beta.<grok type="render_inline_citation" citation_id="135" />

## Conclusion

Android 18 Beta 1 (Daifuku) gives Pixel 7+ owners an early look at the next major release. The OTA path through the Android Beta Program is the simplest way to install it without a data wipe. Developers should focus on the soft memory limits, Photo Picker conversion, and ART changes when testing apps.

Report issues through the official feedback channels listed in the release notes. Stay on stable builds if you need daily reliability.<grok type="render_inline_citation" citation_id="129" />

**Sources:**
- [Android 18 Release Notes](https://developer.android.com/about/versions/18/release-notes)
- [The first beta of Android 18 (Developers Blog)](https://developer.android.com/blog/posts/the-first-beta-of-android-18)
- [Get Android 18](https://developer.android.com/about/versions/18/get)
- [Android Beta for Pixel](https://www.google.com/android/beta)
