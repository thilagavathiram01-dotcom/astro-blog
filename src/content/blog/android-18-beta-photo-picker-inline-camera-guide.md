---
title: "Android 18 Beta Photo Picker: Add Inline Camera Tile"
description: "Guide to Android 18 Beta Photo Picker updates: inline camera tile, custom navigation tabs, and HEIC to JPEG conversion for developers."
pubDate: 2026-12-26T19:00:00
heroImage: "https://images.unsplash.com/photo-1777013211433-689cef726241?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "how-to", "developer"]
noindex: false
---

Android 18 Beta 1 adds practical controls to the Photo Picker that help apps capture new images and share existing ones with fewer steps. Developers can place an inline camera tile inside the picker grid, restrict which navigation tabs appear, and let users convert HEIC files to JPEG before sharing.

These changes sit alongside soft memory limits and other platform updates. They give apps tighter integration without weakening the privacy model that limits access to only the media the user selects.

![Close-up of a smartphone camera lens system](https://images.unsplash.com/photo-1777013211433-689cef726241?auto=format&fit=crop&w=800&q=80)

## What Changed in the Photo Picker

Google released Android 18 Beta 1 on December 4, 2026. The official developer blog lists new capabilities in Photo Picker including an inline camera tile. Additional APIs let host apps control navigation tabs and receive search status updates.

The embedded Photo Picker already runs inside an app's UI on supported devices. Android 18 adds the option to show a camera button tile directly in the media grid. When the user taps it, the app receives a callback and can launch its own camera flow.

Apps can also limit the visible tabs to Photos, Collections, or Search. Navigation calls let the host jump to an allowed tab programmatically. Search status callbacks report when the user starts or finishes a search.

HEIC and HEIF images gain a conversion path. If the receiving app does not support those formats, the picker preview menu offers a "Use supported format" option. The system creates a temporary JPEG copy, keeps the original file, and preserves key EXIF data when location sharing is allowed.

## Enable the Inline Camera Tile

The inline camera tile works with the embedded Photo Picker. Add the latest Jetpack Photo Picker libraries to your project, then configure the session builder.

First, include the dependency:

```
implementation("androidx.photopicker:photopicker-embedded-compose:1.0.0-alpha01")
```

In your Compose code, set the camera button when building the feature info:

```
val featureInfo = EmbeddedPhotoPickerFeatureInfo.Builder()
    .setCameraButtonEnabled(true)
    .build()
```

Implement the client callback:

```
override fun onCameraButtonClicked() {
    // Launch your camera activity or intent
    startCameraCapture()
}
```

The tile appears in the grid once the session starts. The picker itself does not capture the image; it only signals the host app. This keeps the privacy boundary intact because the system never hands the camera feed to the picker process.

Test on an Android 18 Beta device or emulator. The feature requires Android 14 or higher with the required SDK extensions for the embedded picker, plus the Android 18 Beta runtime for the new flag.

![Smartphone screen showing app icons with notification badges](https://images.unsplash.com/photo-1787834564376-baaeaa7e44d5?auto=format&fit=crop&w=800&q=80)

## Control Navigation Tabs

Host apps can restrict which tabs users see. Use the builder to allow only specific tabs:

```
.setAllowedNavigationTabs(
    listOf(
        NavigationTabConstants.NAV_TAB_PHOTOS,
        NavigationTabConstants.NAV_TAB_SEARCH
    )
)
```

Call `navigateTo()` on the session to jump to an allowed tab. Listen for `onNavigationCompleted()` to confirm the change. This helps apps that only need recent photos or a search box and want to hide Collections.

Search status events are optional. Enable them with `setSearchStatusEventsEnabled(true)` and handle `onSearchStatusChanged()` to update your own UI while the user types.

These controls stay inside the system-rendered surface. The app cannot overlay or draw on the picker content, preserving the same security model as earlier Photo Picker releases.

## Convert HEIC Images on Share

Many cameras default to HEIC for smaller files. Some apps still expect JPEG. Android 18 adds a conversion option in the picker preview menu.

When a user selects a HEIC image and the target app does not declare support, the menu shows "Use supported format." Choosing it creates a temporary JPEG in the system cache. The original file remains unchanged. Location and other key EXIF tags transfer when the user has permitted location sharing.

If conversion times out, the picker falls back to the original file. Developers do not need extra code for this path; the system handles it when the picker is used.

## Tips for Developers

- Update to the latest Android 18 Beta system image and test on a physical Pixel if possible. Emulator images lag the full feature set.
- Keep the embedded picker for continuous selection inside your activity. Fall back to the standard modal picker on older devices.
- Handle the camera callback quickly so the user does not see a delay after tapping the tile.
- Declare MIME types your app accepts. This influences whether the conversion option appears.
- Pair the new picker controls with memory-aware background work. Soft limits in Android 18 can reclaim pages while a service runs. See our [Android 18 soft memory limits guide](/blog/android-18-soft-memory-limits-developer-guide/) for testing steps.

## Watch the Beta Overview

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/xVcMW5HE5wg"
    title="Android 18 Beta 1 Released EARLY! Everything New & First Impressions"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Android 18 Beta 1 gives the Photo Picker an inline camera tile, tighter navigation control, and a simple HEIC-to-JPEG path. These updates reduce friction for users who want to capture or share media without leaving the current screen.

Enroll a test device in the Android Beta program and try the new flags in your embedded picker session. The same privacy guarantees remain: the app only receives the media the user explicitly selects.

## Sources

- [The first beta of Android 18](https://developer.android.com/blog/posts/the-first-beta-of-android-18) — Android Developers Blog, December 4, 2026
- [About the photo picker](https://developer.android.com/training/data-storage/shared/photo-picker) — Android Developers
