---
title: "Android 18 Embedded Photo Picker: Camera Tile and Tabs Guide"
description: "Customize Android 18 Embedded Photo Picker with inline camera tile, restricted navigation tabs, and UI controls using Jetpack APIs."
pubDate: 2026-12-05T14:00:00
heroImage: "https://images.unsplash.com/photo-1652772213091-571b69abc51a?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "how-to", "developer"]
noindex: false
---

Android 18 Beta 1 adds precise controls for the Embedded Photo Picker. Developers can now restrict navigation tabs, show or hide bars in expanded mode, and place an inline camera tile directly in the media grid.

These APIs live in `android.widget.photopicker` and work with the Jetpack Photo Picker library. They give host apps finer control without leaving the privacy and security model of the system picker.

![Person holding a smartphone to take a landscape photo](https://images.unsplash.com/photo-1652772213091-571b69abc51a?auto=format&fit=crop&w=800&q=80)

## What the Embedded Photo Picker already does

The embedded version renders the system photo picker inside your app’s UI via a SurfaceView. Users stay in your activity while selecting photos or videos from local storage or a cloud provider. Your app receives only the URIs the user chooses.

It requires Android 14 (API 34) or higher with SDK Extensions 15+. The Jetpack libraries simplify integration for both Compose and Views.

Add the dependency:

```kotlin
implementation("androidx.photopicker:photopicker-compose:1.0.0-alpha01")
// or photopicker:1.0.0-alpha01 for Views
```

## New Android 18 controls

Beta 1 expands three areas.

**Restricted and programmatic tab navigation.** Use `EmbeddedPhotoPickerFeatureInfo.Builder.setAllowedNavigationTabs` with constants from `NavigationTabConstants`: `NAV_TAB_PHOTOS`, `NAV_TAB_COLLECTIONS`, and `NAV_TAB_SEARCH`. Only listed tabs appear. Call `EmbeddedPhotoPickerSession.navigateTo` to jump to an allowed tab and listen via `EmbeddedPhotoPickerClient.onNavigationCompleted`.

**Expanded-mode bar visibility.** On `EmbeddedPhotoPickerUiCustomizationParams.Builder` set `setNavigationBarVisibleInExpandedMode` and `setSearchBarVisibleInExpandedMode` to true or false.

**Inline camera tile.** Call `setCameraButtonEnabled(true)` on the feature info builder. The picker shows a camera tile in the grid. Handle the click in `onCameraButtonClicked`. Optionally enable search status updates with `setSearchStatusEventsEnabled` and `onSearchStatusChanged`.

These sit alongside existing options such as accent color, max selection limit, ordered selection, and MIME type filters.

![Close-up of a smartphone camera lens array](https://images.unsplash.com/photo-1777013211433-689cef726241?auto=format&fit=crop&w=800&q=80)

## Step-by-step: Configure tabs and camera tile in Compose

1. Create UI customization params.

```kotlin
val uiParams = EmbeddedPhotoPickerUiCustomizationParams.Builder()
    .setNavigationBarVisibleInExpandedMode(true)
    .setSearchBarVisibleInExpandedMode(false)
    .build()
```

2. Build feature info that limits tabs and enables the camera button.

```kotlin
val featureInfo = EmbeddedPhotoPickerFeatureInfo.Builder()
    .setAllowedNavigationTabs(
        setOf(
            NavigationTabConstants.NAV_TAB_PHOTOS,
            NavigationTabConstants.NAV_TAB_COLLECTIONS
        )
    )
    .setEmbeddedUiCustomizationParams(uiParams)
    .setCameraButtonEnabled(true)
    .setMaxSelectionLimit(5)
    .build()
```

3. Place the picker in your composable and wire callbacks.

```kotlin
@Composable
fun CustomEmbeddedPicker() {
    val state = rememberEmbeddedPhotoPickerState()
    var selected by remember { mutableStateOf(emptyList<Uri>()) }

    EmbeddedPhotoPicker(
        state = state,
        embeddedPhotoPickerFeatureInfo = featureInfo,
        onUriGranted = { uris -> selected += uris },
        onUriRevoked = { uris -> selected -= uris },
        onSelectionComplete = { /* hide or proceed */ },
        // Handle camera and navigation in the client implementation
    )
}
```

Implement `EmbeddedPhotoPickerClient` methods for `onCameraButtonClicked` (launch your camera intent or CameraX flow) and `onNavigationCompleted`.

For Views, obtain an `EmbeddedPhotoPickerView`, attach a state change listener, and pass the same feature info when opening the session.

## Handling the camera tile

When the user taps the inline camera tile the system calls `onCameraButtonClicked`. Your app launches the camera, receives the captured URI, and can add it to the selection or pass it back to the picker session if supported.

Keep the capture flow inside your activity so the picker surface remains valid. Test on a device running Android 18 Beta 1 or an emulator with the latest system image.

## Tips for production use

- Always declare the required `<queries>` intent for the embedded service in your manifest.
- Respect the privacy model: the picker surface cannot be drawn over by your app.
- Combine with the existing HEIF-to-JPEG conversion option that appears in the classic Photo Picker preview menu on Android 18. See our earlier guide on [converting HEIC to JPEG with the Android 18 Photo Picker](/blog/how-to-convert-heic-jpeg-android-18-photo-picker/).
- Fall back to the classic picker or `ACTION_OPEN_DOCUMENT` on devices below the extension requirement.
- Test tab restrictions thoroughly; users and your own `navigateTo` calls can only reach allowed tabs.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/i1AOR73LNXI"
    title="Jetpack Compose Photo Picker Tutorial – Pick Images & Videos Safely"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Android 18 Beta 1 turns the Embedded Photo Picker into a more flexible component. Restrict tabs to match your app’s purpose, hide unnecessary bars, and drop a camera tile into the grid so users can capture and select without leaving the picker.

Start with the Jetpack Compose library, apply the new builders, and handle the camera callback. The official documentation on the first beta of Android 18 and the embedded photo picker page contain the full API details.

Sources:
- https://developer.android.com/blog/posts/the-first-beta-of-android-18
- https://developer.android.com/training/data-storage/shared/photo-picker/embedded
- https://developer.android.com/blog/posts/the-embedded-photo-picker
