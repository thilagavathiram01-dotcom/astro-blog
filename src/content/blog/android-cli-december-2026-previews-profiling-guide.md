---
title: "Android CLI December 2026: Previews, Profiling Guide"
description: "Step-by-step guide to December 2026 Android CLI updates for headless Compose previews, Crashlytics signals, profiling, device hub, and 40+ skills."
pubDate: 2026-12-16T10:00:00
heroImage: "https://images.unsplash.com/photo-1778146476147-5f8d4bd03c79?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "developer", "ai-tools"]
noindex: false
---

Android CLI received a major update on 15 December 2026. The release adds headless Compose Preview rendering, production Crashlytics signals, system tracing and heap dumps, live device mirroring, semantic UI input, and official agent plugins. The skills repository now holds more than 40 skills across 20 domains.

Agents that use these commands finish UI tasks up to 77% faster in internal evaluations. Semantic input alone cut overall task time by 25%. The tools work from any terminal, CI pipeline, or coding agent.

![Laptop and smartphone on a developer desk with tools](https://images.unsplash.com/photo-1778146476147-5f8d4bd03c79?auto=format&fit=crop&w=800&q=80)

## What the December update adds

The new commands sit on top of the existing Android CLI surface. You install or update with one command, then call structured subcommands that return text or JSON. No Android Studio window is required for the core inspection and rendering steps.

Key additions include:

- `android preview` to list and render Jetpack Compose `@Preview` functions to PNG and component-tree JSON
- `android signals` to query Firebase Crashlytics crashes, ANRs, and heap dumps
- `android profiler` for Perfetto system traces and JVM heap dumps on a connected device
- `android analyze` for APK, AAB, AAR, and JAR size and R8 metrics
- `android device hub` for a desktop mirror window and `android device remote` for physical device streaming
- `android input` for semantic taps, scrolls, and text entry by accessibility selectors
- Official plugins for Antigravity, Claude Code, and OpenAI Codex

The skills catalog grew with items such as jetpack-compose-performance, play-policy-insights, anr-audit-and-fix, and adaptive layouts. Teams at Google Photos and Google Health already run the Compose performance skill in review.

## Render Compose Previews headlessly

Agents need visual confirmation of layout changes. The preview commands deliver that without an emulator or IDE.

List available previews in a module:

```bash
android preview list :app
```

Render a specific one:

```bash
android preview render --fqn com.example.app.ui.HomeScreenPreview --output ./previews/
```

Add `--component-tree` for a JSON structure. The process builds the target on the host machine and writes PNG files. Internal tests showed agents completed UI tasks up to 77% faster when they could render and verify previews directly.

Pair this with the earlier guide on [analyzing APKs and rendering Compose previews](/blog/analyze-apk-render-compose-previews-android-cli/) for the full October baseline, then layer the December improvements.

![Hand holding a smartphone that displays source code](https://images.unsplash.com/photo-1757165792338-b4e8a88ae1c7?auto=format&fit=crop&w=800&q=80)

## Query production Crashlytics signals

Fix issues that already reach users. After `android login`, list projects and apps:

```bash
android signals context --firebase-app YOUR_APP_ID
```

List top crashes:

```bash
android signals crashes list
```

Break down by device or OS with facets, pull samples, and describe full stack traces. For out-of-memory events, download heap dumps:

```bash
android signals heaps list
android signals heaps download HEAP_ID --output ./heaps/
```

The data arrives deobfuscated when R8 mappings are present. Agents can triage field issues and propose fixes without opening the Firebase console.

## Profile, analyze, and control devices

Capture system traces for startup or frame drops:

```bash
android profiler systemtrace
```

Capture a heap dump on a connected device:

```bash
android profiler heapdump capture
```

Inspect an artifact for size and optimization:

```bash
android analyze --format=json app-release.apk
```

Internal evaluations reported 5.5x fewer output tokens than multi-step manual inspections. Launch a live mirror window:

```bash
android device hub
```

Reserve a remote physical device with the remote subcommands after authentication. Semantic input lets agents tap by text or ID instead of coordinates, improving reliability and speed.

## Add skills and agent plugins

Keep the CLI current:

```bash
android update
android init
```

List and add skills:

```bash
android skills list
android skills add jetpack-compose-performance
android skills add play-policy-insights
android skills update --all
```

The Compose performance skill audits seven categories: state and stability, layouts, lazy layouts, animations, effects, graphics, and custom modifiers. Ask your agent to audit a screen; it flags backwards writes and invalidation scope problems. The Play Policy Insights skill reviews manifests, permissions, and data-safety declarations before submission.

Install the official plugins:

```bash
# Claude Code
claude plugin marketplace add android/android-cli-plugin
claude plugin install android-cli@android-cli-plugin

# OpenAI Codex
codex plugin marketplace add android/android-cli-plugin
codex plugin add android-cli@android-cli-plugin
```

In Antigravity the plugin appears under Customizations > Build with Google and integrates interactive previews plus Device Hub next to the chat.

## Step-by-step workflow

1. Install or update Android CLI and run `android init`.
2. Add the skills that match your current task: compose-performance, anr-audit-and-fix, or play-policy-insights.
3. List and render key Compose previews to confirm layout changes.
4. Sign in and query recent Crashlytics issues for the current version.
5. If memory or frame issues appear, capture a local profiler trace or download a field heap dump.
6. Run `android analyze` on the release artifact before upload.
7. Open Device Hub or reserve a remote device for final visual checks.

Agents that receive the structured command outputs stay inside their normal loop. Humans keep the same terminal for quick checks.

## Tips

- Prefer JSON output when an agent or script will parse the result.
- Render only the previews you need; full-project renders still trigger a build.
- Re-authenticate with `android login` if signals commands return permission errors.
- Keep skills fresh with `android skills update --all` after each CLI update.
- Combine semantic input with Device Hub when you need both automated steps and human observation.

## Video overview

The Android Developers channel walks through the new Compose performance skill that pairs with these CLI updates:

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/v3C9uNATfx8"
    title="Catch common performance issues with the Jetpack Compose performance skill with Android CLI"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The December 2026 Android CLI release moves visual checks, field crash data, profiling, and policy review into ordinary terminal commands. Agents complete UI work faster when they can render previews and query signals without context switches. Humans gain the same tools for quick local validation.

Update the CLI, add the relevant skills, and run one preview plus one signals query on your next change. The official blog post and command reference pages list every flag and option.

## Sources

- Compose Previews, Crashlytics signals, profiling, and 40+ skills — Android Developers Blog, 15 December 2026: https://developer.android.com/blog/posts/android-cli-skills-compose-previews-crashlytics-profiling
- Catching Jetpack Compose performance gotchas with your AI coding agent — Android Developers Blog, 15 December 2026: https://developer.android.com/blog/posts/jetpack-compose-performance-skill-ai-agent
- Android CLI command reference: https://developer.android.com/tools/agents/android-cli/commands
- Android skills repository: https://github.com/android/skills
