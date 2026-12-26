---
title: "Render Compose Previews and Analyze Crashes with Android CLI"
description: "Step-by-step guide to using Android CLI for Jetpack Compose preview rendering and Firebase Crashlytics signals."
pubDate: 2026-12-26T12:00:00
heroImage: "https://images.unsplash.com/photo-1605379399642-870262d3d051?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "developer", "tutorials", "how-to", "ai-tools"]
noindex: false
---

Android CLI now lets agents and developers render Jetpack Compose Previews to images and pull real production crash data without opening Android Studio. Google released these updates on 15 December 2026. The changes speed up UI checks and close the loop between code changes and field issues.

Agents that can see their own output finish UI tasks faster. Teams that can query Crashlytics from the same terminal spend less time switching tools. This guide shows the practical steps to install the tools, render a preview, and investigate a crash.

## What the December 2026 updates include

Android CLI is a command-line interface built for agents. It returns structured output that models can parse. The latest release adds several commands that work in a terminal, an agent session, or CI.

The `android preview` command lists and renders `@Preview` functions to PNG files. You can also request a component tree JSON. No emulator or IDE is required. Internal evaluations showed agents completed UI tasks up to 77% faster with this command.

The `android signals` command queries Firebase Crashlytics. After authentication you can list top crashes and ANRs, break them down by device or OS version, view sample events, and inspect full stack traces. For out-of-memory cases the command can list and download heap dumps as Perfetto traces.

Other additions include semantic UI input, system tracing, APK analysis, and official plugins for Google Antigravity, Claude Code, and OpenAI Codex. The Android skills repository now holds more than 40 skills, including one that audits Compose performance.

![Developer workspace with multiple monitors showing code and a smartphone](https://images.unsplash.com/photo-1605379399642-870262d3d051?auto=format&fit=crop&w=800&q=80)

## Install and update Android CLI

Start by installing or updating the CLI. Run `android update` if you already have it. Then run `android init` to set up the base skill. Confirm the version with `android --version`.

Sign in for Crashlytics access with `android auth login`. This opens a browser for Google account authorization. After login, run `android signals context` to list the Firebase projects and Android apps your account can access. Note the Firebase app ID. It looks like `1:123456789012:android:abcdef0123456789`. This ID differs from your Gradle applicationId.

Keep the CLI and skills current. Use `android skills update --all` after adding new skills.

## Render a Compose Preview from the terminal

Open a terminal in your project root. List available previews:

```
android preview list :app
```

The output shows fully qualified names. Render one to a PNG:

```
android preview render :app --fqn=com.example.app.ui.SettingsRowKt.SettingsRowPreview --output=./preview-output
```

Add `--component-tree` if you want the JSON hierarchy with positions and source locations. The command builds the target if needed and writes the files locally. Agents can open the PNG to verify layout, spacing, and state without deploying to a device.

This removes the old build-and-deploy loop for simple visual checks. Multiple `@Preview` annotations on the same function render separately.

## Investigate production crashes with android signals

With your Firebase app ID ready, list the top crashes from the last seven days:

```
android signals crashes list --firebase-app=1:123456789012:android:abcdef0123456789 --type=crash --sort-by=users --limit=5
```

Issue IDs are prefixed with `firebase/`. Describe one in detail:

```
android signals crashes describe firebase/ISSUE_ID --firebase-app=1:123456789012:android:abcdef0123456789 --include=stack
```

Add more flags such as `--include=stack,metadata,logs,keys` for richer output. Filter by app version or timeframe (`24h`, `7d`, `30d`). Switch `--type=anr` or `--type=non-fatal` as needed.

For OOM crashes, list heap dumps:

```
android signals heaps list --firebase-app=1:123456789012:android:abcdef0123456789
```

Download a specific dump as a Perfetto trace with the download subcommand. Agents can then use the stack trace and heap data to propose fixes grounded in real production events.

![Smartphone displaying lines of code on its screen](https://images.unsplash.com/photo-1650234083227-74c0700b295a?auto=format&fit=crop&w=800&q=80)

## Add the Compose performance skill

The new `jetpack-compose-performance` skill inspects UI code across seven categories including layouts, animations, and state. It catches common issues such as non-lambda modifiers that read changing state or accidental backwards writes that force extra recompositions.

Install it:

```
android skills add jetpack-compose-performance
```

Then ask your agent to audit the app. Teams at Google Photos and Google Health have used similar checks in code review. The skill pairs well with the preview renderer: generate a preview, audit the composable, and re-render to confirm the fix.

## Tips for daily use

Scope Firebase access carefully. Agents that can read production Crashlytics data should use accounts with least-privilege access. Store the app ID in `~/.androidrc` to avoid repeating the flag.

Combine commands. An agent can render a preview, detect a layout problem, apply a fix, and re-render in one session. For crashes it can pull the stack, locate the matching source, and propose a patch.

Official plugins simplify setup in Antigravity, Claude Code, and Codex. Install them from the marketplace so the agent knows the new commands without extra prompting.

Test the signals commands on a staging app first. Confirm that heap dumps and sample events appear as expected before relying on them for production triage.

## Related reading

For more on Android CLI workflows that render previews and analyze APKs, see our earlier guide on [analyzing APKs and rendering Compose previews](/blog/analyze-apk-render-compose-previews-android-cli/).

## Video overview

This video from the Android Developers team covers the new CLI commands for previews, Crashlytics signals, and related skills:

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/8KVg1wWfTVE"
    title="Check out the latest Android CLI commands and Android skills"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- Android Developers Blog: Compose Previews, Crashlytics signals, profiling, and 40+ skills (15 December 2026)
- Android CLI command reference for `android preview` and `android signals`
- Official Android skills repository

These updates turn the terminal into a stronger partner for both agents and developers. Render a preview today, then query your top crash. The loop from code to verification to production data is shorter than it was last month.
