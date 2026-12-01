---
title: "How Android Developers Prepare for Play Adaptive Quality Tier 3 by 2027"
description: "Android developers must meet Google Play Tier 3 adaptive quality for foldables by April 2027. Steps, checklist, screenshots, and code tips."
pubDate: 2026-12-01T14:00:00
heroImage: "https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "how-to", "developer"]
noindex: false
---

Google Play is making adaptive support for foldables a hard requirement. Starting April 2027, apps must meet at least Tier 3 of the Android adaptive app quality guidelines or they can no longer publish or update on the store. Existing un-updated apps stay downloadable, but new submissions and updates will be blocked if they fall short.

This change targets the growing base of premium foldable devices. Google notes more than 580 million large-screen Android devices are already in users’ hands. Users expect apps to fill the screen cleanly when they unfold a phone and to keep their place across rotation, folding, and multi-window use.

## What Tier 3 actually requires

Tier 3 is called “Adaptive ready.” It is the baseline. Apps must:

- Fill the available display area without letterboxing or compatibility mode.
- Preserve state (scroll position, text input, media playback) during rotation, folding/unfolding, and resizing.
- Support multi-window environments.

Higher tiers exist. Tier 2 adds responsive multi-pane layouts and basic external input support (keyboard, mouse, trackpad, stylus). Tier 1 covers differentiated experiences such as tabletop and book postures, camera continuity, and interactive picture-in-picture. Google says the framework will later expand to tablets, Googlebooks, and Android XR, so Tier 3 is the floor, not the ceiling.

Apps that already meet Tier 2 or Tier 1 can apply for badging and enhanced merchandising right now.

## Key dates

| When | Requirement |
|------|-------------|
| November 2026 | Foldable screenshots can be uploaded in Play Console. Tier 2/1 apps can apply for badging. |
| April 2027 | New apps and updates must include 3 foldable screenshots + 2 phone screenshots. Tier 3 becomes mandatory for standard apps. |
| August 2027 | New and updated apps must target API level 37 (Android 17), which removes opt-outs for orientation and resizability locks on large screens. |

Games follow a similar path but get until August 2027 for their Tier 3 baseline.

## Step-by-step preparation

### 1. Audit your manifest and layout locks

Remove or conditionalize fixed orientation and non-resizable flags. On large screens (especially after targeting API 37), the system already ignores many of these restrictions. Test both the folded outer screen and the unfolded inner screen.

Common problem areas:
- `android:screenOrientation="portrait"` on activities
- `android:resizeableActivity="false"`
- Hard-coded widths or heights that assume phone dimensions

### 2. Preserve state across configuration changes

Users fold and unfold mid-task. Scroll position, typed text, and media must survive. Use `ViewModel` + `SavedStateHandle` or Compose state that survives process recreation. For media, rely on `MediaSession` or proper lifecycle handling so playback continues or restores cleanly.

### 3. Adopt adaptive layouts

Jetpack Compose makes this straightforward with `WindowSizeClass` and adaptive components. A simple list-detail pattern works on both phone and unfolded foldable:

```kotlin
@Composable
fun AdaptiveListDetail(
    windowSizeClass: WindowSizeClass,
    items: List<Item>,
    selected: Item?
) {
    if (windowSizeClass.widthSizeClass == WindowWidthSizeClass.Compact) {
        // Phone or folded: single pane
        ListScreen(items)
    } else {
        // Expanded / foldable unfolded: two panes
        Row {
            ListScreen(items, Modifier.weight(1f))
            DetailScreen(selected, Modifier.weight(2f))
        }
    }
}
```

Use the official Adaptive app quality guidelines and the Jetpack Compose adaptive skill for more patterns.

![Adaptive layout on a large screen](https://images.unsplash.com/photo-1551650975-87deedd944c3?auto=format&fit=crop&w=800&q=80)

### 4. Test on the right form factors

Google lists specific emulator profiles that satisfy the requirements:

- Foldable (1:1 inner display)
- Foldable (4:3 inner display)
- Medium tablet and larger

Use Android Emulator, physical devices, or Android Device Streaming. Capture screenshots from these profiles; emulator captures are accepted for Play Console.

Verify:
- Full-screen without letterboxing
- State continuity when folding/unfolding or rotating
- Multi-window (split-screen) works without crashes or clipped UI

### 5. Prepare foldable screenshots

Starting April 2027 you need three foldable screenshots in addition to the two standard phone ones. Recommended coverage:

- At least one 1:1 unfolded inner screen (e.g., Galaxy Z Fold8 Ultra or Pixel 11 Pro Fold style)
- At least one 4:3 unfolded inner screen plus a 10:16 portrait folded outer screen (Galaxy Z Fold8 style)
- Optional landscape variants

Upload under **Grow > Store presence > Store listings** in Play Console. Screenshots from the matching emulator profiles are compliant.

![Developer testing on multiple devices](https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=800&q=80)

## Practical tips

- Start with the checklist in the official Adaptive app quality guidelines (Tier 3 section). Focus on critical user journeys first.
- Use window size classes instead of physical device type or orientation to drive layout decisions.
- For existing View-based apps, `ConstraintLayout` + `WindowMetrics` or migrating key screens to Compose both work. Incremental is fine.
- Target API 37 early if you can. It removes the temporary opt-out for orientation/resizability on large screens, so you will need adaptive behavior anyway.
- Apps that reach Tier 2 or Tier 1 can already apply for the Google Play large-screen badge and better merchandising.

## Watch: building adaptive Android apps

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/SGTkTKX7qq4"
    title="Scale your app for every screen with Compose"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Next steps

1. Review the full Adaptive app quality guidelines and the November 2026 Play announcement.
2. Audit one critical flow for letterboxing and state loss on a foldable emulator.
3. Capture and upload the three foldable screenshots now (they are already accepted).
4. Plan the API 37 target for mid-2027.

Related reading on the blog: [Adaptive Glance widgets for phone, Wear, and Auto](/blog/adaptive-glance-widgets-phone-wear-auto/).

## Sources

- [Elevating apps: New adaptive quality standards on Google Play](https://developer.android.com/blog/posts/google-play-adaptive-quality-standards) (Android Developers Blog, 18 Nov 2026)
- [Adaptive app quality guidelines](https://developer.android.com/docs/quality-guidelines/adaptive-app-quality)
- [Elevating games: New large screens and foldables quality standards](https://developer.android.com/blog/posts/elevating-game-quality-foldables-large-screens-google-play)

Meeting Tier 3 keeps your app publishable and improves the experience for the growing number of foldable users. Start with the baseline checklist and screenshots; the higher tiers become easier once the foundation is solid.
