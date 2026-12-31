---
title: "Android 18 Beta 1: Rust PNG Codec in Skia Explained"
description: "Android 18 Beta 1 replaces Skia's C++ libpng with a memory-safe Rust PNG codec. Learn the security benefits, parity details, and how developers should test it."
pubDate: 2026-12-31T14:00:00
heroImage: "https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "developer", "security"]
noindex: false
---

Android 18 Beta 1 brings a targeted security upgrade to the graphics stack. Google replaced the long-standing C++ libpng implementation inside Skia with a Rust-based PNG codec. The change covers decoding and encoding of PNG files and PNG images embedded in ICO files.

This is a drop-in replacement. It aims to keep pixel-accurate output and full feature support while reducing the risk of memory-corruption bugs when apps process images from untrusted sources. Apps that rely on the platform's image pipeline pick up the improvement automatically. Apps that bundle their own PNG decoder continue to use that decoder.

The update arrived with Android 18 Beta 1 (build DP21.261120.006, API level 38) in early December 2026. It sits alongside other Beta 1 work such as soft memory limits and Photo Picker improvements. You can read the broader overview in our [Android 18 Beta 1 Developer Guide](/blog/android-18-beta-1-developer-guide/).

## Why Rust for PNG Handling

Image decoders have historically been a frequent source of security issues. Malformed or maliciously crafted PNG files can trigger buffer overflows, use-after-free errors, or other memory corruption in C or C++ code. These bugs can lead to crashes or, in worse cases, remote code execution when an app renders content from the web, messaging, or file sharing.

Rust's ownership model and borrow checker make entire classes of these errors difficult to introduce at compile time. By moving the PNG path in Skia to a memory-safe implementation, Android reduces the attack surface for untrusted images without requiring every app to change its code.

The new codec lives in the platform Skia library. It is not a separate optional component that apps must integrate. Most apps that load PNGs through standard Android APIs such as BitmapFactory, ImageDecoder, or Canvas drawing paths will use it on Android 18.

![Close-up of a smartphone screen displaying app icons](https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?auto=format&fit=crop&w=800&q=80)

## Feature Parity and What Stays the Same

Google designed the Rust codec as a compatible substitute. It preserves rendered pixels and supports Android-specific PNG features that many apps depend on:

- NinePatch assets used for stretchable UI elements such as buttons and backgrounds.
- Gainmaps, which help with HDR or adaptive brightness content.
- HDR metadata carried in PNG chunks.

ICO files that contain embedded PNG images are also handled. The visual result for typical app icons, splash screens, and UI assets should match Android 17 behavior.

Because the change is inside Skia, it applies to both decoding (loading images) and encoding (saving or compressing to PNG). Apps that generate PNGs at runtime, such as screenshots or dynamic graphics, also benefit from the safer path.

## What Developers Should Test

Most apps will see no functional difference. Still, the beta is the right time to verify rendering, especially if your app relies on NinePatch drawables, images with gainmaps, or HDR PNG content.

Compare the same assets on an Android 17 device and an Android 18 Beta device. Look for:

- Stretch behavior of NinePatch backgrounds and buttons under different screen densities.
- Correct color and brightness handling on HDR-capable displays when gainmaps or HDR metadata are present.
- Icon rendering for any custom ICO or PNG icon sets.
- Performance of image loading in lists or galleries that contain many PNGs.

If your app includes its own libpng or another third-party decoder (common in games or specialized imaging tools), that path is unchanged. The platform switch does not affect bundled libraries.

You can install Android 18 Beta 1 on supported Pixel devices (Pixel 7 and newer, including Fold and Tablet) through the Android Beta program. Emulator system images are also available in Android Studio for testing without a physical device.

![Developer workspace with laptop and code on screen](https://images.unsplash.com/photo-1551650975-87deedd944c3?auto=format&fit=crop&w=800&q=80)

## Broader Context in Android 18 Beta 1

The Rust PNG codec is one of several security and efficiency updates in the first public beta. Other notable items include per-process soft memory limits for background services, a lock-free MessageQueue for all apps, and time-based garbage collection enabled by default in ART.

These changes continue Android's multi-release focus on keeping more apps warm in limited RAM while hardening surfaces that process external data. Image handling is a high-value target because users regularly open files and web content that apps do not fully control.

Platform Stability is targeted for February 2027. The major SDK release with final APIs is planned for Q2 2027. Testing during the biweekly beta drops helps surface any edge-case rendering differences before behaviors stabilize.

## Tips for Image-Heavy Apps

Prefer platform APIs (ImageDecoder, BitmapFactory, Coil, or Glide with default configuration) so your app automatically picks up future Skia improvements. Avoid embedding a private copy of libpng unless you have a specific reason, such as custom chunk handling that the platform does not expose.

For NinePatch assets, confirm that your .9.png files still stretch correctly after the switch. Most will, but density-specific variants or complex patch regions are worth a visual check on both portrait and landscape orientations.

If you process images from the network or user uploads, continue to apply your own size limits and validation. The Rust codec reduces memory-corruption risk, but it does not replace application-level checks for resource exhaustion or unexpected formats.

Monitor crash reports and rendering feedback during the beta period. Report any pixel or feature mismatches through the Android Preview issue tracker so the Skia team can address them before Platform Stability.

## Conclusion

Android 18 Beta 1's switch to a Rust PNG codec in Skia is a quiet but practical security improvement. It hardens the path that handles untrusted images while keeping the visual and feature behavior that apps already expect. Most developers will not need code changes, but a short comparison test of NinePatch, gainmap, and HDR assets is worthwhile.

Pair this check with testing of the other Beta 1 changes covered in our [Android 18 Beta 1 Developer Guide](/blog/android-18-beta-1-developer-guide/). Early feedback during the biweekly cycle helps the platform reach a stable state by February.

## Sources

- Android Developers Blog: The first beta of Android 18 (December 4, 2026)
- Android 18 release notes on developer.android.com
- Community and developer reports confirming the Rust PNG codec replacement in Skia

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/xVcMW5HE5wg"
    title="Android 18 Beta 1 Released EARLY! Everything New & First Impressions"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

Start testing your image assets on Android 18 Beta 1 today. The Rust codec is live in the platform, and the biweekly updates give you a clear window to confirm parity before Platform Stability.
