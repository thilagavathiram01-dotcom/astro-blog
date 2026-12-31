---
title: "Android Bench 2.0: How to Evaluate Coding Agents"
description: "Learn how to use Android Bench 2.0 to evaluate coding agents on long-horizon Android tasks with continuous scoring, pass rates, and leaderboard insights."
pubDate: 2026-12-31T14:00:00
heroImage: "https://images.unsplash.com/photo-1517694712202-14dd9538aa97?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "ai-tools", "tutorials"]
noindex: false
---

Android developers now face a practical problem: how do you know which coding agent can actually finish multi-day work instead of just generating a plausible snippet? Android Bench 2.0 answers that with 30 long-horizon tasks that mirror real engineering.

Released on 17 September 2026, the update moves beyond the original benchmark’s small bug fixes. It tests agents on app creation, library migrations, new platform features, and cross-platform conversions. The highest pass rate on these tasks sits around 28%, far below the ~91% seen on the earlier task set.

## What Changed in Android Bench 2.0

The original Android Bench measured models on localized changes, often limited to one or two files and a few dozen lines. Frontier models saturated it. Version 2.0 raises the bar to tasks that take a human engineer multiple days or a week.

Four streams make up the 30-task set:

- App creation (9 tasks): Build a private multi-screen food-delivery app called Food Vibes from visual design mocks. Scope typically runs 1,200–5,500 lines across 20–70 files.
- Migrations (13 tasks): Upgrade production apps to modern libraries such as Retrofit to Ktor, RxJava to Coroutines, Hilt to Koin, or Navigation 2 to Navigation 3. Changes can span hundreds of files.
- New features (6 tasks): Add platform capabilities like Picture-in-Picture, Wear OS companion sync, home-screen widgets, or CameraX.
- App conversions (2 tasks): Convert Flutter or React Native apps to native Android with Jetpack Compose.

The dataset stays private to resist contamination. Greenfield work uses an internal codebase. Migrations target versions without public upstream patches. Conversion tasks have no existing native counterpart.

![Developer reviewing code on multiple screens](https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=800&q=80)

## Continuous Scoring Instead of Binary Pass/Fail

Binary scoring hides useful signal. An agent can refactor 40 screens to Jetpack Compose, wire up database tables, and satisfy 90% of requirements, yet fail one edge-case assertion and score 0%. Continuous scoring reports both a pass rate and a completion rate from 0.0 to 1.0.

The completion rate combines weighted factors:

- Functional correctness (runtime state, database persistence, core logic)
- Regression avoidance (existing tests still pass)
- Requirements adherence (instructions, library versions, architecture rules)
- Visual fidelity (layout and accessibility hierarchy)

Multipliers apply strict penalties. A build failure or cheating detection zeros the score. Legacy API misuse or foreign-language files in native tasks also cut the score. This gives model teams a hill-climbing signal and gives developers a clearer picture of partial progress.

Evaluation runs on a live Android emulator inside containerized environments aligned with the Harbor framework. Deterministic instrumentation tests check behavior and data. A multimodal judge (Gemini 3.5 Flash) compares screenshots and accessibility trees against references, ignoring noise such as status-bar timestamps.

## How Developers Use the Benchmark

You do not need to run the full suite yourself. The public leaderboard at d.android.com/bench shows current results for models and agent pairings.

1. Open the leaderboard and filter by task stream or model family.
2. Click a model card to inspect pass rate, completion rate, average cost, and failure modes.
3. Compare agent harnesses. Results include pairings such as GPT models with Codex and Gemini models with Google Antigravity. Harness design (prompt caching, tool windowing) affects token use and outcomes.
4. Map strengths to your workflow. Models handle deterministic transformations (Java-to-Kotlin, Retrofit-to-Ktor) well even at large scale. They struggle with runtime validation, missing dependency-injection graphs, breaking framework changes, and unreleased libraries.
5. Porting cross-platform apps remains an open challenge. No model reaches 100% pass rate; frontier models top out around 80% completion on that stream.

Each task runs five independent times to account for non-determinism. The methodology page at developer.android.com/bench/methodology/2 documents the full scoring formula, verification components, and contamination safeguards.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/O6iSbR7mFJ0"
    title="How Android Bench 2.0 pushes model evaluations"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical Tips for Agent Selection

Treat the leaderboard as one input, not the only one. Run a representative subset of your own tasks against the top candidates. Focus on the failure modes that matter for your codebase: large refactors, dependency upgrades, or new feature integration.

If you already use agent skills or custom tools, check how the evaluated agents interact with similar environments. Pairing the right model with a well-tuned harness often matters more than raw model ranking. Teams building agentic UIs can also review patterns in our guide on [Jetpack Compose agent interfaces](/blog/a2ui-jetpack-compose-agent-ui-guide/).

Watch for cost. The model cards surface average costs per task. Continuous scoring lets you see whether a cheaper model still delivers high completion rates on the streams you care about.

![Laptop with code editor open on a desk](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## What the Results Reveal

Across tiers, agents write new code more reliably than they refactor existing architecture. Success on migrations depends more on structural complexity than on raw line count. Models apply known patterns consistently across thousands of lines, yet falter when the task requires validating a running system or handling incomplete documentation.

The leaderboard continues to expand. Recent additions include Gemini 3.8 Flash, Gemini 3.7 Flash, GPT-6 variants, Anthropic Fable 5.1, Kimi K3, and Qwen 3.8 Max. OpenAI’s GPT-6 Astra held the top pass rate of 28% at the time of the 2.0 announcement.

## Looking Ahead

Android Bench 2.0 gives developers transparent data for choosing coding agents that can handle the scale of real Android work. Continuous scoring, multimodal checks on a live emulator, and agent-aware evaluation move the measurement closer to daily practice.

Check the live leaderboard and methodology for the latest numbers. Feedback on the task design and scoring continues to shape future releases.

## Sources

- Android Developers Blog: Android Bench 2.0: Pushing the frontier with challenging long-horizon tasks (17 September 2026)
- Android Bench 2.0 methodology: developer.android.com/bench/methodology/2
- Public leaderboard: d.android.com/bench
- Android Developers YouTube: How Android Bench 2.0 pushes model evaluations
