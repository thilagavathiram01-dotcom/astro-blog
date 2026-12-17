---
title: "Audit Jetpack Compose Performance with AI Agent Skill"
description: "Step-by-step guide to install the official Jetpack Compose performance skill and use AI agents to catch frame drops and recomposition issues."
pubDate: 2026-12-17T16:30:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "ai-tools", "developer"]
noindex: false
---

On a modern 120 Hz Android phone, your app has roughly 8.3 milliseconds to produce each frame. Miss that window and users notice stutter right away. Jetpack Compose makes UI fast to write, yet subtle performance problems like backwards writes or broad recomposition scopes still slip through code reviews.

Google released the official jetpack-compose-performance skill on 15 December 2026. It teaches AI coding agents how to inspect and refactor Compose UI with current framework knowledge. Teams at Google Photos and Google Health already use it to catch issues that are easy to miss in a diff.

This guide shows how to add the skill with Android CLI, run an audit, and apply the fixes it finds.

## Why Standard AI Agents Miss Compose Issues

Out-of-the-box agents often give outdated advice. They may suggest sprinkling @Immutable on every data class or wrapping every List in ImmutableList. With Strong Skipping Mode enabled in modern Compose, that extra work is frequently unnecessary and can even slow things down.

Agents also tend to stop after the first obvious problem. They fix one issue, see a green build, and leave two or three real frame-dropping bottlenecks untouched. The performance skill forces a systematic scan across seven areas instead of the path of least resistance.

![Android phone displaying app interface](https://images.unsplash.com/photo-1551650975-87deedd944c3?auto=format&fit=crop&w=800&q=80)

## Install the Skill with Android CLI

First install the Android CLI if you have not already. Then add the skill to your project with one command:

```bash
android skills add jetpack-compose-performance
```

The skill works with any agent that can read SKILL.md files, including Gemini in Android Studio, Claude Code, Cursor, and others. Once installed, ask the agent something like:

"Audit this app for Compose performance issues and explain each finding with a before and after fix."

Before diving into individual composables, the skill reminds the agent to check foundational prerequisites. Always test in Release builds with R8 enabled. Debug builds lie about performance because ART verification adds overhead. Generate Baseline Profiles for key user flows so the system optimizes the right code paths.

## The Seven Areas the Skill Audits

The skill walks through these categories systematically:

1. State, snapshots, and stability
2. Layouts and measurement
3. Lazy layouts
4. Animations and transitions
5. Effects and lifecycle
6. Graphics and custom drawing
7. Custom modifiers

It evaluates every @Composable function, modifier chain, and lazy-layout data model against the checklist rather than stopping after the first issue.

Common problems it surfaces include:

- Backwards writes: reading state in composition then writing it back from a layout or draw callback in the same frame.
- Overly broad recomposition scopes where an entire screen recomposes for a single child.
- Missing keys or content types on LazyColumn and LazyRow items.
- Allocations inside drawBehind or other draw-phase callbacks.
- Animated values accidentally read during composition instead of deferred to the draw phase.

## Real Example: Backwards Write in Text Layout

In one sample app the skill found an animated headline that updated bot size after text layout. The code looked harmless:

```kotlin
var botSize by remember { mutableStateOf(232.dp) }
Text(
    text = title,
    onTextLayout = { result ->
        botSize = if (result.hasVisualOverflow) 180.dp else 232.dp
    }
)
Icon(modifier = Modifier.size(botSize))
```

Writing back to state that composition already read creates a backwards write. Compose draws Frame 1 with the stale size, then triggers a second recomposition to snap to the correct size on Frame 2. Users see a brief jump.

The fix removes the MutableState and onTextLayout callback entirely. Use contextual em units instead:

```kotlin
Text(
    text = title,
    modifier = Modifier
)
Icon(modifier = Modifier.size(3.5.em))
```

Compose resolves em against the auto-sized font size during text layout. No extra state, no recomposition loop, and the bot appears at the correct size on the first frame.

![Laptop screen showing code editor](https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=800&q=80)

## How Google Teams Used It

On the Google Photos team, engineers enabled the skill for incoming Compose changes. It caught backwards writes from reading scroll or layout state back into composition, overly broad recomposition scopes, missing lazy list keys, and allocations inside drawBehind.

One subtle case checked scrollState.maxValue > 0 to enable scrolling on a sheet. That read during composition forced unnecessary work. The skill recommended deferring the read.

Another pattern it repeatedly found was narrowing composition invalidation scopes. Moving asynchronous collectAsStateWithLifecycle() calls out of a screen root and into the small child composable that actually displays the state lets the rest of the screen skip recomposition completely.

## Tips for Best Results

- Run the audit on Release builds with R8. Debug measurements mislead.
- Ask for before-and-after code so you can review the exact change.
- Combine with Perfetto traces or Macrobenchmark when the agent flags a potential issue. The skill teaches the agent what to look for; measurement confirms impact.
- Strong Skipping Mode already skips composables with unstable parameters when instance equality matches. Do not chase 100% skippability or add @Immutable everywhere.
- Prefer computedStateOf on Compose 1.13+ for simple condition checks. Reserve derivedStateOf for heavier calculations.
- Defer frequently changing state reads to lambda-based modifiers such as Modifier.offset { } or Modifier.graphicsLayer { } so they happen in layout or draw phase.

If you already use Android CLI skills for other tasks, this follows the same workflow. See our earlier post on [Android CLI skills for any agent](/blog/android-cli-skills-any-agent/).

## Conclusion

The jetpack-compose-performance skill turns AI agents into more reliable Compose reviewers. Install it with one command, run a systematic audit across the seven categories, and apply the concrete fixes it surfaces. Combined with Release builds, R8, and Baseline Profiles, it helps keep frame times under the 8.3 ms budget on high-refresh-rate devices.

Start with one screen that feels janky, let the agent scan it, and measure the difference. The same skill that helped Google Photos and Google Health catch subtle bugs is now available for every Android project.

## Sources

- Catching Jetpack Compose performance gotchas with your AI coding agent: https://developer.android.com/blog/posts/jetpack-compose-performance-skill-ai-agent
- Jetpack Compose performance skill: https://github.com/android/skills/tree/main/jetpack-compose/jetpack-compose-performance
- Android skills overview: https://developer.android.com/tools/agents/android-skills
- Practical performance problem solving in Jetpack Compose: https://developer.android.com/codelabs/jetpack-compose-performance

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/v3C9uNATfx8"
    title="Catch common performance issues with the Jetpack Compose performance skill with Android CLI"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
