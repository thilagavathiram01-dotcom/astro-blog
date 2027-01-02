---
title: "Use Android Skills for Play Policy and Compose Speed"
description: "Step-by-step guide to installing and using Play Policy Insights and Jetpack Compose performance skills with Android CLI for AI agents."
pubDate: 2027-01-02T10:00:00
heroImage: "https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "ai-tools", "tutorials", "developer"]
noindex: false
---

Google expanded Android skills past 40 entries in mid-December 2026. Two of the new ones directly address common agent failure points: Play Policy Insights and Jetpack Compose performance. These SKILL.md files ground agents in current official guidance so they stop inventing outdated patterns.

You install them once through Android CLI. After that, any agent that supports skills—Claude Code, Codex, Antigravity, or Gemini—can invoke them automatically when your prompt matches the skill metadata.

## Why These Two Skills Matter

Play Policy Insights reviews your code, manifest, and bundled SDKs against Google Play policies before you submit. It can also cross-check existing Data safety declarations. Agents often miss subtle policy rules because those rules change faster than model training cutoffs.

The Compose performance skill inspects UI code across seven categories: Layouts, Animations, State, and others. It flags problems such as non-lambda modifiers that read frequently changing state and accidental backwards writes. Google Photos and Google Health already run this skill in code review.

Both skills live in the official android/skills repository and are kept current by the Android team.

![Laptop showing code on a desk](https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=800&q=80)

## Install Android CLI and the Base Skill

Download the latest Android CLI from the official tools page and put the binary on your PATH. Then run:

```bash
android update
android init
```

`android init` installs the base android-cli skill so the agent knows the available commands. Confirm the version with `android --version`.

List every official skill:

```bash
android skills list --long
```

You should see play-policy-insights and jetpack-compose-performance among the 40+ entries.

## Add the Skills

Install both skills for every detected agent:

```bash
android skills add play-policy-insights jetpack-compose-performance
```

Or target a specific agent:

```bash
android skills add --agent=claude play-policy-insights
android skills add --agent=codex jetpack-compose-performance
```

To install every official skill at once:

```bash
android skills add --all
```

Skills install into agent-specific directories. For Claude Code and Codex you can also use the official Android CLI plugins instead of (or in addition to) the CLI skills commands. The plugin marketplace commands are:

```bash
# Claude Code
claude plugin marketplace add android/android-cli-plugin
claude plugin install android-cli@android-cli-plugin

# OpenAI Codex
codex plugin marketplace add android/android-cli-plugin
codex plugin add android-cli@android-cli-plugin
```

Keep skills fresh with:

```bash
android skills update --all
```

## Run a Play Policy Audit

Open your preferred agent and give a clear prompt. Example:

“Audit this Android project for Play Policy issues using the play-policy-insights skill. Check the manifest, permissions, and Data safety declarations.”

The skill supplies the current policy checklist and the exact files the agent should examine. It does not replace a final human review, but it catches the majority of issues that cause rejection.

You can also run the skill against a specific module or after you have already generated code. The agent will reference the SKILL.md instructions rather than relying on its pre-training data.

## Audit Compose Performance

For UI work, prompt:

“Audit this app for Compose performance issues. Focus on recomposition scope and backwards writes.”

The skill walks through the seven categories and points out common pitfalls that AI-generated code introduces. Because it is evaluation-backed, the guidance matches what the Android team recommends on developer.android.com.

Pair this with the `android preview` command if you want visual confirmation. List previews with `android preview list :app` and render them with `android preview render --fqn ...`. The earlier guide on analyzing APKs and rendering Compose previews covers those commands in detail: [How to Analyze APKs and Render Compose Previews with Android CLI](/blog/analyze-apk-render-compose-previews-android-cli/).

![Person coding at multiple monitors](https://images.unsplash.com/photo-1760199789455-49098afd02f0?auto=format&fit=crop&w=800&q=80)

## Practical Tips

- Install only the skills you need if token budgets are tight. The full set is useful for broad projects.
- Rename a skill if you customize it; otherwise `android skills add` will overwrite your changes on the next update.
- Run the policy skill before you create a release bundle. Run the Compose skill after every major UI change.
- Combine both skills with `android signals` when you need production crash data alongside the static audit.
- Official plugins for Claude Code and Codex surface the same commands without extra setup steps.

## Conclusion

Android skills close the gap between an agent’s training cutoff and the latest platform guidance. Adding Play Policy Insights and the Compose performance skill takes one CLI command each. Once installed, the agent uses official checklists instead of guessing.

Update Android CLI, add the two skills, and run the audits on your next feature branch. The official documentation and the android/skills repository remain the source of truth for every skill.

## Sources

- Android Developers Blog: Compose Previews, Crashlytics signals, profiling, and 40+ skills (15 December 2026)
- Official Android skills overview and command reference
- Android skills GitHub repository
- Android CLI agent plugin documentation for Claude Code and Codex

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/8KVg1wWfTVE"
    title="Check out the latest Android CLI commands and Android skills"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
