---
title: "How to Convert HEIC to JPEG with Android 18 Photo Picker"
description: "Convert HEIC photos to JPEG on the fly in Android 18 Beta 1 Photo Picker. Keep originals intact and share compatible files easily."
pubDate: 2026-12-05T17:00:00
heroImage: "https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "how-to", "pixel", "tutorials"]
noindex: false
---

Android 18 Beta 1 adds a practical tool for anyone who shoots in HEIC. Many apps and websites still reject HEIF or HEIC files. The Photo Picker now lets you convert a selected photo to JPEG without changing the original in your gallery.

This guide shows exactly how to use the new option on a Pixel running Android 18 Beta 1. You need a supported device enrolled in the Android Beta Program. See our [Android 18 Beta 1 install guide](/blog/android-18-beta-1-install-guide/) if you have not updated yet.

## Why HEIC conversion matters

Pixel cameras default to HEIC for smaller files with high quality. Banks, government forms, older email clients, and some social apps still expect JPEG. Before Android 18 you needed a third-party converter or an extra save step in Photos. The new picker option handles the conversion only for the file you share.

The original stays untouched in your library. The system creates a temporary JPEG copy, keeps key EXIF data, and hands the app a standard JPEG URI.


![Person holding a smartphone ready to share photos](https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?auto=format&fit=crop&w=800&q=80)


## Step-by-step: Use supported format in Photo Picker

1. Open the app that needs the photo (email, messaging, web form, or social). Tap the attach or upload button so the system Photo Picker appears.

2. Find the HEIC photo and open its preview. Tap the three-dot menu in the preview.

3. Select **Use supported format**. The picker converts the image to JPEG in a temporary system cache.

4. Confirm the selection. The app receives the JPEG copy. Your gallery photo remains HEIC.

If the conversion times out the picker falls back to the original file. You choose the option per photo, so apps that already handle HEIC still work normally.

## What the conversion preserves

Google’s release notes state that converted copies keep key EXIF metadata. Location is included when you share the file, subject to the app’s normal sharing rules. The original gallery item is never modified.

The JPEG lives only in the temporary cache for that share session. It is not added to your Photos library unless the receiving app saves it.


![Close-up of a smartphone camera module](https://images.unsplash.com/photo-1526222344609-ca3e80ea3b06?auto=format&fit=crop&w=800&q=80)


## Tips for reliable sharing

- Test the option first with a non-critical photo. Beta builds can still have edge cases.
- If an app rejects the file after conversion, try saving a copy in Google Photos as a fallback (open the photo, three-dot menu, Save as copy).
- For bulk conversion you still need a dedicated app or desktop tool. The picker works one photo at a time during share flows.
- Developers embedding the Photo Picker can also surface an inline camera tile; ordinary users only see the format option today.

Soft memory limits and other runtime changes in Beta 1 run in the background. They do not affect the Photo Picker steps above.

## Who can use it right now

Android 18 Beta 1 (build DP21.261120.006, API 38) is available for Pixel 7 and newer devices, including the Pixel Fold, Pixel Tablet, and the Android Emulator. Enroll at google.com/android/beta, then check for the system update. The feature appears once the device is on Beta 1.

Platform Stability is targeted for February 2027. Until then treat the beta as early software.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/YwJnud7pNjI"
    title="I Tried the Latest Android 17 QPR Beta… Android 18 Is Already Showing Up"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The **Use supported format** option removes a common friction point when sharing HEIC photos from a Pixel. You keep the efficient original and still satisfy apps that demand JPEG. After you install Android 18 Beta 1, try the three-dot menu on any HEIC preview the next time you attach a photo.

## Sources

- [Android 18 Beta 1 release notes](https://developer.android.com/about/versions/18/release-notes)
- [Android Developers blog: The first beta of Android 18](https://developer.android.com/blog/posts/the-first-beta-of-android-18)
- [Android Beta for Pixel program](https://www.google.com/android/beta)
