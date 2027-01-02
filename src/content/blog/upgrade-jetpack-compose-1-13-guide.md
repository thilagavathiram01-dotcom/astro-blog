---
title: "How to Upgrade to Jetpack Compose 1.13 Features"
description: "Step-by-step guide to upgrade Jetpack Compose to 1.13 with progressive blur, stable FlexBox, Material 3 updates, and text field migrations."
pubDate: 2027-01-02T14:00:00
heroImage: "https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "developer"]
noindex: false
---

Jetpack Compose 1.13 is now stable. The November 2026 release brings version 1.13 across core modules via BOM 2026.11.01. It adds progressive blur, polygon shapes, stable FlexBox and Grid layouts, Material 3 1.5.0 expressive components, and better text and performance tools.

This guide shows how to upgrade your project and start using the key new APIs. It covers requirements, migration notes, and practical examples for graphics and layouts.

![Android developer coding on a laptop](https://images.unsplash.com/photo-1517694712202-14dd9538aa97?auto=format&fit=crop&w=800&q=80)

## Check Requirements Before Upgrading

Update your Compose BOM to 2026.11.01. This release requires Kotlin 2.2 or newer and compileSdk 37.1.

In your module build.gradle.kts:

```kotlin
implementation(platform("androidx.compose:compose-bom:2026.11.01"))
```

Sync the project after the change. Confirm your Kotlin version in the project settings or gradle files. Raise compileSdk if it is below 37.1. Most projects on recent Android Studio versions meet these needs after a quick check.

Material 2 is deprecated and no longer actively maintained. Plan a migration to Material 3 if you still use Material 2 components. The release notes recommend this for ongoing bug fixes and the latest design language.

## Add Progressive Blur Effects

Compose 1.13 introduces progressive blur through Modifier.blur and BlurRadiusSpec. It lets you fade from sharp to blurred across a surface using linear gradients, radial gradients, or custom AGSL RuntimeShaders.

Use it for header images that blend into the background or for spotlight effects that follow touch input. The API runs in the draw phase.

Example for a linear gradient blur on the bottom portion of an image:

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

You can also set blurBehindRadius, backgroundBlurRadius, scrimAlpha, and windowShape on DialogProperties. Query WindowInfo.isCrossWindowBlurEnabled for system support.

Test on devices that support cross-window blur. The effect adds visual depth without extra layout cost when used carefully.

## Use Stable FlexBox and Grid Layouts

FlexBox and Grid, first announced as experimental in Compose 1.11, are now stable. They provide performant options for wrapped and responsive layouts. FlexBox replaces FlowRow and FlowColumn for new code. It includes maxItemsInEachLine to control wrapping.

Grid supports named areas and structured two-dimensional layouts. Both APIs are production-ready.

For adaptive UIs across phones, foldables, and tablets, prefer FlexBox or Grid over older Flow layouts. Combine them with WindowSizeClass or MediaQuery for multi-device support.

If you have existing FlowRow usage, migrate gradually. The stable APIs reduce experimental warnings and improve consistency.

![Smartphone showing mobile app interface](https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?auto=format&fit=crop&w=800&q=80)

## Adopt Polygon Shapes and Morphing

PolygonShape and MorphPolygonShape are now in androidx.compose.foundation. You no longer need a separate graphics-shapes dependency for basic rounded polygons or stars. PolygonShape implements the Compose Shape interface and sizes itself to layout bounds.

MorphPolygonShape animates between two polygons by reading a progress lambda at draw time. This avoids recomposition for the morph.

Example of morphing a circle into a star on click:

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

Use graphics-shapes directly only if you need raw geometry outside Compose UI.

## Update Text Fields and Material Components

Value-based BasicTextField and Material 2 TextField are deprecated. Migrate to the state-based BasicTextField with TextFieldState. This model improves performance, supports formatted styles, and removes race conditions with IME.

Material 3 TextField overloads are not yet deprecated in 1.5.0, but the recommendation is to move to state-based versions. New APIs include OutputTransformation and InputTransformation. Undo/redo and change tracking buffers are no longer experimental.

Material 3 1.5.0 is stable. Slider and RangeSlider use SliderState. New components include ToggleButtons, WavyProgressIndicators, and TimePickers. Many experimental annotations were removed (from 120 to 58). BottomAppBar, TopAppBar variants, and BasicAlertDialog graduated to stable.

LineHeightStyle.Mode.PerLine helps with multilingual text. It calculates height per line so tall scripts do not collide.

## Improve Performance and Tracing

computedStateOf offers a lighter alternative to derivedStateOf for simple condition checks or filtered state from frequently changing inputs like scroll position. Use derivedStateOf when you need caching for heavy calculations. Prefer computedStateOf in most cases.

Recomposition tracing in Perfetto records state reads and writes with string representations and stack traces. Enable it only when investigating; it adds overhead.

VectorPainter now shares raster caches for static ImageVectors of the same size. Reuse ImageVector instances for better efficiency.

A new performance static analysis skill is available through Android CLI. It checks state, lazy layouts, graphics, animation, and more.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/tPrcc7s9vxA"
    title="What’s in the Jetpack Compose 1.13 stable release"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for a Smooth Upgrade

Run your UI tests after the BOM update. Check bordered components and text fields for visual changes. Modifier.border has a more performant implementation.

Search for deprecated APIs with Android Studio inspections. Migrate BasicTextField calls first if you use the value-based overloads.

For adaptive apps, combine the stable FlexBox or Grid with existing window size class logic. See related guides on adaptive layouts if you are building for foldables.

Profile startup and scrolling. Compose 1.13 matches prior versions on baseline benchmarks with zero jank on tested devices and still beats Views on Time to Initial Display in some measurements.

Keep Material 3 as your primary library. Deprecate remaining Material 2 usage over time.

## Conclusion

Jetpack Compose 1.13 gives Android developers production-ready tools for richer graphics, adaptive layouts, and more reliable text input. Upgrade the BOM, verify Kotlin and compileSdk, then adopt progressive blur, PolygonShape, and the stable FlexBox and Grid APIs where they fit your design.

Test thoroughly and migrate deprecated paths. The release reduces experimental surface area and improves performance foundations for future work.

Sources:
- Android Developers Blog: What's new in the Jetpack Compose November '26 release
- YouTube: What’s in the Jetpack Compose 1.13 stable release

Related reading: [How to use progressive blur in Jetpack Compose 1.13](/blog/how-to-use-progressive-blur-jetpack-compose-1-13/).