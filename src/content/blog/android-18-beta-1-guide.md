---
title: "Android 18 Beta 1: Features and How to Install Guide"
description: "Discover Android 18 Beta 1 soft memory limits, Photo Picker upgrades, and step-by-step install on Pixel devices for early testing."
pubDate: 2026-12-28T20:00:00
heroImage: "https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "how-to", "pixel"]
noindex: false
---

Google released Android 18 Beta 1 on December 4, 2026, earlier than expected. The build starts a biweekly beta cycle for the next major Android release, aimed at developers and early testers on Pixel devices. Most changes focus on memory management, performance, and the Photo Picker rather than big visual overhauls.

This guide covers the key features from the official announcement, who can install it, and practical steps to try the beta safely. It builds on memory improvements from Android 17, so check our earlier guide on [Android 17 per-app memory limits](/blog/android-17-per-app-memory-limits-guide/) for background.

## What Android 18 Beta 1 Changes

Android 18 is API level 38 and the annual major SDK release. Beta 1 introduces per-process soft memory limits for background services that have no visible UI. These limits scale with the service role and the device’s RAM.

Crossing a soft limit does not kill the app. The kernel reclaims cold file-backed pages and compresses idle private heap pages into zRAM. Visible processes, including split-screen and Picture-in-Picture, plus camera, microphone, and phone-call service types, stay exempt. Google rolls this out gradually across beta builds.

Other platform updates include a lock-free MessageQueue for all apps, time-based garbage collection enabled by default in ART, and a Rust-based PNG decoder for safer image handling. Desktop windowing and adaptive form factors receive continued refinements.

![Android smartphone on desk](https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?auto=format&fit=crop&w=800&q=80)

## Photo Picker Upgrades You Can Use

One user-facing change is in the system Photo Picker. When you preview a HEIF or HEIC photo, a “Use supported format” option converts it to JPEG on the fly. The original stays in your gallery. The temporary JPEG keeps key EXIF metadata.

Apps that embed the Photo Picker gain new APIs. Developers can control navigation tabs (Photos, Collections, Search), show or hide bars, and add an inline camera tile so users capture a photo without leaving the picker. Search status callbacks are also available.

These options help when sharing to apps or websites that reject HEIC. For more on Android media handling, see related posts on the blog.

## Who Can Install Android 18 Beta 1

The beta is available for Pixel 7 and newer phones, the Pixel Fold, Pixel Tablet, and the Android Emulator. Pixel 6 series and Pixel 6a are not supported for this major release. Enrolled devices receive over-the-air updates automatically once you join the program.

Google targets Platform Stability in February 2027, with final APIs and behaviors. The public stable release is planned for Q2 2027. Beta builds arrive roughly every two weeks.

Beta software can have bugs. Back up your data before installing. If you are on Android 17 QPR3 Beta and want to return to stable without a wipe, do not install Android 18 Beta 1.

## How to Install Android 18 Beta 1 on Pixel

Follow these steps on a supported Pixel:

1. Open a browser and go to [g.co/androidbeta](https://g.co/androidbeta).
2. Sign in with the Google account on your Pixel.
3. Select your device and enroll it in the Android Beta for Pixel program.
4. On the phone, open Settings > System > Software updates > System update.
5. Download and install the Android 18 Beta 1 OTA when it appears.

The process takes several minutes and restarts the phone. After install, check Settings > About phone for the build number starting with DP21.

Factory images are also available from the Android Developers site if you prefer a clean flash. Use them only if you understand the risks of wiping data.

![Person using smartphone apps](https://images.unsplash.com/photo-1551650975-87deedd944c3?auto=format&fit=crop&w=800&q=80)

## Tips for Testers and Developers

- Monitor memory use in background services. Soft limits encourage keeping the active working set small.
- Test Photo Picker flows that share HEIC images and verify the conversion option appears.
- Report issues through the Android Beta feedback channels and the issue tracker.
- Watch for biweekly drops. New features and fixes land more frequently than previous monthly cycles.
- Keep a stable backup device if the beta is your daily driver.

Developers should review the full API changes and behavior updates on the Android Developers Blog. Most apps need little code change for the memory reclaim behavior.

## Video Overview of Android 18 Beta 1

Watch this early impressions video for a walkthrough of the first build and visible changes:

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/xVcMW5HE5wg"
    title="Android 18 Beta 1 Released EARLY! Everything New & First Impressions"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Android 18 Beta 1 prioritizes smoother multitasking through better memory handling and practical Photo Picker improvements. Pixel 7 and newer owners can enroll today for early access while the platform matures toward a February stability milestone.

Test carefully, report feedback, and stay updated with the biweekly releases. For more Android platform guides, explore our posts on Android 17 features.

### Sources

- [The first beta of Android 18](https://developer.android.com/blog/posts/the-first-beta-of-android-18) — Android Developers Blog
- [Android Beta for developers](https://developer.android.com/about/versions/18/overview) — official documentation
- Android Beta enrollment: [g.co/androidbeta](https://g.co/androidbeta)

## Additional Performance Details

Google notes that the lock-free MessageQueue reduces main-thread lock contention. Internal measurements showed fewer missed frames in apps and faster time to first frame for the slowest launches. Time-based garbage collection, first optional on Pixels with Android 17, is now default. It balances collection frequency with allocation activity to lower swap overhead and cold starts.

The Rust PNG decoder replaces the older C++ implementation. This change reduces exposure to memory corruption when the system renders untrusted images. Combined with soft memory limits, the updates aim to keep more apps resident in RAM so switching feels snappier on devices with 4 GB to 8 GB of memory.

Developers targeting API 38 should also check changes to implicit URI grants on share and capture intents. Most existing apps continue to work without modification for the core memory behaviors.

## Managing Expectations on Beta Builds

Beta 1 contains few finished consumer features. Numbered notification badges and expanded lock-screen shortcuts appear in the pipeline but may require server-side flags. Private DNS settings receive a dedicated screen in later builds.

Stability improves with each biweekly drop. Beta 2, released around December 17, addressed Teams onboarding issues, launcher crashes, and notification shade keyboard overlap. Future builds will add more. Treat the current version as developer-focused testing rather than a polished daily driver.

## Conclusion Extension

If you develop Android apps, use the beta to validate background service memory use and Photo Picker integrations early. End users on supported Pixels can join for a preview of smoother app switching. Always enroll through the official program and keep backups ready.

Stay tuned for Platform Stability in February and the Q2 stable release. Feedback from beta testers shapes the final platform.
