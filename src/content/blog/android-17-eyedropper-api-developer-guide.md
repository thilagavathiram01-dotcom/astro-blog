---
title: "Android 17 EyeDropper API: Pick Colors Without Permissions"
description: "Use the Android 17 EyeDropper API to sample any screen pixel color safely with zero permissions. Full Kotlin Compose code and tips."
pubDate: 2026-12-27T10:00:00
heroImage: "https://images.unsplash.com/photo-1760900051041-90417b9c110e?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "developer", "how-to"]
noindex: false
---

Android 17 introduces a privacy-first EyeDropper API that lets apps request a color from any pixel on the display. Your app never captures the screen. The system handles the overlay, magnifier, and pixel sampling, then returns only the selected color.

This replaces earlier workarounds that required MEDIA_PROJECTION or screen-capture permissions. Design tools, photo editors, and theme builders can now offer precise color picking without asking users for broad access.

![Android phone showing home screen icons](https://images.unsplash.com/photo-1760900051041-90417b9c110e?auto=format&fit=crop&w=800&q=80)

## Why the EyeDropper API Matters

Before Android 17 (API 37), apps that needed to sample colors from the screen faced two bad options. They could request screen-capture permissions, which users often reject, or build custom overlays that still required elevated access.

The new API uses Intent.ACTION_OPEN_EYE_DROPPER. The system launches a magnifier UI. The user taps or moves the selector to a pixel. Android returns the color as an integer extra named Intent.EXTRA_COLOR. No other screen data leaves the system.

Google documented this in the second beta of Android 17. The feature appears in the platform stability builds and the final Android 17 release notes under privacy-preserving choices.

## How to Launch the EyeDropper

Register an ActivityResult launcher in your Activity or Compose function. Check the result code, then read the color extra.

```kotlin
val eyeDropperLauncher = registerForActivityResult(
    ActivityResultContracts.StartActivityForResult()
) { result ->
    if (result.resultCode == Activity.RESULT_OK) {
        val color = result.data?.getIntExtra(Intent.EXTRA_COLOR, Color.BLACK)
        // Apply the color
    }
}

fun launchColorPicker() {
    val intent = Intent(Intent.ACTION_OPEN_EYE_DROPPER)
    eyeDropperLauncher.launch(intent)
}
```

Call launchColorPicker() from a button. The system UI appears over the current screen. When the user confirms, your callback receives the packed ARGB integer.

## Compose Integration

In Jetpack Compose, use rememberLauncherForActivityResult. Guard the button so it only enables on Android 17 or higher.

```kotlin
@Composable
fun EyeDropperButton(onColorPicked: (Int) -> Unit) {
    val launcher = rememberLauncherForActivityResult(
        ActivityResultContracts.StartActivityForResult()
    ) { result ->
        if (result.resultCode == Activity.RESULT_OK) {
            val color = result.data?.getIntExtra(Intent.EXTRA_COLOR, Color.BLACK)
            color?.let { onColorPicked(it) }
        }
    }

    Button(
        onClick = {
            val intent = Intent(Intent.ACTION_OPEN_EYE_DROPPER)
            launcher.launch(intent)
        },
        enabled = Build.VERSION.SDK_INT >= 37
    ) {
        Text("Pick Color from Screen")
    }
}
```

Store the returned color in a mutableStateOf and apply it to a preview box or theme. Convert the integer with Color(color) for Compose Color objects or Color.valueOf for older APIs.

![Developer holding smartphone with code on screen](https://images.unsplash.com/photo-1757165792338-b4e8a88ae1c7?auto=format&fit=crop&w=800&q=80)

## Handling Older Devices

The EyeDropper API requires Android 17. On earlier versions, fall back to an in-app color picker or a library. Check Build.VERSION.SDK_INT >= 37 before launching the intent. You can also test the codename during beta:

```kotlin
val isAvailable = Build.VERSION.SDK_INT >= 37 ||
    Build.VERSION.CODENAME.equals("CinnamonBun", ignoreCase = true)
```

Provide a clear message when the feature is unavailable so users understand why the button is disabled.

## Tips for Production Use

- Always handle RESULT_CANCELED. Users can dismiss the picker without selecting a color.
- Cache the last picked color so the UI stays consistent across configuration changes.
- Pair the API with your existing theme system. Apply the color only to accents or specific elements.
- Test on foldables and multi-display setups. The system handles the overlay, but verify the returned color matches the visible pixel.
- Combine with the new Contacts Picker if your app also needs privacy-preserving contact access. See our [Android 17 Contacts Picker guide](/blog/android-17-contact-picker/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/fCZ2MX5jmhk"
    title="Android 17 is getting a COLOR PICKER!"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- Android Developers Blog: The Second Beta of Android 17 (February 2026) — official EyeDropper snippet and description.
- Android Developers Blog: Android 17 is here — confirmation under privacy-preserving choices.
- Intent.ACTION_OPEN_EYE_DROPPER and Intent.EXTRA_COLOR documented in the Android 17 API reference.
