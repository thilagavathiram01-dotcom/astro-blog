---
title: "How to Audit Compose Performance with Android CLI Skills"
description: "Step-by-step guide to installing and using the jetpack-compose-performance skill in Android CLI to catch recomposition issues, backwards writes, and frame drops."
pubDate: 2026-12-28T18:00:00
heroImage: "https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "developer", "ai-tools"]
noindex: false
---

Android CLI now includes an official Jetpack Compose performance skill that teaches agents to scan UI code for common frame-dropping problems. Google Photos and Google Health teams already run it in code review to catch invalidation scopes and backwards writes. You can add the same skill in one command and ask an agent to audit your app.

The skill arrived with the December 15, 2026 Android CLI and skills update. It checks seven categories: state and stability, layouts, lazy layouts, animations, effects, graphics, and custom modifiers. A phone has roughly eight milliseconds to produce each frame on a 120 Hz display. Miss that budget and users notice stutter.

![Laptop screen showing code in a dark editor](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## Prerequisites

Install or update Android CLI first. The Linux one-liner is:

```bash
curl -fsSL https://dl.google.com/android/cli/latest/linux_x86_64/install.sh | bash
android update
```

Other platforms use the matching scripts or package managers listed on the Android CLI download page. Confirm with `android --version`.

Run the init step so the base skill is present:

```bash
android init
```

You need a project that uses Jetpack Compose and an agent that can read local skills (Antigravity, Claude Code, Codex, Gemini in Android Studio, or any agent that loads SKILL.md files). The skill works best on release builds with R8 enabled and baseline profiles generated for critical flows.

## Add the Compose performance skill

List available skills to confirm the catalog:

```bash
android skills list
android skills find compose
```

Add the performance skill to your project or agent environment:

```bash
android skills add jetpack-compose-performance
```

You can add several at once:

```bash
android skills add jetpack-compose-performance anr-audit-and-fix
```

Keep them current later with:

```bash
android skills update --all
```

The command places the skill where your agent expects it. Once installed, the agent can load the guidance automatically when you work on Compose UI.

## Run an audit

Open your agent and ask it to review the codebase. The official prompt is:

> Audit this app for Compose performance issues

You can expand it:

> Audit this app for Compose performance issues, and explain each finding with a before and after fix.

The skill first reminds the agent to check foundational items: release build configuration, R8 minification, and baseline profiles. It then walks the seven categories systematically rather than stopping at the first issue.

Common findings include non-lambda modifiers that read frequently changing state, accidental backwards writes inside layout callbacks, and animated values read during composition. The agent suggests concrete replacements, such as switching to contextual sizing or moving state reads outside composition.

![Smartphone showing an Android app interface](https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?auto=format&fit=crop&w=800&q=80)

## Pair with other Android CLI tools

The performance skill fits beside existing commands. After the agent proposes fixes, render the affected previews to confirm the layout still looks correct:

```bash
android preview list :app
android preview render --fqn com.example.app.ui.HomeScreenPreview --output ./previews/
```

For field issues that might relate to performance, query Crashlytics:

```bash
android signals crashes list
android signals crashes describe ISSUE_ID
```

See our earlier guides on [analyzing APKs and rendering Compose previews](/blog/analyze-apk-render-compose-previews-android-cli/) and [querying Crashlytics signals](/blog/query-crashlytics-android-cli-signals/) for the full command details.

If you use Antigravity, Claude Code, or Codex, install the official Android CLI plugin so the agent already knows the `android` commands. The plugin documentation lists the exact install lines for each environment.

## Tips for better results

- Always test the audit findings against a release build. Debug builds hide many performance problems because of ART verification overhead.
- Start with the skill's foundational checklist before diving into individual composables.
- Combine the skill with `android profiler` traces on a connected device when you need measured frame times rather than static analysis.
- Update skills regularly. The catalog expands, and guidance is tied to current APIs.
- Give the agent specific modules or packages when the codebase is large so the scan stays focused.

## Video overview

The Android Developers channel walks through the December CLI and skills update, including the Compose performance skill:

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/8KVg1wWfTVE"
    title="Check out the latest Android CLI commands and Android skills"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The jetpack-compose-performance skill gives agents current, evaluation-backed guidance for spotting recomposition and frame-budget problems that are easy to miss in generated UI code. Add it with one command, ask for an audit, and review the suggested fixes against rendered previews and field signals.

Install or update Android CLI, run `android skills add jetpack-compose-performance`, and try the audit prompt on your next Compose change. The official Android skills repository and the December 15 blog post contain the full list of skills and the exact categories the performance skill covers.

## Sources

- Compose Previews, Crashlytics signals, profiling, and 40+ skills (Android Developers Blog, December 15, 2026): https://developer.android.com/blog/posts/android-cli-skills-compose-previews-crashlytics-profiling
- Catching Jetpack Compose performance gotchas with your AI coding agent (Android Developers Blog): https://developer.android.com/blog/posts/jetpack-compose-performance-skill-ai-agent
- Android skills repository: https://github.com/android/skills
- Android CLI agent plugins documentation: https://developer.android.com/tools/agents/android-cli/agent-plugins
