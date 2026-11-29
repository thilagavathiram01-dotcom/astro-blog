---
title: "Use ToggleButtons and Wavy Progress in Compose 1.13"
description: "Step-by-step guide to add expressive ToggleButtons and WavyProgressIndicators from Material 3 1.5.0 in Jetpack Compose 1.13."
pubDate: 2026-11-29T14:00:00
heroImage: "https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "how-to", "developer"]
noindex: false
---

Jetpack Compose 1.13 with Material 3 1.5.0 adds stable expressive components that make interfaces more dynamic. ToggleButtons morph shapes on interaction, while WavyProgressIndicators add wave motion to loading states.

This guide shows how to update your BOM, then implement both components with working code. All details come from the official Android Developers release notes and API references.

![Developer coding on a laptop with code on screen](https://images.unsplash.com/photo-1517694712202-14dd9538aa97?auto=format&fit=crop&w=800&q=80)

## Update to Compose BOM 2026.11.01

Bump your Compose BOM and confirm the toolchain requirements. The upgrade needs Kotlin 2.2 or higher and compileSdk 37.1.

In your module build file:

```kotlin
implementation(platform("androidx.compose:compose-bom:2026.11.01"))
implementation("androidx.compose.material3:material3")
```

Sync the project. Material 2 is deprecated in this release, so plan any remaining migration to Material 3.

For the full feature list and migration notes, see our guide on [updating Jetpack Compose to 1.13](/blog/how-to-update-jetpack-compose-1-13-new-features/).

## Add a ToggleButton

ToggleButton is a filled toggleable button that switches between primary and tonal colors and morphs shapes based on interaction state. It supports sizes from extra small to extra large and optional leading icons.

Create a simple example:

```kotlin
import androidx.compose.material3.Text
import androidx.compose.material3.ToggleButton
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.setValue

@Composable
fun SimpleToggle() {
    var checked by rememberSaveable { mutableStateOf(false) }
    ToggleButton(
        checked = checked,
        onCheckedChange = { checked = it }
    ) {
        Text("Save draft")
    }
}
```

The button morphs between the shapes defined in ToggleButtonShapes when pressed or checked, as long as the shapes are CornerBasedShape. Use ToggleButtonDefaults.shapesFor(buttonSize) for the recommended defaults.

For icon variants, pass an icon composable and adjust contentPadding via ToggleButtonDefaults.contentPaddingFor.

## Implement WavyProgressIndicators

Material 3 Expressive adds LinearWavyProgressIndicator and CircularWavyProgressIndicator. These offer rounded styles with configurable wave amplitude, wavelength, and speed for both determinate and indeterminate states.

A determinate linear example:

```kotlin
import androidx.compose.material3.LinearWavyProgressIndicator
import androidx.compose.runtime.mutableFloatStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.getValue
import androidx.compose.runtime.setValue

@Composable
fun WavyProgressSample() {
    var progress by remember { mutableFloatStateOf(0.4f) }
    LinearWavyProgressIndicator(
        progress = { progress },
        amplitude = { 0.8f },
        wavelength = 40.dp,
        waveSpeed = 20.dp
    )
}
```

The wave continues even in determinate mode by default. Adjust amplitude as a function of progress if you want the wave height to change as the task advances. Circular variants follow the same pattern with CircularWavyProgressIndicator.

Official docs note that wavy linear indicators increase the overall container height compared with flat indicators.

![Smartphone showing mobile app interface](https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?auto=format&fit=crop&w=800&q=80)

## Tips for Production Use

- Pair ToggleButtons with ButtonGroup for connected multi-select rows. Use ButtonGroupDefaults.connectedLeadingButtonShapes and similar helpers so the group morphs as one unit.
- Animate progress changes with WavyProgressIndicatorDefaults.ProgressAnimationSpec for smooth transitions.
- Test on different densities. Wave parameters are in Dp, so they scale correctly.
- Keep Material 3 as the active theme. Expressive components rely on the current color scheme and motion tokens.

These components graduated from experimental status in the 1.5.0 release, so they are ready for production once your project meets the Kotlin and SDK requirements.

## Watch the Official Overview

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/GUXoUXEnNVI"
    title="A closer look at the Material 3 1.5.0 stable release"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

ToggleButtons and WavyProgressIndicators give Compose UIs a more expressive feel without custom drawing code. Update the BOM, drop in the composables, and tune the shape and wave parameters to match your design system.

Start with a single ToggleButton on a settings screen or a wavy indicator on a long-running task, then expand from there.

## Sources

- Android Developers Blog: What's new in the Jetpack Compose November '26 release (18 November 2026)
- Android Developers: Progress indicators (Material 3 Expressive)
- Android Developers API reference: ToggleButton and LinearWavyProgressIndicator (Material 3 1.5.0)
- YouTube: A closer look at the Material 3 1.5.0 stable release
