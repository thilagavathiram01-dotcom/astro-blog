---
title: "Audit Jetpack Compose Performance with AI Agent Skill"
description: "Install the official jetpack-compose-performance skill and use your AI coding agent to catch backwards writes, broad recompositions, and frame drops in Compose UI."
pubDate: 2026-12-27T16:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "developer", "tutorials", "how-to", "ai-tools"]
noindex: false
---

On a 120 Hz Android phone, each frame must finish in about 8.3 milliseconds. Miss that window and users notice stutter. AI coding agents write Compose code quickly, but they often miss subtle performance problems that cause dropped frames.

Google released the official jetpack-compose-performance skill on 15 December 2026. It teaches agents current Compose rules so they can audit and fix real bottlenecks instead of repeating outdated advice.

This guide shows how to install the skill, run an audit, and apply the kinds of fixes it found in sample and production code.

## Why unguided agents struggle with Compose performance

Agents without the skill often suggest wrapping every list in ImmutableList or adding @Immutable to data classes. Strong Skipping Mode already skips composables when instance equality holds, so those changes add churn without benefit.

They also stop after the first obvious issue. A screen can still contain backwards writes, overly broad recomposition scopes, or allocations inside drawBehind that drop frames under real scrolling.

The skill forces a systematic pass over seven areas: state and stability, layouts, lazy layouts, animations, effects, graphics, and custom modifiers. It checks production basics first—Release builds, R8, and Baseline Profiles—before looking at individual composables.

![Android phone showing code on screen](https://images.unsplash.com/photo-1551650975-87deedd944c3?auto=format&fit=crop&w=800&q=80)

## Install the skill in seconds

You need the Android CLI installed. Once it is ready, add the skill with one command:

```
android skills add jetpack-compose-performance
```

List all official skills if you want to pick others:

```
android skills list
```

The skill drops into your workspace. Your agent picks it up automatically when you work on Compose files. Prompt it directly:

Audit this app for Compose performance issues and explain each finding with a before and after fix.

The agent then walks the seven categories and reports concrete problems with suggested code changes.

## Common issues the skill catches

### Backwards writes

A backwards write happens when composition reads state that a later phase writes. Compose draws the first frame with stale data, then recomposes to correct it.

In Google’s Androidify sample, a headline stored placeholder size in mutableStateOf, read it during composition for an inline bot, then updated the same state inside onTextLayout (which runs in layout). The bot briefly overlapped text on resize.

The fix removes the state and callback. Use contextual em units instead:

```kotlin
Placeholder(
    width = 3.5.em,
    height = 3.5.em,
    placeholderVerticalAlign = PlaceholderVerticalAlign.TextCenter,
)
```

Compose resolves the size during text layout. No extra state or recomposition loop remains.

Another common pattern appears in scrollable sheets. Checking scrollState.maxValue > 0 during composition creates a read-before-write cycle. verticalScroll already handles the case when content fits, so the check is unnecessary.

### Animation and draw-phase reads

Reading an Animatable.value or animateFloatAsState directly in the composable body forces composition, layout, and draw on every frame.

Move the read inside drawBehind or graphicsLayer lambda. Give the parent a stable size such as fillMaxSize. The animation then updates only the draw phase.

For rotation, hold the State object and read .value inside Modifier.graphicsLayer { rotationZ = rotationAnimation.value }. Modifier.rotate(Float) forces a composition read; the graphicsLayer lambda does not.

### Broad recomposition scopes and lazy lists

Collecting state high in the tree recomposes the entire screen when only a child needs the data. Move collectAsStateWithLifecycle into the small composable that displays the value.

Lazy lists need stable keys and contentType. Missing them causes unnecessary item recomposition and breaks recycling. The skill flags these consistently.

Allocations inside drawBehind also show up. Prefer drawing from precomputed values or deferring work.

![Developer reviewing code on laptop](https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=800&q=80)

## Results from production teams

Google Photos and Google Health piloted the skill before public release. On Photos, it caught backwards writes from scroll or layout state, overly broad invalidation scopes, missing lazy list keys, and allocations inside drawBehind during code review.

Health applied it to the entire design system. One skeleton loader ran an infinite animation even when nothing was loading and wrote layout coordinates back into snapshot state. After the fix, Perfetto on a Pixel Fold Release build showed:

- 100 percent of idle animation frames eliminated
- Idle main-thread CPU time for five seconds dropped from 1,370 ms to 3 ms
- 42.5 percent less main-thread CPU across an eight-second navigation flow
- 1.7 times faster ListItem composition

These gains compound because design-system components appear on many screens.

## Tips for using the skill effectively

Profile on Release builds with R8 enabled. Debug builds hide real costs. Pair the skill with Perfetto traces when a screen still feels slow after the audit. The skill explains why a change helps; traces confirm the frame-time improvement.

Do not chase 100 percent skippability. Strong Skipping Mode already handles many unstable parameters. The skill knows this and avoids unnecessary annotations.

If you already use Android CLI for other tasks such as rendering Compose previews from an APK, the same agent workflow applies. See our guide on analyzing APKs and rendering Compose previews with Android CLI for related tooling.

Keep the skill updated with android skills update. Google refreshes it as Compose APIs evolve.

## Watch the official walkthrough

The Android Developers team published a short video that shows the skill in action on the same Androidify examples.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/v3C9uNATfx8"
    title="Catch common performance issues with the Jetpack Compose performance skill with Android CLI"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The jetpack-compose-performance skill gives AI agents the current rules they need to find real frame-dropping issues in Compose code. Install it once, prompt for an audit, and apply the before-and-after fixes it surfaces. Teams that used it on production code eliminated idle animation work and cut measurable CPU time on navigation flows.

Start with one screen that feels janky under scrolling or animation. The systematic pass across the seven categories usually reveals more than a manual review in the same time.

## Sources

- Android Developers Blog: Catching Jetpack Compose performance gotchas with your AI coding agent (15 December 2026)
- Official jetpack-compose-performance skill on the Android skills repository
- Android Developers YouTube: Catch common performance issues with the Jetpack Compose performance skill with Android CLI
