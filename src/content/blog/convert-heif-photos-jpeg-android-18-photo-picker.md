---
title: "How to Convert HEIF Photos to JPEG in Android 18 Photo Picker"
description: "Convert HEIF or HEIC photos to JPEG directly in Android 18's Photo Picker. Step-by-step for Pixel users on Beta 1 and Beta 2."
pubDate: 2026-12-28T14:00:00
heroImage: "https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "how-to", "pixel", "tutorials"]
noindex: false
---

Android 18 Beta adds a practical fix for a common photo-sharing problem. Many modern phones save images in HEIF or HEIC format for smaller file sizes and better quality. Some apps and websites still reject those files. The system Photo Picker now lets you convert a selected photo to JPEG on the spot.

This guide shows exactly how to use the option on a Pixel running Android 18 Beta 1 or Beta 2. The original photo stays untouched. A temporary JPEG copy goes to the app that needs it, and key EXIF data travels with it.

## Why HEIF Causes Sharing Problems

HEIF (High Efficiency Image Format) and its HEIC brand deliver better quality at roughly half the size of a comparable JPEG. Pixel, iPhone, and many other cameras use it by default. Older websites, email clients, form uploads, and some Android apps still expect only JPEG.

Previously you needed a third-party converter or had to change the camera setting permanently. Android 18 handles the conversion only for the current share or upload. The gallery copy remains HEIF.

![Close-up of a smartphone camera module](https://images.unsplash.com/photo-1601784551446-20c9e07cdbdb?auto=format&fit=crop&w=800&q=80)

## Requirements

- Pixel 7 or newer running Android 18 Beta 1 (build DP21.261120.006 or later) or Beta 2 (DP21.261204.009)
- The system Photo Picker (the one that appears when an app asks you to choose a photo)
- A HEIF or HEIC photo already in your gallery

If you are not yet on the beta, see our [Android 18 Beta 2 install guide](/blog/android-18-beta-2-install-fixes-guide/) for enrollment steps and the list of supported devices.

## Step-by-Step: Convert a HEIF Photo

1. Open the app that needs the photo (email, messaging, web form, or another app).
2. Tap the button that opens the system photo picker.
3. Browse or search until you find the HEIF photo you want to share.
4. Tap the photo once so it opens in the preview view.
5. Tap the three-dot menu (or overflow menu) in the top-right corner of the preview.
6. Select **Use supported format**.
7. Confirm the selection if prompted. Android creates a temporary JPEG copy and hands it to the requesting app.

The original HEIF file stays in your gallery. The JPEG lives only in a temporary cache for this transfer. Location data and other major EXIF fields are preserved when you have allowed location sharing.

If the menu item does not appear, the app already accepts HEIF or the photo is already JPEG. Try a different photo or a different app to confirm the option is present on your build.

## What Happens to the Converted File

The temporary JPEG is stored in the device cache. It is not added to your permanent gallery. Once the receiving app finishes with it, the system can discard the copy. This keeps storage use low and avoids duplicate files.

If the conversion times out or fails, the picker falls back to the original HEIF file. In that case you may still need an external converter for that particular upload.

![Collection of printed and digital photographs](https://images.unsplash.com/photo-1526738549149-8e07eca6c147?auto=format&fit=crop&w=800&q=80)

## Additional Photo Picker Changes

Android 18 Beta 1 also added an optional camera tile inside embedded Photo Picker sessions. Apps that support it can show a camera button so you can take a new photo without leaving the picker. Whether you see the tile depends on the app developer enabling the new API.

These changes sit alongside other Beta 1 work such as per-process soft memory limits for background services. The Photo Picker updates are the ones most visible to everyday users.

## Tips for Reliable Conversions

- Use the option only when the receiving app or site rejects the HEIF file. Keeping the original format saves space when the destination supports it.
- Confirm location permission if you want GPS data in the JPEG. The system copies major EXIF fields only when sharing is allowed.
- Restart the phone after installing a new beta build if the menu item is missing. Some features roll out gradually.
- Test with a small photo first. Large HEIF files take a moment to convert.
- If you share many photos, consider setting the camera to JPEG permanently under Camera settings > Advanced > Format until the destination apps catch up.

## Developer Notes

Host apps can control navigation tabs and request the camera tile through the Embedded Photo Picker APIs introduced in Android 18. The conversion itself is handled by the system picker when the user chooses “Use supported format.” Apps do not need to implement their own HEIF-to-JPEG logic for this path.

For full API details see the Android Developers blog post announcing Beta 1.

## Watch the Beta 2 Overview

This video walks through the Android 18 Beta 2 release and the features that reached more testers after the initial drop:

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/xB1ANvuaj2Q"
    title="Android 18 Beta 2 Is HERE! Google Adds MORE New Features!"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The “Use supported format” option in Android 18’s Photo Picker removes a frequent friction point when sharing modern camera photos. Pixel users on the current beta builds can convert HEIF or HEIC images to JPEG for a single transfer without changing camera settings or installing extra apps. The original stays intact and major metadata is preserved.

Enroll in the Android Beta Program if you want to try it on a supported Pixel today. The same capability is expected to reach the stable Android 18 release planned for the second quarter of 2027.

## Sources

- [The first beta of Android 18](https://developer.android.com/blog/posts/the-first-beta-of-android-18) — Android Developers Blog, 4 December 2026
- [Android 18 release notes](https://developer.android.com/about/versions/18) — Android Developers
- [9to5Google coverage of Android 18 Beta features](https://9to5google.com/2026/12/15/android-18-beta-features-rollout/) — 15 December 2026
