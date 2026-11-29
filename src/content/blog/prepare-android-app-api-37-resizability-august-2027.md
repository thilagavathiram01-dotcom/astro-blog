---
title: "Prepare Android Apps for API 37 Resizability by Aug 2027"
description: "How to update your Android app for API level 37 by August 2027. Handle removed orientation and resizability opt-outs on large screens with testing and layout tips."
pubDate: 2026-11-29T19:00:00
heroImage: "https://images.unsplash.com/photo-1784969330482-edd995d4edec?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "how-to", "developer"]
noindex: false
---

Google Play requires new apps and updates to target API level 37 (Android 17) starting August 2027. When you hit that target, the temporary opt-out for orientation and resizability restrictions on large screens disappears.<grok type="render_inline_citation" citation_id="257" />

Apps must then run full-screen and adapt to any window size on devices with a smallest width of 600 dp or more. That covers tablets, foldable inner displays, desktop windowing, and connected displays. Phone-sized outer screens and games remain unaffected.<grok type="render_inline_citation" citation_id="257" />

Start testing now so the August deadline does not force last-minute fixes.

## What changes when you target API 37

On large screens the system ignores these manifest attributes and runtime calls:

- `android:screenOrientation` values that lock to portrait or landscape
- `Activity.setRequestedOrientation()` with the same locked values
- `android:resizeableActivity="false"`
- `android:minAspectRatio` and `android:maxAspectRatio`

Users can still override aspect ratio per app in system settings. Your code no longer controls the restriction.<grok type="render_inline_citation" citation_id="257" />

Configuration changes (rotation, fold, resize, multi-window) become more frequent. Preserve scroll position, form input, and media playback state or the experience breaks.

## Step 1: Audit and remove locks

Open every `AndroidManifest.xml` and activity that sets orientation or resizeable flags. Delete or comment the restrictions. Then run the app on a resizable emulator.

In Android Studio open Device Manager and create or edit a Pixel Tablet or Foldable (1:1 and 4:3) profile. Enable the resizable window option. Drag the window corners and rotate the device while the app is running.

Watch for:

- Content cut off at the bottom or sides
- Buttons that move off-screen
- Camera previews that stretch or rotate incorrectly
- State that resets after a size change

If you still target API 36, enable the `UNIVERSAL_RESIZABLE_BY_DEFAULT` compatibility flag to preview the behavior early.<grok type="render_inline_citation" citation_id="257" />

![Person holding open foldable phone with dual-pane music app](https://images.unsplash.com/photo-1722151164124-3b289efef207?auto=format&fit=crop&w=800&q=80)

## Step 2: Fix common layout problems

Stretched UI is the most frequent failure. On a phone a full-width button looks fine. On a tablet in landscape the same button becomes a long bar.

In Compose limit width with `Modifier.widthIn(max = 600.dp)` on root columns or cards. Pair it with `fillMaxWidth()` so the element still grows on smaller windows.

Add scrolling when content may not fit:

```kotlin
Column(
    modifier = Modifier
        .fillMaxSize()
        .verticalScroll(rememberScrollState())
) {
    // content
}
```

For camera previews switch to CameraX `PreviewView`. It handles sensor orientation, rotation, and scaling automatically. If you must stay on Camera2, use window metrics instead of screen size and recompute transforms on every configuration change.<grok type="render_inline_citation" citation_id="257" />

See also the earlier guide on [adaptive layouts with MediaQuery in Jetpack Compose](/blog/adaptive-layouts-mediaquery-jetpack-compose-guide/).

## Step 3: Preserve state across resizes

By default an activity is destroyed and recreated on configuration change. Forms clear and lists jump to the top.

In Compose use `rememberSaveable` for simple values and ViewModel for complex state. For lists and text fields the framework restores position when you use the standard APIs.

Test by rotating, folding, and resizing while a form is half-filled and a video is playing. Confirm the text stays, the scroll position holds, and playback resumes at the same point.

## Step 4: Test the full matrix

Cover these configurations before you raise `targetSdk`:

1. Foldable inner 1:1 and 4:3 in both orientations
2. Tablet in portrait and landscape
3. Split-screen with another app
4. Desktop windowing mode (drag to different sizes)
5. Connected external display if available

Use the Android Device Streaming feature in Studio or physical devices. Capture screenshots for Play Console while you test; the same emulator profiles satisfy the foldable screenshot requirements that become mandatory in April 2027.<grok type="render_inline_citation" citation_id="145" />

![Foldable phone standing open showing weather UI](https://images.unsplash.com/photo-1793616216747-9676df5d2135?auto=format&fit=crop&w=800&q=80)

## Tools that speed the work

- Compose UI Check audits layouts and suggests adaptive fixes
- DeviceConfigurationOverride lets tests force specific window sizes
- The adaptive Android skill in Android Studio or CLI can propose NavigationSuiteScaffold and multi-pane changes
- Window size classes from Material 3 Adaptive decide when to switch navigation bar to rail or single pane to list-detail

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/J64Lc6F7lXk"
    title="Make your app adaptive for Android 17"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Timeline and best practices

- Now through mid-2027: remove locks, add width constraints, preserve state, and test on resizable emulators.
- April 2027: Tier 3 adaptive ready quality becomes the baseline for foldables on Play; upload three foldable screenshots.
- August 2027: target API 37 is required for new apps and updates. Opt-out is gone.

Do not wait for the deadline. Apps that already target API 36 and opted out will suddenly become resizable the moment you raise the target. Fix the layouts first, then bump the SDK.

Games that set `android:appCategory="game"` are exempt from the large-screen restrictions. Most other apps are not.

## Conclusion

Targeting API level 37 removes the last escape hatch for fixed orientation and aspect ratio on large screens. The work is straightforward once you treat window size as variable: constrain widths, scroll long content, use CameraX, and restore state.

Test on the resizable emulator this week. The August 2027 Play requirement arrives faster than it looks, and the same changes also prepare you for the April foldable quality rules.

## Sources

- [Prepare your app for the resizability and orientation changes in Android 17](https://android-developers.googleblog.com/2026/02/prepare-your-app-for-resizability-and.html)
- [Adaptive app quality guidelines](https://developer.android.com/docs/quality-guidelines/adaptive-app-quality)
- [Elevating apps: New adaptive quality standards on Google Play](https://developer.android.com/blog/posts/google-play-adaptive-quality-standards)
- [Make your app adaptive for Android 17 (YouTube)](https://www.youtube.com/watch?v=J64Lc6F7lXk)
