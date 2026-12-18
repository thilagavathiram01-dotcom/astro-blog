---
title: "Upgrade to Jetpack Compose 1.12: New Features Guide"
description: "Upgrade to Jetpack Compose 1.12 for mesh gradients, wide color gamut, named Grid areas, and Credential Manager support. Step-by-step guide."
pubDate: 2026-12-18T14:00:00
heroImage: "https://images.unsplash.com/photo-1763568258320-c954a19683e3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "how-to", "developer"]
noindex: false
---

Jetpack Compose 1.12 is now stable in the August 2026 release. It brings mesh gradients, wide color gamut support, named areas in Grid, native Credential Manager integration, and performance gains. Android developers can build richer UIs with less custom code.

This guide walks through the upgrade process and key new features from the official Android Developers Blog. Update your project, then apply the changes that improve visuals and interactions.

## Update Your Project to Compose 1.12

Start by changing the Compose BOM. In your app module build.gradle.kts, set:

```
implementation(platform("androidx.compose:compose-bom:2026.08.00"))
```

Compose 1.12 requires compileSdk 37 and minimum AGP 9.1.1. Update your compileSdk and Android Gradle Plugin if they lag behind. Compose always targets the latest compileSdk, so align the rest of your build first.

Migrate from the deprecated Modifier.onFirstVisible(). Use Modifier.onVisibilityChanged() for precise visibility threshold tracking. Check your existing effects after the change.

If you upgraded recently, review our [Jetpack Compose November 2026 release guide](/blog/upgrade-jetpack-compose-november-2026-release/) for prior steps.

![Laptop showing code on a wooden desk](https://images.unsplash.com/photo-1763568258320-c954a19683e3?auto=format&fit=crop&w=800&q=80)

## Create Mesh Gradients for Organic Visuals

Mesh gradients replace stacked linear or radial brushes for multi-point color blends. MeshGradientPainter defines a grid of vertices. Each vertex gets a row, column, normalized position, and color.

Here is a basic example:

```
val rows = 1
val columns = 1

val gradientPainter = remember {
    MeshGradientPainter(rows, columns) {
        setVertex(0, 0, Offset(0f, 0f), Color.Red)
        setVertex(0, 1, Offset(1f, 0f), Color.Blue)
        setVertex(1, 0, Offset(0f, 1f), Color.Green)
        setVertex(1, 1, Offset(1f, 1f), Color.Yellow)
    }
}

Box(
    modifier = Modifier
        .aspectRatio(16 / 9f)
        .fillMaxWidth()
        .paint(gradientPainter)
)
```

Increase rows and columns for more complex shapes. Positions range from 0f to 1f. Use this for backgrounds, cards, or ambient effects that used to need custom shaders or bitmaps.

Wide Color Gamut and HDR support now runs through the full pipeline. Colors in Display P3 stay intact instead of clamping to sRGB. Fallback happens safely for unsupported spaces or older Android versions.

LayerOutsets on GraphicsLayer and Modifier.graphicsLayer expand visual bounds beyond measured size. This avoids unwanted clipping when layers promote to offscreen buffers.

## Improve Layouts with Named Grid Areas

The experimental Grid composable gains named areas. Define semantic regions in GridConfigurationScope instead of tracking numeric indices.

```
@OptIn(ExperimentalGridApi::class)
@Composable
fun DashboardLayout() {
    Grid(
        config = {
            area("header", row = 0, column = 0, rowSpan = 1, columnSpan = 2)
            area("sidebar", row = 1, column = 0)
            area("content", row = 1, column = 1)
            gap(16.dp)
        }
    ) {
        HeaderSection(modifier = Modifier.gridItem(areaId = "header"))
        NavigationSidebar(modifier = Modifier.gridItem(areaId = "sidebar"))
        MainContentView(modifier = Modifier.gridItem(areaId = "content"))
    }
}
```

This simplifies complex 2D layouts. Position items by name and adjust spans without rewriting indices.

![Developer workspace with laptop and phone](https://images.unsplash.com/photo-1778146476147-5f8d4bd03c79?auto=format&fit=crop&w=800&q=80)

## Enhance Text Fields and Selection

Editable text in BasicTextField now supports rich formatting. Use addStyle() inside a TextFieldBuffer scope with SpanStyle or ParagraphStyle.

```
val state = rememberTextFieldState("Formatted text in Compose 1.12")

state.edit {
    addStyle(
        SpanStyle(fontWeight = FontWeight.Bold, color = Color.Blue),
        start = 0,
        end = 9
    )
}

val currentStyles = state.textStyles
```

Styles persist across configuration changes. Query active styles with textStyles on TextFieldState.

SelectionState gives programmatic control inside SelectionContainer. Hoist it with rememberSelectionState() and call selectAll(), clear(), or select(TextRange).

Credential Manager integrates natively. Attach credentialRequest semantics with CredentialRequestData on text fields for passkeys and saved credentials on API 34+.

KeyboardType adds Date, Time, DateTime, and SignedDecimal. BasicSecureTextField defaults to TextObfuscationMode.System.

## Speed Up Side Effects and Animations

SideEffect now accepts keys. Fire one-shot effects only when specific values change. It runs up to 90% faster than LaunchedEffect and about 20% faster than DisposableEffect for matching cases.

```
@Composable
fun AnalyticsTracker(userId: String, screenName: String) {
    SideEffect(key1 = userId, key2 = screenName) {
        analytics.logScreenView(userId, screenName)
    }
}
```

DeferredTargetAnimation graduates from experimental. DeferredAnimatedContent and DeferredAnimatedVisibility support two-stage transitions. Manually control properties during the deferred phase, then hand off with velocity.

Startup performance improves. Time to Initial Display now matches Views in benchmarks.

Test synchronization gains hasPendingWork and runWithoutImplicitWait. These reduce flakiness and speed up animation tests.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/TirZPDPV8Dw"
    title="Graphics features in Jetpack Compose that can elevate your app"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for a Smooth Upgrade

- Update AGP and compileSdk before the BOM.
- Search for onFirstVisible and replace it.
- Test mesh gradients on devices with different color capabilities.
- Opt into ExperimentalGridApi only where you use named areas.
- Profile startup with the new benchmarks.
- Check Credential Manager flows on API 34+ and the androidx.credentials fallback.

Styles API remains experimental with possible breaking changes. Focus on the stable visual and layout features first.

## Conclusion

Jetpack Compose 1.12 gives Android developers better graphics, layouts, and text tools without extra libraries. Mesh gradients and wide color gamut improve visuals. Named Grid areas and Credential Manager simplify structure and auth. Performance and testing gains reduce friction.

Upgrade the BOM, handle the breaking changes, and try the new APIs in a feature branch. Your UIs can look more polished with less custom drawing code.

## Sources

- [What's new in the Jetpack Compose August '26 release](https://android-developers.googleblog.com/2026/08/jetpack-compose-august-2026-release.html)
- [Mesh gradients documentation](https://developer.android.com/develop/ui/compose/graphics/draw/mesh-gradient)
- [Compose BOM mapping](https://developer.android.com/develop/ui/compose/bom/bom-mapping)
