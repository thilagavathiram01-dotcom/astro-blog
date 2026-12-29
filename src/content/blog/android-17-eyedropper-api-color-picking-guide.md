---
title: "How to Use Android 17 EyeDropper API for Color Picking"
description: "Implement the Android 17 EyeDropper API to pick colors from any pixel without screen capture permissions. Step-by-step Kotlin guide for developers."
pubDate: 2026-12-29T16:00:00
heroImage: "https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "how-to", "developer"]
noindex: false
---

**How to Use the Android 17 EyeDropper API for Privacy-First Color Picking**

Design and photo apps often need exact colors from the screen. Before Android 17, developers relied on screen capture or media projection permissions. Those approaches required sensitive access, raised privacy concerns, and added complexity.

Android 17 introduces the EyeDropper API. It lets your app request a color from any pixel on the display. The system handles the picker UI. Your app receives only the selected color. No broad permissions are needed.

This guide shows how to implement it in Kotlin. The steps follow the official Android Developers Blog examples for Android 17 Beta 2 and the stable release.

![Smartphone displaying a colorful interface](https://images.unsplash.com/photo-1550745165-9bc0b252726f?auto=format&fit=crop&w=800&q=80)

## What the EyeDropper API does

The API uses the system-level intent `Intent.ACTION_OPEN_EYE_DROPPER`. Your app launches this intent. The user selects a pixel through the system picker. The result returns the color as an integer via `Intent.EXTRA_COLOR`.

Google described it in the Android 17 Beta 2 announcement: a system-level EyeDropper API allows your app to request a color from any pixel on the display without requiring sensitive screen capture permissions. The same description appears in the Android 17 stable release post under privacy-preserving choices.

It works on Android 17 (API 37) and higher. On earlier versions the intent will fail, so check the SDK version before launching.

## Prerequisites

- Android Studio with Android 17 SDK platform installed
- A project targeting API 37 or using a compatibility check
- Kotlin and the Activity Result API (included in modern AndroidX)

Test on an Android 17 emulator or device. The feature first appeared in Beta 2.

## Step 1: Register the activity result launcher

Use `registerForActivityResult` with `ActivityResultContracts.StartActivityForResult`. Handle the result in the callback.

```kotlin
private val eyeDropperLauncher = registerForActivityResult(
    ActivityResultContracts.StartActivityForResult()
) { result ->
    if (result.resultCode == Activity.RESULT_OK) {
        val color = result.data?.getIntExtra(Intent.EXTRA_COLOR, Color.BLACK)
        if (color != null) {
            // Apply the color, e.g. update a UI element
            updateSelectedColor(color)
        }
    }
}
```

This matches the exact pattern published on the Android Developers Blog.

## Step 2: Launch the picker

Create the intent and launch it from a button click or other user action. Add a version check.

```kotlin
fun launchColorPicker() {
    if (Build.VERSION.SDK_INT >= 37) {
        val intent = Intent(Intent.ACTION_OPEN_EYE_DROPPER)
        eyeDropperLauncher.launch(intent)
    } else {
        // Fallback for older devices
        Toast.makeText(this, "Requires Android 17", Toast.LENGTH_SHORT).show()
    }
}
```

Call `launchColorPicker()` from your UI. The system shows the picker overlay. The user taps or moves the selector to a pixel and confirms.

## Step 3: Use the returned color

The integer from `Intent.EXTRA_COLOR` is a standard ARGB color. Convert it for Compose, Views, or hex display.

```kotlin
fun updateSelectedColor(colorInt: Int) {
    val composeColor = Color(colorInt)
    // Or for hex
    val hex = String.format("#%06X", 0xFFFFFF and colorInt)
    // Update your UI
}
```

In Jetpack Compose, store the color in a `mutableStateOf` and apply it to a `Box` background or text style.

## Handling edge cases and tips

Check for a null result data. The user can cancel the picker, so the result code may not be `RESULT_OK`.

The picker works across the entire display, including system UI. It does not require your app to be in the foreground beyond launching the intent.

For apps that also target older versions, keep a fallback path. Third-party color pickers or image-based sampling still work on API 36 and below.

Google notes the feature under privacy-preserving choices alongside the new Contacts Picker. Both reduce the need for broad permissions. See related coverage of Android 17 privacy features in our post on [Android 17 app bubbles and multitasking](/blog/android-17-app-bubbles/).

![Developer working on a laptop with code](https://images.unsplash.com/photo-1581091226825-a6a2a5aee158?auto=format&fit=crop&w=800&q=80)

## Testing the implementation

1. Set your compile and target SDK to 37.
2. Run on an Android 17 emulator image.
3. Trigger the launcher and select different pixels.
4. Verify the returned integer matches expected ARGB values.
5. Test cancellation and older API behavior.

The official blog includes a short code sample identical to the one above. It confirms the intent action and extra key.

## Conclusion

The Android 17 EyeDropper API simplifies color picking. It removes the need for screen capture permissions and keeps the user in control. Implementation takes only a few lines with the Activity Result API.

Update your project to API 37, register the launcher, and launch `Intent.ACTION_OPEN_EYE_DROPPER`. Your users get a native, private color selector that works anywhere on the display.

**Sources**

- Android Developers Blog: The Second Beta of Android 17 (EyeDropper API section)
- Android Developers Blog: Android 17 is here (privacy-preserving choices)
- Official intent and extra keys as published in those posts

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/wP-RidZWEB0"
    title="Android 17 Beta 2: Everything NEW!"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
