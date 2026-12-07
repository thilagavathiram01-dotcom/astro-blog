---
title: "Android 18 Beta 1: Soft Memory Limits & Photo Picker"
description: "Prepare your Android app for Android 18 Beta 1 with soft memory limits for background services and new Photo Picker APIs. Step-by-step testing tips."
pubDate: 2026-12-07T12:00:00
heroImage: "https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "developer", "how-to"]
noindex: false
---

Android 18 Beta 1 arrived on December 3, 2026, earlier than many developers expected. It introduces per-process soft memory limits for background services and expands Photo Picker controls. These changes build on Android 17’s memory architecture while giving apps better tools for media selection.

Most apps will continue working without code changes. However, background services that hold large in-memory caches can face page faults under the new soft limits. Testing early on a Pixel 7 or newer device (or the emulator) helps you catch issues before Platform Stability in February 2027.

This guide covers the key Beta 1 developer changes, how to test soft memory limits, and how to use the updated Embedded Photo Picker APIs. Official release notes and the Android Developers Blog confirm all details.

## What Android 18 Beta 1 Changes for Developers

Android 18 is the annual major SDK release (API level 38). It includes planned behavior changes and is the only release in the cycle with NDK updates. The Beta program runs on a biweekly cadence alongside the end of the Android 17 QPR3 Beta.

Key highlights from the official release notes include:

- Soft memory limits for processes running background services with no visible UI
- Lock-free MessageQueue for all apps
- Time-based garbage collection enabled by default in ART
- Expanded Embedded Photo Picker navigation and an inline camera tile
- On-the-fly HEIF to JPEG conversion in Photo Picker
- New AppSearch APIs for pre-quantized embeddings

The soft memory limits are the biggest practical change for most apps. They do not kill your process when crossed. Instead, the kernel reclaims cold file-backed pages and compresses idle private heap pages into zRAM. This keeps more apps warm in RAM so they resume faster.

![Android smartphone on a wooden surface](https://images.unsplash.com/photo-1551650975-87deedd944c3?auto=format&fit=crop&w=800&q=80)

## Soft Memory Limits for Background Services

The limits apply when an app process runs a service with no visible UI. They scale by service role and device RAM. Most foreground service types (dataSync, mediaPlayback, location, connectedDevice, specialUse) and services such as NotificationListenerService are covered. When a process holds multiple roles, the most generous limit applies.

Processes showing visible UI (including split-screen and Picture-in-Picture) plus real-time capture types (camera, microphone, phoneCall) remain exempt.

For most apps the system handles reclaim automatically. If your background service’s own active working set exceeds the limit, you may see page faults as pages reload.

Official guidance recommends:

- Decode bitmaps to exact display sizes
- Release hidden UI caches in Activity.onStop() (TRIM_MEMORY_UI_HIDDEN is not sent while an active service keeps the process running)
- Call Service.stopSelf() as soon as background work finishes
- Move large downloads to WorkManager or user-initiated data transfer jobs
- Consider isolating long-lived UI-free services in a lightweight worker process

These soft limits extend the App Memory Budgets and per-app hard limits introduced in Android 17. You can still declare tighter budgets with MemoryBudgetManager.

### How to Test Soft Memory Limits

Enroll a supported Pixel (Pixel 7 or newer) in the Android Beta program or use the 64-bit emulator images. Then use ADB to inspect and force limits.

Check system status:

```
adb shell am memory-limiter status
```

Inspect a package:

```
adb shell dumpsys meminfo YOUR_PACKAGE_NAME
```

Force a deterministic limit for testing (replace PID and size):

```
adb shell am memory-limiter manual -p PID SIZE_MB
```

Clear the override:

```
adb shell am memory-limiter manual -p PID none
```

Note that manual overrides set both soft and hard limits, so setting the value below your active working set can terminate the process. The gradual rollout means some Beta 1 devices may not show the Memory Budget section immediately.

If you already use App Memory Budgets from Android 17 QPR2, the new soft limits complement them. See the related guide on [App Memory Budgets](/blog/android-17-qpr2-app-memory-budgets-guide/) for declaring self-managed targets.

![Developer working on code with multiple screens](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Photo Picker Updates in Beta 1

Embedded Photo Picker gains finer control. New APIs in android.widget.photopicker let host apps:

- Restrict and navigate tabs with EmbeddedPhotoPickerFeatureInfo.Builder.setAllowedNavigationTabs using NavigationTabConstants (NAV_TAB_PHOTOS, NAV_TAB_COLLECTIONS, NAV_TAB_SEARCH)
- Call EmbeddedPhotoPickerSession.navigateTo and listen in EmbeddedPhotoPickerClient.onNavigationCompleted
- Control navigation and search bar visibility in expanded mode
- Enable an inline camera tile with setCameraButtonEnabled and handle it in onCameraButtonClicked
- Opt into search status callbacks

Users can also convert HEIF/HEIC photos to JPEG on the fly from the preview menu. The conversion happens in a temporary system cache, preserves key EXIF data (including location when shared), and returns a standard JPEG URI. No code changes are required, but continue supporting HEIF inputs where appropriate because conversion is user-selected and can fall back.

These changes improve media selection without breaking existing Photo Picker integrations.

## Other Runtime and Compatibility Notes

ART now runs a lock-free MessageQueue for every app. Apps or libraries that use unsupported reflection on private MessageQueue fields will receive null. Migrate custom watchdogs to public Looper logging or ProfilingManager.

Time-based garbage collection is on by default. Avoid manual System.gc() calls on idle and do not rely on Runtime.totalMemory() alone to predict collection timing.

Sealed class verification follows OpenJDK 17 rules at class-load time. Dynamic permission tree APIs are deprecated.

## Step-by-Step: Get Started Testing Today

1. Confirm your device is Pixel 7 or newer, or launch the Android 18 Beta 1 emulator image.
2. Opt into the Android Beta program if you are not already enrolled.
3. Install or sideload your app targeting the current SDK and also test with targetSdk 38.
4. Run background services and leave the UI, then monitor with dumpsys meminfo and the memory-limiter commands.
5. Integrate or update Embedded Photo Picker usage and test tab navigation, camera tile, and HEIF conversion.
6. Watch logcat for VerifyError or MessageQueue reflection issues.
7. File feedback through the official Android Beta feedback channels.

Repeat testing with each biweekly drop until Platform Stability.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/-lIe2lDXJm0"
    title="Android 18 Beta 1 Is Here: All New Changes Explained!"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for Smooth Migration

Keep background work short-lived or move it to WorkManager. Release caches aggressively in onStop when a service is active. Test on lower-RAM devices because limits scale with device RAM. Update any libraries that reflect on MessageQueue internals. Continue handling both HEIF and JPEG in media pipelines.

Most teams will need only modest adjustments. Early testing on Beta 1 gives the longest runway before the final release.

## Conclusion

Android 18 Beta 1 prioritizes memory efficiency and refined media APIs. Soft memory limits help keep background processes lean without killing apps, while Photo Picker gains practical controls for navigation and format conversion. Start testing on supported Pixel devices or the emulator this week. Official documentation on developer.android.com and the Android Developers Blog remain the source of truth as biweekly updates land.

## Sources

- Android 18 Beta 1 release notes: https://developer.android.com/about/versions/18/release-notes
- The first beta of Android 18 (Android Developers Blog): https://developer.android.com/blog/posts/the-first-beta-of-android-18
- Android Beta program: https://www.google.com/android/beta
