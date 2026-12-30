---
title: "Fix Jetpack Compose Frame Drops with AI Agent Skill"
description: "Install the official jetpack-compose-performance skill so your AI agent finds backwards writes, broad recompositions, and other frame-dropping issues in Compose UI."
pubDate: 2026-12-30T14:00:00
heroImage: "https://images.unsplash.com/photo-1778146476147-5f8d4bd03c79?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "ai-tools", "developer"]
noindex: false
---

On a 120 Hz Android phone the frame budget is about 8.3 milliseconds. Miss it and users notice stutter. AI coding agents already write and review Compose code, yet without current framework knowledge they often suggest outdated patterns or stop after the first obvious fix.

Google published the official jetpack-compose-performance skill in December 2026. It teaches agents how to audit seven areas of Compose UI performance and how Strong Skipping Mode changes the advice they should give. Teams inside Google Photos and Google Health already ran it on production code and found real issues.

![Laptop and smartphone on a developer desk](https://images.unsplash.com/photo-1778146476147-5f8d4bd03c79?auto=format&fit=crop&w=800&q=80)

## Why agents miss Compose performance problems

Unguided agents still recommend marking every data class @Immutable or wrapping every List in ImmutableList. With Strong Skipping Mode those annotations are often unnecessary and can add overhead. Agents also stop after the first clear problem, leaving slower issues further down the file. They prefer the smallest change that compiles, not the change that keeps composition, layout, and draw phases lean.

The skill counters those habits. It reminds the agent to check release builds, R8, and baseline profiles first, then walks through state and stability, layouts, lazy lists, animations, effects, graphics, and custom modifiers.

## Install the skill

Install Android CLI if you have not already. Then add the skill with one command:

```bash
android skills add jetpack-compose-performance
```

Or list every official skill and pick the ones you need:

```bash
android skills list
```

The skill drops into your workspace so the agent loads it automatically when you work on Compose files. Ask something concrete: “Audit this app for Compose performance issues and show each finding with a before-and-after fix.”

## Three real fixes from Androidify

Google tested the skill on the open-source Androidify sample. Three of the findings illustrate the kinds of problems it catches.

### Backwards write in an auto-sized headline

A composable stored a placeholder size in mutableStateOf, read it during composition to build InlineTextContent, then wrote a new value inside BasicText’s onTextLayout callback. That callback runs in the layout phase. Writing state that composition already read creates a backwards write: the first frame uses the stale size, then a second pass corrects it.

The skill recommended removing the state and the callback. Use contextual em units instead:

```kotlin
Placeholder(
    width = 3.5.em,
    height = 3.5.em,
    placeholderVerticalAlign = PlaceholderVerticalAlign.TextCenter,
)
```

Compose resolves the em value against the auto-sized font during text layout. No extra state, no second pass.

### Animated size read forced full recomposition

A color-splash transition read sizeAnimation.value in the composable body and passed it to Modifier.size. Every animation frame re-ran composition, layout, and draw.

The fix keeps a stable size and reads the animated value only inside drawBehind:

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

Composition and layout stay skipped for the whole animation.

### Modifier.rotate read during composition

Code used the by delegate on animateFloatAsState and passed the unwrapped float to Modifier.rotate. That forces a composition read on every frame.

Hold the State object and read .value inside graphicsLayer:

```kotlin
val rotationAnimation = animateFloatAsState(...)
Box(
    modifier = Modifier
        .fillMaxSize()
        .graphicsLayer { rotationZ = rotationAnimation.value },
)
```

The graphics layer updates in the draw phase with zero recompositions.

![Developer workspace with laptop showing code](https://images.unsplash.com/photo-1763568258187-a0d90864ed66?auto=format&fit=crop&w=800&q=80)

## What Google Photos and Google Health found

Photos engineers enabled the skill for code review. It caught backwards writes that read scroll or layout state during composition, screens that recomposed entirely because state was collected too high in the tree, missing lazy-list keys, and allocations inside drawBehind.

One subtle case checked scrollState.maxValue > 0 to enable verticalScroll. maxValue is computed during layout, so the read created a backwards write. The skill noted that verticalScroll already no-ops cleanly when content fits, so the check could be removed.

Health pointed the skill at the shared design system. It found a skeleton loader that kept an infinite animation running even when nothing was loading. After the fix, Perfetto traces on a Pixel Fold release build showed large reductions in composition and layout work.

## Practical steps to run it yourself

1. Install or update Android CLI and add the skill.
2. Make sure you can build a release variant with R8 enabled.
3. Ask the agent to audit a specific screen or the whole module and request before-and-after snippets.
4. Review the suggestions. The skill knows Strong Skipping Mode, so it should not push unnecessary @Immutable annotations.
5. Apply the changes, then confirm with Layout Inspector or a Perfetto trace on a physical device.
6. Pair the audit with headless preview rendering if you already use Android CLI’s preview commands. See the earlier guide on [analyzing APKs and rendering Compose previews](/blog/analyze-apk-render-compose-previews-android-cli/).

## Tips

- Start with release builds. Debug builds hide many frame issues.
- Ask for the seven areas explicitly if the first pass feels shallow.
- Prefer reading state inside draw or graphicsLayer lambdas for values that change every frame.
- Narrow collection scopes: move collectAsStateWithLifecycle into the smallest composable that actually uses the value.
- Re-run the skill after larger refactors. It stays current with the framework.

## Video overview

The Android Developers channel shows the skill in action:

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/v3C9uNATfx8"
    title="Catch common performance issues with the Jetpack Compose performance skill"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The jetpack-compose-performance skill gives AI agents the current rules for Compose UI speed. It finds backwards writes, over-broad recompositions, and animation reads that force extra work, while leaving modern patterns alone. Install it, point it at a screen, and check the suggested fixes against a real device trace. The same workflow already improved code inside Google Photos and Google Health.

## Sources

- Catching Jetpack Compose performance gotchas with your AI coding agent (Android Developers Blog, 15 December 2026): https://developer.android.com/blog/posts/jetpack-compose-performance-skill-ai-agent
- jetpack-compose-performance skill repository: https://github.com/android/skills/tree/main/jetpack-compose/jetpack-compose-performance
- Android CLI skills documentation: https://developer.android.com/tools/agents/android-cli
