---
title: "How to Use Android CLI Skills for Compose Previews and Crashlytics"
description: "Step-by-step guide to Android CLI updates: render Compose previews to PNG, pull Crashlytics signals, add official plugins for Antigravity, Claude Code and Codex."
pubDate: 2026-12-28T18:00:00
heroImage: "https://images.unsplash.com/photo-1778146476147-5f8d4bd03c79?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "developer", "tutorials", "how-to", "ai-tools"]
noindex: false
---

Google expanded Android CLI and its skills repository in mid-December 2026. The update adds Compose preview rendering to PNG without an IDE or emulator, Firebase Crashlytics signals for production crashes, live device hub mirroring, system profiling, artifact analysis, and official plugins for Google Antigravity, Claude Code, and OpenAI Codex.

Android CLI is an agent-first command-line tool. It gives structured commands and outputs so any coding agent can interact with the Android toolchain from a terminal, agent chat, or CI pipeline. This guide shows the practical steps to install, use the new commands, and add the skills that ground agents in official Android practices.

![Laptop and phone workspace for Android development](https://images.unsplash.com/photo-1778146448308-149ff6244135?auto=format&fit=crop&w=800&q=80)

## What the December update adds

The [Android Developers Blog post](https://developer.android.com/blog/posts/android-cli-skills-compose-previews-crashlytics-profiling) lists these capabilities:

- `android preview` to list and render Jetpack Compose Previews to PNG plus optional component-tree JSON.
- `android signals` to pull Crashlytics crashes, ANRs, sample events, stack traces, and heap dumps after signing in.
- `android device remote` and `android device hub` for discovering, reserving, and mirroring physical devices.
- `android input` for semantic UI interaction (tap, scroll, swipe, type by accessibility selector).
- `android profiler` for system traces and JVM heap dumps.
- `android analyze` for APK, AAB, AAR, and JAR inspection including R8 details.
- Official plugins for Antigravity, Claude Code, and Codex.

Internal evaluations cited in the post show agents using `android preview` completed UI tasks up to 77% faster. Semantic input was 25% faster overall. Artifact analysis used 5.5x fewer output tokens than multi-step manual checks.

The skills repository now exceeds 40 skills across 20 domains. New or updated ones cover permission security, JNI security, ANR fixes, Compose performance, iOS-to-Android migration, adaptive layouts, Wear OS widgets, and more.

## Step 1: Install or update Android CLI

Download the latest binary from the official link in the blog or run `android update` if you already have it. Then initialize the base skill:

```bash
android init
```

List available skills:

```bash
android skills list
```

Or search for a specific area:

```bash
android skills find compose
```

Add the ones you need:

```bash
android skills add jetpack-compose-performance anr-audit-and-fix
```

Keep them current with `android skills update --all`.

## Step 2: Render Compose Previews without an emulator

Agents and developers can now inspect UI without a full build-and-deploy cycle.

1. Discover previews in the project:
   ```bash
   android preview list
   ```
2. Render a specific composable by fully-qualified name:
   ```bash
   android preview render --fqn com.example.app.MyComposable
   ```
3. Add the component tree if needed:
   ```bash
   android preview render --fqn com.example.app.MyComposable --component-tree
   ```

The command writes PNG files. In testing, this cut UI verification time dramatically because agents no longer wait on emulator startup.

![Developer typing code on a laptop](https://images.unsplash.com/photo-1780253256194-34e5867ccb8c?auto=format&fit=crop&w=800&q=80)

## Step 3: Bring production Crashlytics data to the agent

After `android auth login` and selecting a Firebase project:

- List top issues: `android signals crashes list`
- Break down by device or OS: use the facets option
- Inspect a full stack: `android signals crashes describe --include=stack`
- Download heap dumps for OOM cases: `android signals heaps download`

This lets an agent investigate a production crash without leaving the terminal or chat. You still control which projects and apps are linked.

## Step 4: Add the official plugins

For Claude Code:

```bash
claude plugin marketplace add android/android-cli-plugin
claude plugin install android-cli@android-cli-plugin
```

For OpenAI Codex:

```bash
codex plugin marketplace add android/android-cli-plugin
codex plugin add android-cli@android-cli-plugin
```

In Google Antigravity the plugin appears under Customizations > Build with Google. It adds interactive Compose Previews and Device Hub next to the chat.

## Step 5: Use skills for performance and policy checks

Add the Compose performance skill:

```bash
android skills add jetpack-compose-performance
```

Then ask the agent: “Audit this app for Compose performance issues.” The skill checks seven categories including layouts, animations, and state. Teams such as Google Photos and Google Health already use it in code review to catch invalidation scope and backwards-write problems.

The Play Policy Insights skill reviews code, manifest, and SDKs against Google Play policies and can cross-check Data safety declarations:

```bash
android skills add play-policy-insights
```

## Tips for reliable agent workflows

- Run `android init` and `android skills update --all` regularly so agents see the latest guidance.
- Prefer semantic selectors with `android input` instead of coordinate guesses.
- Combine preview rendering with the Compose performance skill before merging UI changes.
- Keep Crashlytics project access limited to the accounts and apps you intend the agent to see.
- Test the full loop on a small composable first, then scale to larger screens.

## Conclusion

The December Android CLI and skills update shortens the loop between writing code and verifying it. Agents can now render previews, inspect production signals, profile performance, and analyze artifacts without leaving the conversation. Official plugins make the same tools available inside Antigravity, Claude Code, and Codex.

Start by installing the CLI, adding the Compose performance skill, and rendering one preview. The official blog and the skills repository list every command and skill with evaluation-backed guidance.

If you are also building agents that run on the device itself, see our earlier guide on [ADK for Kotlin 1.0](/blog/adk-kotlin-1-0-android-agents/).

## Sources

- [Compose Previews, Crashlytics signals, profiling, and 40+ skills — Android Developers Blog](https://developer.android.com/blog/posts/android-cli-skills-compose-previews-crashlytics-profiling) — 15 December 2026
- [Android CLI documentation](https://developer.android.com/tools/agents/android-cli)
- [Android skills repository](https://developer.android.com/tools/agents/android-skills)
- [Build Android apps with Claude Code — YouTube](https://www.youtube.com/watch?v=rPcjWly94No)

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/rPcjWly94No"
    title="Build Android apps with Claude Code"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
