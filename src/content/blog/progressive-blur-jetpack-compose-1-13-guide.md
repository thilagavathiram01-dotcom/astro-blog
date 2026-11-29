---
title: "Progressive Blur in Jetpack Compose 1.13 Guide"
description: "Learn how to add progressive blur effects in Jetpack Compose 1.13 using Modifier.blur and BlurRadiusSpec for depth-of-field UI."
pubDate: 2026-11-29T10:00:00
heroImage: "https://images.unsplash.com/photo-1758244241026-08b30ca8f293?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["tutorials", "android", "how-to", "developer"]
noindex: false
---

Jetpack Compose 1.13, released as stable in the November 2026 BOM, brings progressive blur as a built-in graphics feature. You can now create depth-of-field effects that fade content from sharp to blurred without custom shaders or third-party libraries.

This guide shows how to update your project and apply progressive blur with practical examples for images, lists, and interactive elements.

## Update Your Project for Compose 1.13

The November 2026 release uses Compose BOM version 2026.11.01. It requires Kotlin 2.2 or newer and compileSdk 37.1.

Add the BOM to your app-level build.gradle.kts:

```kotlin
implementation(platform("androidx.compose:compose-bom:2026.11.01"))
```

Then declare the modules you need without versions. Progressive blur lives in the UI graphics APIs, so the standard Compose dependencies cover it.

After syncing, rebuild. Existing blur calls that used a fixed radius continue to work. The new progressive overloads appear alongside them.

![Abstract motion blur landscape representing progressive visual effects](https://images.unsplash.com/photo-1758244241026-08b30ca8f293?auto=format&fit=crop&w=800&q=80)

## Apply Progressive Blur with Modifier.blur

Progressive blur uses a lambda form of Modifier.blur. Inside the lambda you set a BlurRadiusSpec that describes how the blur radius changes across the composable.

A simple vertical gradient keeps the top sharp and blurs toward the bottom:

```kotlin
Image(
    painter = painterResource(R.drawable.header),
    contentDescription = null,
    contentScale = ContentScale.Crop,
    modifier = Modifier
        .fillMaxWidth()
        .height(200.dp)
        .blur {
            blurRadiusSpec = BlurRadiusSpec.verticalGradient(
                startRadius = 0.dp,
                endRadius = 16.dp
            )
        }
)
```

The startRadius applies at the top edge and endRadius at the bottom. Values are in Dp and scale with density. Spatially varying blurs are capped at 150 pixels.

You can also use horizontalGradient or linearGradient for diagonal transitions. The linearGradient factory takes start and end offsets plus optional stops.

## Multi-Stop Gradients and Radial Effects

For more control, pass a list of BlurStop entries. Each stop defines a fraction (0f to 1f) and a radius.

This pattern keeps a center region sharp while softening the edges of a scrolling list:

```kotlin
LazyColumn(
    modifier = Modifier
        .fillMaxSize()
        .blur {
            blurRadiusSpec = BlurRadiusSpec.verticalGradient(
                stops = listOf(
                    BlurStop(0.0f, 20.dp),
                    BlurStop(0.2f, 8.dp),
                    BlurStop(0.4f, 0.dp),
                    BlurStop(0.6f, 0.dp),
                    BlurStop(0.8f, 8.dp),
                    BlurStop(1.0f, 20.dp)
                )
            )
        }
) {
    items(lyrics) { line ->
        Text(line, modifier = Modifier.padding(vertical = 8.dp))
    }
}
```

Radial gradients create spotlight effects. Combine them with pointer input to follow a touch point and blur everything outside a focal circle.

![Soft motion-blurred tulips illustrating gradient depth](https://images.unsplash.com/photo-1773829629580-5ec8cb1f814a?auto=format&fit=crop&w=800&q=80)

## Edge Treatment and Dialog Blur

BlurredEdgeTreatment controls how the blur behaves at the boundaries. Unbounded lets the blur extend past the composable, useful for blending a header image into the background below it.

You can also set blur properties directly on DialogProperties and PopupProperties. The new parameters include blurBehindRadius, backgroundBlurRadius, scrimAlpha, and windowShape.

This lets dialogs and popups use system-level cross-window blur when the device supports it. Query WindowInfo.isCrossWindowBlurEnabled to check availability at runtime.

## Performance Notes and Compatibility

Progressive blur requires Android 13 (API 33) or newer for the full spatial effect. On older devices the modifier falls back to no blur, so test on a range of API levels.

Because the blur runs on the draw phase, it stays efficient for static or slowly changing content. Avoid applying heavy multi-stop or shader-driven blurs to rapidly animating items, as that increases GPU load.

Vector icons and static ImageVectors benefit from the new draw-cache sharing in Compose 1.13, which reduces allocations when the same graphic appears multiple times.

If you already use adaptive layouts, progressive blur pairs well with them. See our guide on [adaptive layouts with MediaQuery in Jetpack Compose](/blog/adaptive-layouts-mediaquery-jetpack-compose-guide/) for related techniques.

## Tips for Production Use

Start with small radii (8–16.dp) and increase only where the design needs stronger depth. Large radii consume more memory and can look muddy on high-density screens.

Prefer multi-stop gradients over custom RuntimeShaders unless you need procedural patterns. Built-in specs are optimized and easier to maintain.

Always provide a contentDescription or mark decorative images as null. Progressive blur does not change accessibility semantics.

Test with TalkBack and different font scales. The blur itself is visual only, so text contrast must remain sufficient even when partially blurred.

## Conclusion

Progressive blur in Jetpack Compose 1.13 removes the need for custom blur implementations in most cases. A single Modifier.blur lambda with BlurRadiusSpec handles vertical fades, edge softening, and radial spotlights.

Update to BOM 2026.11.01, apply the examples above, and verify on API 33+ devices. The result is cleaner, more performant UI with built-in depth effects.

## Sources

- [What's new in the Jetpack Compose November '26 release](https://developer.android.com/blog/posts/jetpack-compose-november-2026-release) – Android Developers Blog
- [Blurring in Compose](https://developer.android.com/develop/ui/compose/graphics/blur/overview) – Android Developers documentation
- [Common blur use cases](https://developer.android.com/develop/ui/compose/graphics/blur/examples) – Android Developers documentation

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/R2425qOL7Fg"
    title="Create visual depth with progressive blur in Jetpack Compose"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
