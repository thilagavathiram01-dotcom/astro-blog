---
title: "How to Build Adaptive List-Detail Layouts with Navigation 3"
description: "Step-by-step tutorial to implement adaptive list-detail UIs using Navigation 3 ListDetailSceneStrategy and Material Adaptive for phones, tablets, and foldables."
pubDate: 2027-01-02T18:00:00
heroImage: "https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "how-to", "developer"]
noindex: false
---

Android apps must work well on phones, foldables, tablets, and larger screens. A fixed single-pane layout wastes space when more room is available. Navigation 3 plus the Material Adaptive `ListDetailSceneStrategy` lets one back stack drive both single-pane and multi-pane UIs.

This practical guide walks through the setup, metadata tagging, and testing steps so you can ship adaptive list-detail experiences without maintaining separate navigation graphs.

![Laptop with code on screen](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Why Use Navigation 3 for Adaptive Layouts

Earlier navigation libraries displayed only the top destination. Adaptive multi-pane layouts required custom scaffolds or extra logic. Navigation 3 treats the back stack as a list you control. `NavDisplay` observes that list and asks `SceneStrategy` objects how to arrange the current entries.

`ListDetailSceneStrategy` from the adaptive-navigation3 library watches window size. On narrow windows it shows one pane. On wider windows it places the list and detail side by side. An optional extra pane appears on the largest screens. Navigation still happens by adding or removing keys from the same back stack.

For related guidance on preparing apps for larger form factors, see our earlier post on [adaptive list-detail layouts with Navigation 3 for Googlebook](/blog/adaptive-list-detail-layouts-navigation-3-googlebook/).

## Add the Dependencies

Open your module’s `build.gradle.kts` and add the Navigation 3 runtime, UI, and adaptive-navigation3 artifacts. Versions move frequently; confirm the latest stable or alpha on the Android Developers site before release builds.

```kotlin
implementation("androidx.navigation3:navigation3-runtime:1.2.2")
implementation("androidx.navigation3:navigation3-ui:1.2.2")
implementation("androidx.compose.material3.adaptive:adaptive-navigation3:1.3.0")
implementation("androidx.lifecycle:lifecycle-viewmodel-navigation3:2.10.0")
```

You also need Compose, Material 3, and a serialization library if you mark keys with `@Serializable`.

## Define Serializable Keys

Keys identify destinations and should survive process death. Use serializable types.

```kotlin
@Serializable
object ItemList : NavKey

@Serializable
data class ItemDetail(val id: String) : NavKey

@Serializable
data object ExtraInfo : NavKey
```

## Wire the Adaptive Scene Strategy

Inside your root composable, create the back stack and the strategy. Pass the strategy to `NavDisplay` via `sceneStrategies`.

```kotlin
@OptIn(ExperimentalMaterial3AdaptiveApi::class)
@Composable
fun AppRoot() {
    val backStack = rememberNavBackStack(ItemList)

    val windowAdaptiveInfo = currentWindowAdaptiveInfoV2()
    val directive = remember(windowAdaptiveInfo) {
        calculatePaneScaffoldDirective(windowAdaptiveInfo)
            .copy(horizontalPartitionSpacerSize = 0.dp)
    }
    val listDetailStrategy = rememberListDetailSceneStrategy<NavKey>(directive = directive)

    NavDisplay(
        backStack = backStack,
        onBack = { backStack.removeLastOrNull() },
        sceneStrategies = listOf(listDetailStrategy),
        entryProvider = entryProvider {
            entry<ItemList>(
                metadata = ListDetailSceneStrategy.listPane(
                    detailPlaceholder = {
                        Text("Select an item to view details")
                    }
                )
            ) {
                // List content here
                Button(onClick = dropUnlessResumed {
                    backStack.add(ItemDetail("sample-id"))
                }) {
                    Text("Open detail")
                }
            }
            entry<ItemDetail>(
                metadata = ListDetailSceneStrategy.detailPane()
            ) { detail ->
                // Detail content
                Text("Details for ${detail.id}")
            }
            entry<ExtraInfo>(
                metadata = ListDetailSceneStrategy.extraPane()
            ) {
                Text("Extra information")
            }
        }
    )
}
```

The strategy reads the metadata on each entry. List entries remain visible. Detail entries appear beside them when the window is wide enough. Extra panes fill remaining space on large windows. On phones the same back stack shows one screen at a time.

![Person working on a laptop in a modern workspace](https://images.unsplash.com/photo-1607799279861-4dd421887fb3?auto=format&fit=crop&w=800&q=80)

## Handle Navigation and Back

Adding a key pushes a new destination. Removing the last key pops. On multi-pane layouts the strategy may recommend popping more than one key so the UI returns to a stable single-pane state. The `onBack` lambda receives that count in newer overloads; the simple version above works for basic cases.

Use `dropUnlessResumed` on click handlers that navigate. This prevents double-adds while a transition is still running.

## Test Across Window Sizes

Open the desktop emulator in Android Studio. Resize the free-form window. The layout should switch from single pane to list-detail around the medium breakpoint (roughly 600 dp). Fold a foldable emulator or use the foldable preview to confirm posture changes trigger the same logic.

Check keyboard focus and pointer targets. Users on larger screens expect precise mouse and trackpad interaction. Provide a clear `detailPlaceholder` so empty detail areas do not look broken.

## Production Tips

- Scope ViewModels to the correct entry with the lifecycle-viewmodel-navigation3 library.
- Prefer `rememberListDetailSceneStrategy` over building a custom strategy unless you need non-Material behavior.
- Keep metadata minimal. Only tag entries that should participate in the adaptive panes.
- Test on real foldables if possible. Emulators approximate but do not fully capture hinge behavior.
- Review the official Material List-Detail recipe for the complete sample.

## Watch the Official Walkthrough

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/j0k8qizH0KY"
    title="Build adaptive layouts with Navigation 3"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Navigation 3 and `ListDetailSceneStrategy` remove the friction of adaptive multi-pane layouts. One back stack and a few metadata tags give you phone-friendly and large-screen UIs from the same code. Start with a simple list-detail pair, then add an extra pane as your app grows.

Test early on different window sizes and keep dependencies current. The result is a layout that feels native on every form factor your users own.

## Sources

- [Navigation 3 guide](https://developer.android.com/guide/navigation/navigation-3)
- [Material List-Detail recipe](https://developer.android.com/guide/navigation/navigation-3/recipes/material-listdetail)
- [Create custom layouts using Scenes](https://developer.android.com/guide/navigation/navigation-3/custom-layouts)
- [Build adaptive layouts with Navigation 3 (YouTube)](https://www.youtube.com/watch?v=j0k8qizH0KY)
- [Compose Material 3 Adaptive releases](https://developer.android.com/jetpack/androidx/releases/compose-material3-adaptive)
