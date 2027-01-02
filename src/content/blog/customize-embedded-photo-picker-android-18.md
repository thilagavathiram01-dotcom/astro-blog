---
title: "Customize the Embedded Photo Picker in Android 18"
description: "Step-by-step guide to new Embedded Photo Picker APIs in Android 18 for tabs, camera tile, and navigation control."
pubDate: 2027-01-02T12:00:00
heroImage: "https://images.unsplash.com/photo-1551650975-87deedd944c3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "how-to", "developer"]
noindex: false
---

Android 18 Beta 1 adds finer control over the Embedded Photo Picker. Host apps can now restrict navigation tabs, show an inline camera tile, and manage expanded-mode UI elements. These changes help you build tighter media selection flows without leaving your activity.

The Embedded Photo Picker already lets users select photos and videos continuously while your screen stays resumed. The new APIs, available through SDK Extensions 25 and later, expand that surface. You configure them through `EmbeddedPhotoPickerFeatureInfo.Builder` and related classes.

This guide shows how to apply the new options, handle callbacks, and test them. It draws from the official Android 18 release notes and platform API reference.

## Why the new controls matter

Previous versions of the embedded picker offered limited host influence over tabs and chrome. Users could always reach Photos, Collections, and Search. Android 18 lets you define the allowed set so the picker matches your app’s purpose. A messaging app might hide Search. A creative tool might emphasize Collections.

The inline camera tile brings capture into the same grid. Tapping it notifies your app through a callback so you can launch your own camera flow and return the result. Expanded-mode visibility flags let you hide the navigation or search bar when space is tight.

These options keep the same privacy model: your app receives only the URIs the user selects.

![Person holding a smartphone displaying app icons](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Set up the dependency and feature info

Add the embedded Compose artifact (or the Views equivalent) to your module:

```kotlin
implementation("androidx.photopicker:photopicker-embedded-compose:1.0.0-beta01")
```

Create the feature info object before you open the session. Use the builder to combine existing options with the new ones.

```kotlin
val featureInfo = EmbeddedPhotoPickerFeatureInfo.Builder()
    .setMaxSelectionLimit(10)
    .setOrderedSelection(true)
    .setAllowedNavigationTabs(
        setOf(
            NavigationTabConstants.NAV_TAB_PHOTOS,
            NavigationTabConstants.NAV_TAB_COLLECTIONS
        )
    )
    .setCameraButtonEnabled(true)
    .build()
```

A non-empty allowed-tabs set must include at least one of `NAV_TAB_PHOTOS` or `NAV_TAB_COLLECTIONS`. Passing only Search throws an `IllegalArgumentException` at build time. Empty sets mean no restriction.

Pass the same `featureInfo` to your `EmbeddedPhotoPicker` composable or the Views equivalent.

## Restrict and navigate tabs

`setAllowedNavigationTabs` controls both user-driven and programmatic navigation. Users see only the tabs you list. Calls to `EmbeddedPhotoPickerSession.navigateTo` succeed only for allowed tabs.

After the session starts, you can switch tabs from code:

```kotlin
session.navigateTo(NavigationTabConstants.NAV_TAB_COLLECTIONS)
```

Listen for completion:

```kotlin
override fun onNavigationCompleted(tab: Int) {
    // Update your UI or analytics
}
```

If you also set expanded-mode UI customization, keep the rules consistent. Turning the search bar on requires Search in the allowed set. Turning the navigation bar on requires both Photos and Collections.

## Add the inline camera tile

Call `setCameraButtonEnabled(true)` to place a camera tile in the media grid. The default is false.

When the user taps it, the picker invokes `EmbeddedPhotoPickerClient.onCameraButtonClicked()`. Override that method to launch your camera activity or Compose camera screen. After the user captures media, return the URI to the picker session if you want it pre-selected, or handle it entirely in your app.

The host must implement the callback when the button is enabled. Otherwise the tile appears but does nothing useful.

## Control expanded-mode bars and search status

Use `EmbeddedPhotoPickerUiCustomizationParams.Builder` for bar visibility:

```kotlin
val uiParams = EmbeddedPhotoPickerUiCustomizationParams.Builder()
    .setNavigationBarVisibleInExpandedMode(false)
    .setSearchBarVisibleInExpandedMode(true)
    .build()

featureInfoBuilder.setEmbeddedUiCustomizationParams(uiParams)
```

These flags affect only the expanded state. Collapsed (peek) mode keeps its compact layout.

To receive search availability updates, call `setSearchStatusEventsEnabled(true)` on the feature info builder. The client then receives `onSearchStatusChanged`. Use the callback to enable or disable your own search affordance.

![Developer working at a desk with a laptop and phone](https://images.unsplash.com/photo-1607799279861-4dd421887fb3?auto=format&fit=crop&w=800&q=80)

## HEIF conversion and other Photo Picker updates

Android 18 also adds an on-the-fly HEIF-to-JPEG option inside the standard Photo Picker preview. When a user previews a HEIF or HEIC image, the menu offers “Use supported format.” Selecting it produces a temporary JPEG copy with key EXIF data preserved. The original file stays unchanged. No app code is required; the picker returns a normal JPEG URI.

Continue to handle HEIF inputs where your app supports them, because conversion is optional and can time out.

## Testing tips

- Run on an Android 18 Beta device or emulator with the latest system image.
- Confirm SDK Extensions 25 or higher with `adb shell getprop ro.build.version.extensions.r` or the equivalent property.
- Test both restricted and unrestricted tab sets. Verify that `navigateTo` fails for disallowed tabs.
- Enable the camera tile and confirm `onCameraButtonClicked` fires. Return a captured URI and check that it appears selected.
- Toggle expanded-mode bars and confirm the layout matches your flags.
- Fall back to the standard Photo Picker on devices below Android 14 with Extensions 15.

If you already integrate AppFunctions or other agent features, the same continuous-selection pattern works well for media tools that agents can invoke. See our post on [adding AppFunctions to your Android app](/blog/add-appfunctions-to-android-app/).

## Conclusion

The Android 18 Embedded Photo Picker APIs give host apps precise control over tabs, camera access, and expanded chrome. Start with a restricted tab set and the camera tile if capture belongs in the same flow. Test the callbacks on a Beta device, keep the privacy contract intact, and fall back gracefully on older platforms.

The changes land through the existing Jetpack Photo Picker libraries, so most of your current integration stays the same. Update the builder calls, implement the new client methods, and ship a more focused media experience.

## Sources

- Android 18 release notes: https://developer.android.com/about/versions/18/release-notes
- Embedded Photo Picker guide: https://developer.android.com/training/data-storage/shared/photo-picker/embedded
- EmbeddedPhotoPickerFeatureInfo.Builder reference: https://developer.android.com/reference/kotlin/android/widget/photopicker/EmbeddedPhotoPickerFeatureInfo.Builder

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/UB1M8KqRpvc"
    title="Modern Android storage #Shorts"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
