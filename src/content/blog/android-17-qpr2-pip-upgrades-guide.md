---
title: "Android 17 QPR2 PiP Upgrades: Primary Actions and Overlays"
description: "How to implement redesigned Picture-in-Picture controls with primary actions and always-on overlays in Android 17 QPR2."
pubDate: 2026-12-04T15:00:00
heroImage: "https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "how-to", "developer"]
noindex: false
---

Android 17 QPR2 (SDK 37.2) landed in AOSP on December 3, 2026. One of the clearest user-facing upgrades is the redesigned Picture-in-Picture experience on phones, foldables, and tablets.

Media and video apps can now place a prominent primary action in the PiP menu and keep up to two overlay actions visible at all times. Users no longer need to tap the floating window first to reach Play/Pause or a Skip button.

This guide shows the exact APIs, version checks, and code patterns from the official Android Developers Blog so you can adopt the changes in your app.

![Person watching a video on a smartphone](https://images.unsplash.com/photo-1747572939290-50c62611ee1c?auto=format&fit=crop&w=800&q=80)

## What Changed in Picture-in-Picture

Android 17 QPR2 adds two methods to `PictureInPictureParams.Builder`:

- `setActions(List<RemoteAction> actions, RemoteAction primaryAction)` — designates one action as the prominent control that matches the modern media-player layout.
- `setOverlayActions(List<RemoteAction> overlayActions, RemoteAction primaryOverlayAction)` — keeps up to two actions (for example a Call-to-Action and Skip) continuously visible over the video without requiring a tap.

Check `Activity.getMaxNumPictureInPictureOverlayActions()` before adding overlays. Clear them with `setOverlayActions(emptyList(), null)` when playback returns to normal content.

These APIs exist only on SDK 37.2 and higher. Fall back to the classic single-argument `setActions` on earlier releases.

For related memory and process-exit work in the same release, see our guide to [declaring App Memory Budgets in Android 17 QPR2](/blog/android-17-qpr2-app-memory-budgets-guide/).

## Declare PiP Support in the Manifest

PiP is not automatic. Add the flags to the activity that hosts video:

```xml
<activity
    android:name=".VideoActivity"
    android:supportsPictureInPicture="true"
    android:configChanges="screenSize|smallestScreenSize|screenLayout|orientation"
    android:resizeableActivity="true" />
```

Without `supportsPictureInPicture="true"` the system ignores enter requests. The configChanges attributes prevent an unnecessary activity restart when the window shrinks.

## Build Primary and Overlay Actions

Create `RemoteAction` objects with icons, titles, and `PendingIntent`s. Then pass them to the builder only after confirming the device runs QPR2.

```kotlin
import android.app.PictureInPictureParams
import android.app.RemoteAction
import android.graphics.drawable.Icon
import android.os.Build

val primaryAction = RemoteAction(
    Icon.createWithResource(context, R.drawable.ic_pause),
    "Pause",
    "Pause playback",
    pausePendingIntent
)

val prevAction = RemoteAction(/* previous */)
val nextAction = RemoteAction(/* next */)
val ctaAction = RemoteAction(/* call to action */)
val skipAction = RemoteAction(/* skip */)

val pipBuilder = PictureInPictureParams.Builder()

if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.BAKLAVA &&
    Build.VERSION.SDK_INT_FULL >= Build.VERSION_CODES_FULL.CINNAMON_BUN_2) {

    // Prominent primary action in the redesigned menu
    pipBuilder.setActions(
        listOf(prevAction, primaryAction, nextAction),
        primaryAction
    )

    // Persistent overlay controls visible without a tap
    if (maxNumPictureInPictureOverlayActions > 0) {
        pipBuilder.setOverlayActions(
            listOf(ctaAction, skipAction),
            ctaAction
        )
    }
} else {
    // Classic path for older devices
    pipBuilder.setActions(listOf(prevAction, primaryAction, nextAction))
}

setPictureInPictureParams(pipBuilder.build())
```

Call `setPictureInPictureParams` whenever the set of actions changes (play becomes pause, ad starts, etc.). Enter PiP with `enterPictureInPictureMode(params)` or enable auto-enter via `setAutoEnterEnabled(true)` on Android 12+.

![Developer working on a laptop with code](https://images.unsplash.com/photo-1551650975-87deedd944c3?auto=format&fit=crop&w=800&q=80)

## Practical Tips

- Limit overlay actions to the documented maximum. Extra items are truncated.
- Update the primary action immediately when playback state changes so the menu never shows a stale icon.
- Clear overlays as soon as standard content resumes. Leaving a Skip button visible after an ad ends confuses users.
- Test on a physical Pixel running QPR2 and on an emulator image. Foldables and tablets receive the same redesign.
- Combine with the new backdrop-blur APIs in QPR2 if you want frosted-glass controls over video.
- Measure jank with the new `SurfaceView.registerOnJankDataListener` if your renderer is custom.

## Sources

- [Android 17 QPR2 is live in AOSP](https://developer.android.com/blog/posts/android-17-qpr-2-is-live-in-aosp) — Android Developers Blog, December 3, 2026
- [Picture-in-picture documentation](https://developer.android.com/develop/ui/views/picture-in-picture) — Android Developers

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/_CDxUCHaQWM"
    title="How to Implement a Floating Window in Android (Picture-in-Picture Mode) - Android Studio Tutorial"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

Adopting the primary-action and overlay APIs keeps your PiP controls aligned with the system media layout and removes an extra tap for the most common actions. Ship the version-gated code above and test on QPR2 devices to give users the updated experience.
