---
title: "How to Use Android CLI for AI Agents and Compose Previews"
description: "Step-by-step guide to installing Android CLI and using it with AI agents for Compose previews, Crashlytics signals, and profiling."
pubDate: 2026-12-29T10:00:00
heroImage: "https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "developer", "ai-tools", "tutorials"]
noindex: false
---

Google expanded Android CLI on December 15, 2026, with commands that let AI agents render Jetpack Compose Previews, pull production crashes from Firebase Crashlytics, and capture performance traces without opening Android Studio.<grok type="render_inline_citation" citation_id="69" />

Android CLI is a command-line interface built for agents. It returns structured output so agents can call Android tools directly from any terminal, coding assistant, or CI pipeline. The latest release adds preview rendering, Crashlytics signals, device control, and official plugins for Google Antigravity, Claude Code, and OpenAI Codex.<grok type="render_inline_citation" citation_id="69" />

This guide shows how to install the tool, render Compose Previews, fetch crash data, and apply the commands in an agent workflow. For related device testing, see the guide on [agentic real-device testing with Android CLI skills](/blog/agentic-real-device-testing-android-cli-skills/).

## What the new Android CLI commands do

The December update focuses on closing the loop between code changes and verification. Agents can now check UI layouts, review production issues, and capture traces without switching tools.

Key additions include:

- `android preview` to list and render Compose `@Preview` functions to PNG images plus optional component-tree JSON.
- `android signals` to query Firebase Crashlytics for top crashes, ANRs, sample events, stack traces, and heap dumps.
- `android profiler` for system traces and JVM heap dumps on a connected device or emulator.
- Artifact analysis for APK, AAB, AAR, and JAR files with lower token use.
- Official plugins that install the CLI into Antigravity, Claude Code, and Codex.

Google reports that agents using the preview command finished UI tasks up to 77% faster in internal evaluations because they skip the full build-and-deploy cycle.<grok type="render_inline_citation" citation_id="75" />

![Developer working on a laptop with multiple phones nearby](https://images.unsplash.com/photo-1551650975-87deedd944c3?auto=format&fit=crop&w=800&q=80)

## Install Android CLI and update it

Download and install the latest version from the official page. On Linux or macOS you can use the one-line installer:

```bash
curl -fsSL https://dl.google.com/android/cli/latest/linux_x86_64/install.sh | bash
```

Replace the URL with the matching binary for your platform (darwin_arm64, windows_x86_64, etc.). After install, run `android update` to pull the newest commands. Confirm the tool is on your path with `android -h` or `which android`.

If you already have an older version, the update command is enough. Sign in to Google services when prompted so Crashlytics and device-streaming features can authenticate.

The CLI also ships as a plugin. In Antigravity look under Customizations → Build with Google. For Claude Code and Codex, add the marketplace from the android/android-cli-plugin repository and install with the documented two-command sequence.

## Render Compose Previews from the terminal

Agents work best when they can see the UI they just changed. The new `android preview` command does that without an emulator or IDE.

From your project root:

1. List available previews:
   ```bash
   android preview list :app
   ```
2. Render a specific preview by its fully qualified name:
   ```bash
   android preview render :app --fqn=com.example.app.ui.SettingsRowKt.SettingsRowPreview --output=./preview-output
   ```
3. Add `--component-tree` if you want JSON that describes layout bounds, semantics, and source locations.

The command builds the target if needed, renders each `@Preview` to a PNG, and writes the files locally. Multiple `@Preview` annotations on the same function produce separate images. Agents can then compare the output against a design or previous render and suggest fixes.

In internal tests this shortened the feedback loop enough for agents to complete UI work substantially faster. You still need a connected device or emulator only when you want to run the full app.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/8KVg1wWfTVE"
    title="Check out the latest Android CLI commands and Android skills"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Pull Crashlytics signals and profile performance

Production data is now available to agents through `android signals`. After you sign in, an agent can:

- List top crashes and ANRs.
- Break them down by device or OS version.
- Fetch sample events and full stack traces.
- Download heap dumps for out-of-memory issues as Perfetto traces.

Typical workflow: ask the agent to identify the highest-impact crash from the last seven days, retrieve the stack trace, and propose a fix. Then re-run the preview or a local test to confirm the change.

For performance, use `android profiler systemtrace` to record a Perfetto trace on a connected device and `android profiler heapdump capture` for JVM dumps. These commands let the agent diagnose startup latency or frame drops without leaving the terminal session.

Artifact analysis commands inspect APK or AAB contents while consuming fewer output tokens, which helps when an agent needs to check R8 optimizations or manifest entries.

![Close-up of an Android phone screen showing app interface](https://images.unsplash.com/photo-1607252650355-f7fd0460ccdb?auto=format&fit=crop&w=800&q=80)

## Tips for agent workflows

- Run `android skills list` and `android skills add` to equip the agent with official evaluation-backed skills for Compose performance, security, Wear OS, and Play policy checks.
- Keep the CLI updated; new subcommands appear frequently.
- Prefer the structured JSON output so the agent does not have to parse free-form text.
- Combine preview rendering with Crashlytics signals: fix a layout issue, then verify the same screen does not appear in recent crash reports.
- Use Device Hub or remote device reservation when you need to interact with a physical device (tap, swipe, screenshot) from the agent.
- Review agent proposals before merging. The tools give accurate data, but the final code change still needs human review.

## Conclusion

Android CLI turns common verification steps into commands any agent can call. Render Compose Previews in seconds, pull production Crashlytics data, and capture traces without opening Android Studio or waiting for a full deploy. Install the latest version, try the preview and signals commands on an existing project, and add the official plugin for the coding assistant you already use.

## Sources

- Android Developers Blog: Compose Previews, Crashlytics signals, profiling, and 40+ skills — https://developer.android.com/blog/posts/android-cli-skills-compose-previews-crashlytics-profiling
- Android CLI overview — https://developer.android.com/tools/agents/android-cli
- Android CLI release notes — https://developer.android.com/tools/agents/android-cli/release-notes
- YouTube: Check out the latest Android CLI commands and Android skills — https://www.youtube.com/watch?v=8KVg1wWfTVE
