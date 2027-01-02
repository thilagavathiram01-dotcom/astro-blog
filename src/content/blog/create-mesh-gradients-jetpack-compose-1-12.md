---
title: "Create Organic Mesh Gradients in Jetpack Compose 1.12"
description: "Step-by-step guide to MeshGradientPainter. Build fluid multi-color backgrounds with static and animated examples in Compose 1.12."
pubDate: 2027-01-02T17:00:00
heroImage: "https://images.unsplash.com/photo-1770954036350-b0307353f5d6?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "how-to", "developer", "compose"]
noindex: false
---

Mesh gradients give you organic, multi-directional color blends that linear and radial gradients cannot match. Jetpack Compose 1.12 added `MeshGradientPainter` so you can define a 2D grid of colored vertices and let the framework interpolate between them. The result works well for ambient backgrounds, hero sections, and subtle lighting effects.

This guide shows how to create static and animated mesh gradients with working code. All examples use the stable Compose BOM from the August 2026 release.

## Why mesh gradients differ from classic brushes

Linear gradients transition along one axis. Radial gradients expand from a center point. Both are simple and fast, but they produce predictable shapes. Mesh gradients place colors at multiple points across a grid. The renderer blends them in two dimensions, so the color flow can curve and shift organically.

A grid of `rows` by `columns` contains `(rows + 1) × (columns + 1)` vertices. A 1×1 mesh has four vertices that form one patch. Positions use normalized coordinates: `(0f, 0f)` is the top-left of the drawing bounds and `(1f, 1f)` is the bottom-right. You can optionally supply Bezier control points (tangents) relative to each vertex. If you leave them as `Offset.Unspecified`, Compose infers smooth tangents automatically.

Set `hasBicubicColor = true` for Catmull-Rom color interpolation. This produces smoother transitions than the default bilinear mode, at a small performance cost.

## Set up the dependency

Use the Compose BOM `2026.08.00` or later. `MeshGradientPainter` lives in `androidx.compose.ui:ui-graphics` and requires no extra opt-in annotation once the version is stable.

```kotlin
implementation(platform("androidx.compose:compose-bom:2026.08.00"))
implementation("androidx.compose.ui:ui")
implementation("androidx.compose.ui:ui-graphics")
```

Compile against API 36 or higher. Test on devices running Android 14+ for the best results, because the underlying drawMesh path is hardware-accelerated on those versions.

![Abstract blue and yellow fluid gradient background](https://images.unsplash.com/photo-1770954036350-b0307353f5d6?auto=format&fit=crop&w=800&q=80)

## Build a simple 1×1 mesh

Start with four corners. Create the painter inside `remember` so the configuration is not rebuilt on every recomposition.

```kotlin
val gradientPainter = remember {
    MeshGradientPainter(rows = 1, columns = 1) {
        setVertex(0, 0, Offset(0f, 0f), Color.Red)
        setVertex(0, 1, Offset(1f, 0f), Color.Blue)
        setVertex(1, 0, Offset(0f, 1f), Color.Green)
        setVertex(1, 1, Offset(1f, 1f), Color.Yellow)
    }
}

Box(
    modifier = Modifier
        .aspectRatio(16f / 9f)
        .fillMaxWidth()
        .paint(gradientPainter)
)
```

Each `setVertex` call takes row, column, position, and color. The painter draws the patch by blending the four corner colors. Apply it with `Modifier.paint` on any composable that has a defined size.

## Add Bezier control points for curved edges

You can shape individual edges by supplying relative control points. The offsets are measured from the vertex itself.

```kotlin
val curvedPainter = remember {
    MeshGradientPainter(rows = 1, columns = 1) {
        setVertex(
            row = 0,
            column = 0,
            position = Offset(0f, 0f),
            color = Color.Magenta,
            rightControlPoint = Offset(0.4f, 0.1f),
            bottomControlPoint = Offset(0.1f, 0.4f)
        )
        setVertex(0, 1, Offset(1f, 0f), Color.Cyan)
        setVertex(1, 0, Offset(0f, 1f), Color.Blue)
        setVertex(1, 1, Offset(1f, 1f), Color.Black)
    }
}
```

The top-left vertex now pulls the top and left edges outward. Other vertices keep the automatic tangents. Use this sparingly; over-customizing can create sharp pinches that look unnatural.

## Create a 3×3 grid for richer blends

A 3×3 mesh needs 16 vertices. Define the positions first, then assign colors. Offset the interior points slightly so the color regions are not perfectly rectangular.

```kotlin
val points = listOf(
    Offset(0.0f, 0.0f), Offset(0.3f, 0.0f), Offset(0.7f, 0.0f), Offset(1.0f, 0.0f),
    Offset(0.0f, 0.3f), Offset(0.2f, 0.4f), Offset(0.7f, 0.2f), Offset(1.0f, 0.3f),
    Offset(0.0f, 0.7f), Offset(0.3f, 0.8f), Offset(0.7f, 0.6f), Offset(1.0f, 0.7f),
    Offset(0.0f, 1.0f), Offset(0.3f, 1.0f), Offset(0.7f, 1.0f), Offset(1.0f, 1.0f)
)

val yellow = Color(0xFFFFD60A)
val orange = Color(0xFFFF9F0A)
val pink = Color(0xFFFF2D55)
val purple = Color(0xFFBF5AF2)
val indigo = Color(0xFF5856D6)

val advancedPainter = remember {
    MeshGradientPainter(rows = 3, columns = 3, hasBicubicColor = true) {
        setVertex(0, 0, points[0], yellow)
        setVertex(0, 1, points[1], orange)
        setVertex(0, 2, points[2], yellow)
        setVertex(0, 3, points[3], purple)
        setVertex(1, 0, points[4], pink)
        setVertex(1, 1, points[5], yellow)
        setVertex(1, 2, points[6], pink)
        setVertex(1, 3, points[7], purple)
        setVertex(2, 0, points[8], indigo)
        setVertex(2, 1, points[9], pink)
        setVertex(2, 2, points[10], purple)
        setVertex(2, 3, points[11], indigo)
        setVertex(3, 0, points[12], purple)
        setVertex(3, 1, points[13], indigo)
        setVertex(3, 2, points[14], pink)
        setVertex(3, 3, points[15], yellow)
    }
}
```

The bicubic flag smooths the color transitions across the larger grid. This pattern works well behind cards or as a full-screen background when you keep saturation moderate.

![Colorful wavy abstract fluid shape](https://images.unsplash.com/photo-1779393438516-c08555a3c6f4?auto=format&fit=crop&w=800&q=80)

## Animate vertices without reallocating the painter

The configuration block runs inside a `DrawScope`, so it can read mutable state. Animate offsets with `rememberInfiniteTransition` and add them to selected vertices on every frame.

```kotlin
val infiniteTransition = rememberInfiniteTransition(label = "mesh")
val animatedOffset by infiniteTransition.animateFloat(
    initialValue = -0.1f,
    targetValue = 0.1f,
    animationSpec = infiniteRepeatable(
        animation = tween(2500, easing = LinearEasing),
        repeatMode = RepeatMode.Reverse
    ),
    label = "offset"
)

val animatedPainter = remember {
    MeshGradientPainter(rows = 3, columns = 3) {
        setVertex(0, 0, Offset(0.0f, 0.0f), indigo)
        setVertex(0, 1, Offset(0.3f, 0.0f), Color(255, 139, 90))
        setVertex(0, 2, Offset(0.7f, 0.0f), Color(255, 169, 90))
        setVertex(0, 3, Offset(1.0f, 0.0f), Color(255, 212, 90))
        setVertex(1, 0, Offset(0.0f, 0.3f), pink)
        setVertex(1, 1, Offset(0.2f, 0.4f) + Offset(animatedOffset, animatedOffset), Color(255, 90, 90))
        setVertex(1, 2, Offset(0.7f, 0.2f) + Offset(animatedOffset, animatedOffset), Color(255, 139, 90))
        setVertex(1, 3, Offset(1.0f, 0.3f), indigo)
        // remaining vertices follow the same pattern
    }
}
```

Because the painter itself is remembered, only the vertex positions change. This keeps allocation low. Keep the animation amplitude small (under 0.15) so the mesh does not invert or leave the bounds.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/TirZPDPV8Dw"
    title="Graphics features in Jetpack Compose that can elevate your app"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Performance and color tips

- Prefer `hasBicubicColor = false` on lower-end devices if you measure frame drops.
- Enable wide color gamut on the activity only when the gradient is the primary visual. The docs note that Compose supports Display P3 and HDR on capable hardware.
- Avoid animating every vertex. Moving two or three interior points is usually enough for a living background.
- Pair mesh gradients with adaptive layouts. Our guide on [adaptive layouts with MediaQuery in Jetpack Compose](/blog/adaptive-layouts-mediaquery-jetpack-compose-guide/) shows how to keep the same painter working across phone, foldable, and tablet widths.

Test on both high-refresh-rate and mid-range devices. The painter is drawn on the GPU via the drawMesh path on Android 14+, so battery impact stays low when the animation is modest.

## Conclusion

`MeshGradientPainter` turns a short list of colored vertices into organic backgrounds that update efficiently. Start with a 1×1 mesh, add control points only where you need curvature, then animate a few interior vertices. The same painter works for static hero images and slow ambient motion.

Check the official mesh-gradient page for the latest figures and the full set of control-point parameters. The Dev Summit session linked above walks through the same API with live examples.

**Sources**
- [Mesh gradients | Jetpack Compose | Android Developers](https://developer.android.com/develop/ui/compose/graphics/draw/mesh-gradient)
- [MeshGradientPainter API reference](https://developer.android.com/reference/kotlin/androidx/compose/ui/graphics/MeshGradientPainter)
- [Graphics features in Jetpack Compose (Android Dev Summit)](https://www.youtube.com/watch?v=TirZPDPV8Dw)
