---
title: "How to Use Progressive Blur in Jetpack Compose 1.13"
description: "Step-by-step guide to upgrade to Jetpack Compose 1.13, implement progressive blur, polygon shapes, and new Material 3 components on Android."
pubDate: 2026-11-30T19:30:00
heroImage: "https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "developer"]
noindex: false
---

Jetpack Compose 1.13 is now stable. The November 2026 release adds progressive blur, polygon shapes, and improved Material 3 components. These tools let you build richer Android UIs without extra libraries.

This guide shows how to upgrade and use the new graphics features. It follows the official Android Developers Blog post from November 18, 2026.

## Why Upgrade to Compose 1.13

Compose 1.13 ships in BOM 2026.11.01. It requires Kotlin 2.2 or newer and compileSdk 37.1. The update improves graphics performance and adds features that previously needed custom code.

Progressive blur creates depth-of-field effects. Polygon shapes simplify stars and morphing icons. Material 3 1.5.0 graduates several components to stable.

If you already use adaptive layouts, pair this upgrade with our [mediaQuery guide](/blog/adaptive-layouts-mediaquery-jetpack-compose-guide/).

![Android developer workspace with code on screen](https://images.unsplash.com/photo-1517694712202-14dd9538aa97?auto=format&fit=crop&w=800&q=80)

## Upgrade Steps

1. Update your Compose BOM in `build.gradle.kts`:

```kotlin
implementation(platform("androidx.compose:compose-bom:2026.11.01"))
```

2. Confirm Kotlin 2.2+ and `compileSdk = 37.1` in your module.

3. Sync the project. Fix any deprecation warnings for value-based TextFields.

The release deprecates the old string-based BasicTextField. Prefer the state-based TextFieldState API for better performance.

## Implement Progressive Blur

Progressive blur varies the radius across a composable. Use `Modifier.blur` with a `BlurRadiusSpec`.

Example for a linear gradient that stays sharp at the top and blurs at the bottom:

```kotlin
Modifier.blur {
    blurRadiusSpec = BlurRadiusSpec.linearGradient(
        start = DpOffset.Zero,
        end = DpOffset(size.width, size.height),
        stops = listOf(
            BlurStop(fraction = 0f, radius = 0.dp),
            BlurStop(fraction = 0.5f, radius = 0.dp),
            BlurStop(fraction = 0.75f, radius = 14.dp),
            BlurStop(fraction = 1f, radius = 28.dp),
        ),
    )
}
```

This works on Android 13+ (API 33). On older devices the modifier leaves content sharp.

You can also use radial gradients or custom AGSL RuntimeShaders for spotlight effects.

DialogProperties now accept `blurBehindRadius`, `backgroundBlurRadius`, and `windowShape` so you can clip blurs to rounded corners.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/R2425qOL7Fg"
    title="Create visual depth with progressive blur in Jetpack Compose"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Add Polygon Shapes and Morphing

`PolygonShape` and `MorphPolygonShape` now live in `androidx.compose.foundation`. You no longer need a separate graphics-shapes dependency for basic use.

Example that morphs a circle into a star:

```kotlin
var recording by remember { mutableStateOf(false) }
val progress by animateFloatAsState(if (recording) 1f else 0f)
val shape = remember {
    MorphPolygonShape(
        start = PolygonShape.circle(),
        end = PolygonShape.star(
            numPoints = 9,
            innerRadiusRatio = 0.8f,
            outerRounding = CornerRounding.fraction(0.5f),
        ),
        progress = { progress },
    )
}
Box(
    Modifier
        .size(96.dp)
        .clip(shape)
        .background(MaterialTheme.colorScheme.primary)
        .clickable { recording = !recording }
)
```

The morph runs at draw time, so it does not trigger recomposition.

![Code editor showing Kotlin and Compose files](https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=800&q=80)

## Material 3 1.5.0 Highlights

- Slider and RangeSlider use the new SliderState.
- ToggleButtons, WavyProgressIndicators, and TimePickers are stable.
- BottomAppBar and TopAppBar variants graduated.

Material 2 is deprecated. Migrate to Material 3 for ongoing fixes.

## Performance Tips

- Use `computedStateOf` instead of `derivedStateOf` for lightweight calculations such as scroll thresholds.
- Enable recomposition tracing in Perfetto only while debugging; it adds overhead.
- Reuse ImageVector instances so VectorPainter can share raster caches.

## Sources

- Android Developers Blog: What’s new in the Jetpack Compose November ’26 release (November 18, 2026)
- Official Compose blur documentation
- Material 3 1.5.0 release notes

Upgrade today to take advantage of these graphics tools. Your next Android app can look more polished with less custom drawing code.