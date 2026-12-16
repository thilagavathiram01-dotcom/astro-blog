---
title: "How to Audit Jetpack Compose Performance with Android Skills"
description: "Install the jetpack-compose-performance skill via Android CLI and audit your app across 7 categories to eliminate jank and unnecessary recompositions."
pubDate: 2026-12-16T18:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "how-to", "developer"]
noindex: false
---

On a 120 Hz phone, each frame must finish in about 8.3 milliseconds. Miss that window and users notice stutter. The official jetpack-compose-performance skill teaches AI coding agents to spot the exact patterns that cause those drops.

It checks state, layouts, animations, and more against current Compose rules. Google teams already use it in code review. You can add it to any project in one command.

![Developer coding on a laptop with code on the screen](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Why agents miss Compose performance issues

Unguided coding agents often repeat outdated advice. They add `@Immutable` to every data class even when Strong Skipping Mode makes it unnecessary. They stop after the first obvious problem and leave real frame drops behind.

The skill forces a full scan of seven categories and reminds the agent to verify Release builds, R8, and Baseline Profiles first. It knows the difference between a harmless write and a backwards write that forces an extra recomposition pass.

## Install the skill

Install Android CLI if you have not already. Then add the skill:

```bash
android skills add jetpack-compose-performance
```

List all available skills with `android skills list`. The skill lands in your workspace so any coding agent picks it up automatically when you work on Compose UI.

Prompt the agent:

> Audit this app for Compose performance issues, and explain each finding with a before and after fix.

It starts with the big-picture checks, then walks the seven areas:

1. State, snapshots, and stability
2. Layouts and measurement
3. Lazy layouts
4. Animations and transitions
5. Effects and lifecycle
6. Graphics and custom drawing
7. Custom modifiers

See the broader December CLI updates, including this skill, in our [Android CLI December 2026 guide](/blog/android-cli-december-2026-previews-profiling-guide/).

## Real fixes from the Androidify sample

The Android team tested the skill on Androidify, their open-source Compose sample. It found issues even though the app already used R8, Baseline Profiles, and modern Modifier.Node.

### Fix a backwards write in an animated headline

`DancingBotHeadlineText` kept a bot size in `mutableStateOf` and read it during Composition to size a Placeholder. It then wrote a new size inside `onTextLayout`, which runs in the Layout phase.

That is a classic backwards write. Frame 1 draws with the stale size, so the bot overlaps text, then a second pass corrects it.

The fix removes the state and callback. Use contextual `3.5.em` so Compose resolves the size during text layout:

```kotlin
val inlineContent = mapOf(
    animatedBot to InlineTextContent(
        Placeholder(
            width = 3.5.em,
            height = 3.5.em,
            placeholderVerticalAlign = PlaceholderVerticalAlign.TextCenter,
        ),
    ) { DancingBot(...) },
)

BasicText(
    text = text,
    style = MaterialTheme.typography.titleLarge,
    autoSize = TextAutoSize.StepBased(maxFontSize = 220.sp),
    maxLines = 5,
    inlineContent = inlineContent,
)
```

The bot appears at the correct size on the first frame with no extra recomposition.

![Smartphone showing a clean mobile UI](https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?auto=format&fit=crop&w=800&q=80)

### Defer an animated size read to the Draw phase

A color-splash transition read `sizeAnimation.value` in the composable body and passed it to `Modifier.size`. Every animation tick recomposed, remeasured, and redrew the whole Box.

The corrected version keeps a stable `fillMaxSize` and reads the animated value only inside `drawBehind`:

```kotlin
Box(
    modifier = Modifier
        .fillMaxSize()
        .drawBehind {
            drawCircle(
                color = color,
                radius = sizeAnimation.value.width.value,
                center = Offset(startPoint.x.toFloat(), startPoint.y.toFloat()),
            )
        },
)
```

Composition and Layout are skipped on every frame of the animation.

### Use graphicsLayer for rotation instead of Modifier.rotate

An image rotation used `by animateFloatAsState` and passed the unwrapped float to `Modifier.rotate`. Because the modifier takes a plain Float, the read happened in Composition and the container recomposed every frame.

Hold the State object and read `.value` inside `Modifier.graphicsLayer`:

```kotlin
val rotationAnimation = animateFloatAsState(
    targetValue = exportImageCanvas.imageRotation,
    label = "rotation",
    animationSpec = MaterialTheme.motionScheme.slowEffectsSpec(),
)

Box(
    modifier = Modifier
        .fillMaxSize()
        .graphicsLayer { rotationZ = rotationAnimation.value },
)
```

Rotation updates on the graphics layer during Draw with zero recompositions.

## What Google Photos and Google Health found

Google Photos enabled the skill for incoming Compose changes. It caught backwards writes from scroll or layout state, overly broad recomposition scopes, missing lazy list keys, and allocations inside `drawBehind`.

One common catch was reading `scrollState.maxValue > 0` to enable scrolling. `maxValue` is computed in Layout, so the read during Composition created a backwards write. `verticalScroll` already does nothing when content fits, so the check was removed.

Another pattern was moving `collectAsStateWithLifecycle` calls out of a screen root and into the small child that actually displays the data. The rest of the screen skips recomposition.

Google Health pointed the skill at its entire mobile design system. It found a shared skeleton loader that ran an infinite animation even when nothing was loading. After the fix, Perfetto traces on a Pixel Fold Release build showed large reductions in main-thread work during idle periods.

## Step-by-step audit workflow

1. Confirm you are on a Release build with R8 enabled and Baseline Profiles for key flows.
2. Add the skill: `android skills add jetpack-compose-performance`.
3. Ask the agent to audit a specific screen or the whole module and request before/after fixes.
4. Review the seven-category report. Prioritize backwards writes, phase-deferred reads, and broad invalidation scopes.
5. Apply the suggested changes, then re-run the audit or a Perfetto trace to confirm the frame budget improves.
6. Add the same skill to your code-review process so future changes get the same check.

## Tips for better results

- Always test Release builds. Debuggable builds hide real performance.
- Prefer lambda forms of modifiers (`graphicsLayer`, `offset`, `drawBehind`) when the value changes every frame.
- Narrow the scope of state collection so only the composable that needs the data recomposes.
- Give every lazy list item a stable key and content type.
- Re-run the skill after fixes; it catches remaining issues instead of stopping early.

## Video walkthrough

The Android Developers channel shows the skill in action on the Androidify sample:

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/v3C9uNATfx8"
    title="Catch common performance issues with the Jetpack Compose performance skill with Android CLI"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The jetpack-compose-performance skill turns an AI coding agent into a focused Compose performance reviewer. It finds backwards writes, phase-mismatched reads, and broad recomposition scopes that are easy to miss by hand. Google Photos and Google Health already use it on production code.

Install the skill, run one audit on your heaviest screen, and apply the first three fixes. The difference in frame timing is usually visible immediately.

## Sources

- Catching Jetpack Compose performance gotchas with your AI coding agent — Android Developers Blog, 15 December 2026: https://developer.android.com/blog/posts/jetpack-compose-performance-skill-ai-agent
- Jetpack Compose performance skill documentation: https://developer.android.com/develop/ui/compose/performance
- Android skills repository: https://github.com/android/skills
- Androidify sample PRs: https://github.com/android/androidify/pull/220
