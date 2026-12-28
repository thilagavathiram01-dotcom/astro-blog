---
title: "Use Android CLI Skills for Faster AI Development"
description: "Step-by-step guide to install Android CLI, add official skills, and use Compose previews, Crashlytics, and agent plugins for better Android apps."
pubDate: 2026-12-28T12:00:00
heroImage: "https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "ai-tools", "developer", "tutorials", "how-to"]
noindex: false
---

Android developers now have official tools that let AI agents work directly with the Android toolchain. Google expanded the Android CLI and skills repository in December 2026 with Compose preview rendering, Crashlytics signals, device controls, profiling, and plugins for Antigravity, Claude Code, and Codex.<grok type="render_inline_citation" citation_id="22" />

These updates reduce guesswork for agents and keep them grounded in current platform guidance from developer.android.com. You can render UI previews without an emulator, pull production crash data, and apply specialized skills for security, performance, and migration tasks.

This guide shows how to install the tools, add skills, and put the new commands to work.

## Why Android CLI and Skills Matter for Agents

Most language models lack recent Android API details. Skills provide structured SKILL.md files with official patterns, samples, and evaluation-backed guidance. The CLI supplies structured commands and outputs so agents avoid trial-and-error on the toolchain.<grok type="render_inline_citation" citation_id="21" />

Internal testing showed agents completed UI tasks up to 77% faster with the preview command and ran overall tasks 25% faster with semantic input actions. Artifact analysis used 5.5x fewer output tokens than manual multi-step inspections.<grok type="render_inline_citation" citation_id="50" />

You can pair the CLI with any agent, including Antigravity, Claude Code, Codex, or others. Official plugins make setup faster.

![Developer workspace with laptop and phone showing code](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## Install Android CLI and Base Skill

Download the latest Android CLI from the official page and add it to your path. Then run these commands in your project directory:

1. Install or update the CLI if needed: `android update`
2. Initialize the base skill: `android init`
3. List available skills: `android skills list`
4. Add skills you need: `android skills add jetpack-compose-performance anr-audit-and-fix`
5. Keep them current: `android skills update --all`

The `android init` step installs the core android-cli skill so your agent knows the available commands. Skills install as markdown files that agents can load automatically when your prompt matches their metadata.<grok type="render_inline_citation" citation_id="30" />

For Antigravity, Claude Code, or Codex, install the official plugin instead of or in addition to the manual steps. In Antigravity, find it under Customizations > Build with Google. For Claude Code run:

```
claude plugin marketplace add android/android-cli-plugin
claude plugin install android-cli@android-cli-plugin
```

For Codex:

```
codex plugin marketplace add android/android-cli-plugin
codex plugin add android-cli@android-cli-plugin
```

The plugin adds the android-cli skill and, in Antigravity, deeper integration with interactive previews and Device Hub.<grok type="render_inline_citation" citation_id="42" />

## Render Compose Previews Without an Emulator

Agents work better when they can see the UI they generate. The new `android preview` command discovers and renders Jetpack Compose previews to PNG files, plus optional component tree JSON.

List available previews:

```
android preview list
```

Render a specific one:

```
android preview render --fqn com.example.MyComposable
```

Add `--component-tree` for structured output. This skips the full build-and-deploy loop for layout checks across screen sizes. Agents can verify preview states in seconds and catch layout issues early.<grok type="render_inline_citation" citation_id="50" />

If you already work with Compose previews in other workflows, this command fits the same process. See our earlier post on [analyzing APKs and rendering Compose previews](/blog/analyze-apk-render-compose-previews-android-cli/) for related inspection tips.

## Pull Production Crash Data with Signals

Fix bugs that exist in production without waiting for user reports. The `android signals` command brings Firebase Crashlytics data into the agent context after you sign in.

List top issues:

```
android signals crashes list
```

Break down by device or OS, inspect sample events, and get full stack traces with the describe command and `--include=stack`. For out-of-memory crashes, list, describe, and download heap dumps as Perfetto traces using the heaps subcommands.<grok type="render_inline_citation" citation_id="50" />

This lets your agent investigate real crashes, ANRs, and issues while you stay in the terminal or chat.

![Close-up of code on a computer screen](https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=800&q=80)

## Control Devices, Profile, and Analyze Artifacts

Reserve physical devices for agents with `android device remote`. Sign in, find a Cloud project, browse models, and create a reservation. For local work, `android device hub` opens a desktop window that mirrors and controls adb-connected devices.<grok type="render_inline_citation" citation_id="50" />

Interact with the UI using semantic selectors instead of coordinates:

```
android input tap --selector 'text=Submit'
```

This improves reliability for reproducing bugs and validating flows. Benchmarks showed 25% faster task execution.

Profile with `android profiler`: record system traces, capture JVM heap dumps, and manage sessions. Analyze APKs, AABs, AARs, and JARs in one call with `android analyze` to check DEX sizes and R8 optimizations. The single-call approach reduced output tokens significantly in evaluations.<grok type="render_inline_citation" citation_id="50" />

## Apply Specialized Skills for Security and Performance

More than 40 skills now cover domains from permissions and JNI security to Compose performance, iOS migration, Wear OS widgets, Android XR, and ML Kit GenAI. Add the ones that match your task:

```
android skills add android-permissions-security
android skills add jetpack-compose-performance
android skills add play-policy-insights
```

The Compose performance skill inspects UI across categories including layouts, animations, and state. Teams such as Google Photos and Google Health have used it in reviews to catch invalidation scopes and backwards writes that cause dropped frames. Prompt your agent with “Audit this app for Compose performance issues” after adding the skill.<grok type="render_inline_citation" citation_id="50" />

The Play Policy Insights skill reviews code, manifests, and SDKs against Google Play policies and can cross-check Data safety declarations before submission.

Skills stay environment-agnostic. They work in Android Studio, Antigravity, Claude, Codex, and other agents.<grok type="render_inline_citation" citation_id="30" />

## Tips for Productive Workflows

Update the CLI and skills regularly so agents see the latest guidance. Run `android skills update --all` at the start of a session. Combine the base CLI skill with one or two domain skills rather than loading everything at once.

Start with a clear prompt that matches a skill’s purpose, such as auditing permissions or optimizing Compose. Let the agent use structured CLI commands for verification instead of inventing shell sequences.

For multi-agent or CI setups, the same commands work in pipelines. Reserve remote devices only when local emulators cannot reproduce a hardware-specific issue.

## Watch a Practical Setup Walkthrough

This video covers installing Android CLI, adding skills, and configuring an agent so it can discover and use them in a project.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/QDdO3CR8EXw"
    title="Android CLI + Skills setup that actually works for AI Agents"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Android CLI and the expanded skills repository give agents reliable access to the official toolchain and current guidance. Render previews quickly, inspect production crashes, control devices, and apply targeted skills for security and performance without leaving your preferred agent.

Install the CLI, run `android init`, add the skills that match your current work, and start with a focused prompt. The tools reduce wasted turns and keep generated code closer to platform best practices.

## Sources

- [Compose Previews, Crashlytics signals, profiling, and 40+ skills](https://developer.android.com/blog/posts/android-cli-skills-compose-previews-crashlytics-profiling) — Android Developers Blog, December 15, 2026
- [Device Streaming and Android skills - available in Android CLI](https://android-developers.googleblog.com/2026/10/android-cli-device-streaming-and-skills.html) — Android Developers Blog
- [Agent plugins documentation](https://developer.android.com/tools/agents/android-cli/agent-plugins) — Android Developers
