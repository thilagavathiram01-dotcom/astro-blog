---
title: "Upgrade to Jetpack Compose November 2026 Release"
description: "Step-by-step guide to upgrade your Android app to Jetpack Compose BOM 2026.11.01 with new graphics, text, and Material 3 features."
pubDate: 2026-12-01T09:00:00
heroImage: "https://images.unsplash.com/photo-1763568258498-768e67bf818e?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "developer"]
noindex: false
---

Android developers can now ship more polished interfaces with the stable Jetpack Compose November 2026 release. This update moves core modules to version 1.13 through BOM 2026.11.01 and adds progressive blur, polygon shapes, and stable Material 3 components.<grok type="render_inline_citation" citation_id="40" />

The release requires Kotlin 2.2 or newer and compileSdk 37.1. Most projects can adopt it in under an hour if they already target recent Android versions.

![Laptop showing Kotlin code on a wooden desk](https://images.unsplash.com/photo-1763568258498-768e67bf818e?auto=format&fit=crop&w=800&q=80)

## Check your project requirements

Open your module-level build.gradle.kts or build.gradle file. Confirm the Kotlin plugin version is 2.2 or higher. Set compileSdk to 37.1 and targetSdk to at least 37 if you want the full adaptive behavior from Android 17.

If your app still uses Material 2 components, plan a parallel migration. The Compose Material 2 library is now deprecated and receives no further updates.<grok type="render_inline_citation" citation_id="40" />

## Update the Compose BOM

Replace your existing BOM declaration with the November version:

```kotlin
implementation(platform("androidx.compose:compose-bom:2026.11.01"))
```

Sync the project. Gradle will pull matching 1.13 versions for runtime, foundation, ui, animation, and material3. Do not pin individual Compose library versions unless you have a specific reason.

After the sync, rebuild and run your instrumented tests. The release keeps the same public API surface for most existing composables, so breakage is rare.

## Add progressive blur effects

Progressive blur lets you fade content from sharp to blurred across a surface. Use the draw-phase lambda on Modifier.blur.

A simple linear gradient blur on a header image looks like this:

```kotlin
Modifier.blur {
    blurRadiusSpec = BlurRadiusSpec.linearGradient(
        start = DpOffset.Zero,
        end = DpOffset(size.width, size.height),
        stops = listOf(
            BlurStop(0f, 0.dp),
            BlurStop(0.75f, 14.dp),
            BlurStop(1f, 28.dp)
        )
    )
}
```

You can also drive the blur with a radial gradient or a custom AGSL RuntimeShader. The API is available in the foundation module once you use the new BOM.<grok type="render_inline_citation" citation_id="40" />

![Android phone and laptop with coding tools on a desk](https://images.unsplash.com/photo-1778146476147-5f8d4bd03c79?auto=format&fit=crop&w=800&q=80)

## Use polygon shapes without extra dependencies

PolygonShape and MorphPolygonShape now live in androidx.compose.foundation. You no longer need a separate graphics-shapes dependency for common star or rounded polygon clips.

Create a morphing button that changes from a circle to a star:

```kotlin
var recording by remember { mutableStateOf(false) }
val progress by animateFloatAsState(if (recording) 1f else 0f)
val shape = remember {
    MorphPolygonShape(
        start = PolygonShape.circle(),
        end = PolygonShape.star(numPoints = 9, innerRadiusRatio = 0.8f),
        progress = { progress }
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

The morph updates on the draw path and does not force recomposition.<grok type="render_inline_citation" citation_id="40" />

## Adopt Material 3 1.5 components

Material 3 1.5.0 ships as stable with the same BOM. Slider and RangeSlider now use SliderState. New expressive pieces include ToggleButtons, WavyProgressIndicators, and TimePickers.

BottomAppBar, TopAppBar variants, and BasicAlertDialog have graduated to stable. The material3-ripple artifact supplies inset focus rings.

If you still import androidx.compose.material (Material 2), start migrating the highest-traffic screens first. Existing value-based TextField overloads in Material 2 are deprecated; prefer the state-based TextFieldState API.<grok type="render_inline_citation" citation_id="40" />

## Migrate text fields to the state-based API

Value-based BasicTextField and Material 2 TextField are deprecated. Switch to TextFieldState for better performance and undo/redo support.

Create the state once and pass it to the composable:

```kotlin
val textState = rememberTextFieldState(initialText = "")
TextField(
    state = textState,
    label = { Text("Label") }
)
```

OutputTransformation and InputTransformation replace the older VisualTransformation. Per-line line height (LineHeightStyle.Mode.PerLine) prevents collisions in multilingual text.<grok type="render_inline_citation" citation_id="40" />

## Performance improvements you get for free

VectorPainter now shares raster caches for identical static ImageVectors. computedStateOf offers a lighter alternative to derivedStateOf for simple condition checks.

Recomposition tracing is available in Perfetto when you need deeper insight. Hero benchmarks show Compose 1.13 matching the prior release on cold start and scrolling with zero jank on Pixel 6-class devices.<grok type="render_inline_citation" citation_id="40" />

A new static analysis skill for Compose performance is available through Android CLI. Run it on any PR or file to catch stability and lazy-layout issues.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/TirZPDPV8Dw"
    title="Graphics features in Jetpack Compose that can elevate your app"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical upgrade checklist

1. Raise Kotlin to 2.2 and compileSdk to 37.1.
2. Swap the BOM to 2026.11.01 and sync.
3. Replace any Material 2 TextField with the state-based Material 3 version.
4. Add one progressive blur or polygon shape on a non-critical screen to verify the new graphics path.
5. Run your UI tests and check for deprecation warnings.
6. Review adaptive layouts if you target large screens; see our earlier guide on [adaptive layouts with MediaQuery in Jetpack Compose](/blog/adaptive-layouts-mediaquery-jetpack-compose-guide/).

Most teams finish the mechanical update in one session. The visual upgrades (blur, morphing shapes, new Material components) can follow in subsequent sprints.

## Conclusion

The November 2026 Compose release gives Android apps a clean path to richer graphics and more stable Material 3 components. Updating the BOM, confirming the toolchain, and migrating text fields covers the majority of the work. The new blur and polygon APIs let you add depth without extra libraries.

Test on both phone and large-screen form factors before you ship. The adaptive requirements that arrived with Android 17 still apply, and the new graphics features render consistently across them.

## Sources

- [What's new in the Jetpack Compose November '26 release](https://developer.android.com/blog/posts/jetpack-compose-november-2026-release) — Android Developers Blog
- [Compose BOM mapping](https://developer.android.com/develop/ui/compose/bom/bom-mapping)
- [Graphics features in Jetpack Compose](https://www.youtube.com/watch?v=TirZPDPV8Dw) — Android Developers (Android Dev Summit 2026)
