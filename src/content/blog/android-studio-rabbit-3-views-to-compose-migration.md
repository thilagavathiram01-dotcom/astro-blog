---
title: "Migrate Views to Compose with Android Studio Rabbit 3"
description: "Use Android Studio Rabbit 3's AI agent to migrate XML Views layouts to Jetpack Compose with plan review, screenshot checks, and feature flags."
pubDate: 2026-12-15T19:00:00
heroImage: "https://images.unsplash.com/photo-1618477388954-7852f32655ec?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "how-to", "ai-tools"]
noindex: false
---

Android is Compose-first. More than 72% of the top 1,000 apps already use Jetpack Compose in production. Views remains in maintenance mode, so new features and tooling land in Compose first. Manual migration of existing XML screens is slow and hard to prioritize against new work.

Android Studio Rabbit 3 (2026.2.3), stable since early December 2026, adds a built-in Views to Compose migration that runs on the AI coding agent you choose. The agent converts layouts and surrounding code, checks the result with screenshots, and lets you roll out behind a feature flag.

This guide shows how to start a migration, review the plan, and ship the result safely. Pair it with adaptive layout patterns in our [mediaQuery Jetpack Compose guide](/blog/adaptive-layouts-mediaquery-jetpack-compose-guide/).

## Why migrate existing screens

Compose reduces boilerplate and improves state handling. Interoperability already lets you mix Views and Compose, so you can migrate one screen at a time while continuing to ship. The Rabbit 3 agent handles the mechanical work of turning XML into idiomatic @Composable functions, wiring hosts, and adapting tests.

It runs on Antigravity, Claude, Codex, or another agent you add in Settings > Tools > AI > Agents. After December 17, 2026, the built-in Gemini provider is removed; local models like Gemma remain available on the built-in agent.

![Laptop showing code on a desk with a plant](https://images.unsplash.com/photo-1618477388954-7852f32655ec?auto=format&fit=crop&w=800&q=80)

## Start a single-layout or project migration

Update to Android Studio Rabbit 3. Then choose or configure your agent.

Two entry points exist:

- Single layout: right-click a layout XML file and choose Migrate to Compose. The same action appears under AI in the editor context menu and as a gutter icon at the top of the file.
- Whole project: use Code > Migrate Project to Compose, or search for it in Find Action. The agent surveys layouts, builds a prioritized roadmap, and recommends a starting point.

The agent analyzes the layout plus state, interactions, custom drawing, and animations. It writes a migration plan. You can comment on the plan. It waits for your approval before changing code.

A migration covers:

- Layouts, styles, and themes become @Composable functions with previews. Themes map to your Compose theme; an existing one is reused when present.
- Host wiring for Activities, Fragments, RecyclerView adapters, or custom Views, plus view binding and interaction logic.
- Existing unit and UI tests are adapted rather than deleted.
- Build setup: Compose dependencies are added if the module lacks them.

## Screenshot verification and visual audit

The agent takes screenshots of the UI before and after migration and compares them. Screenshots come from your existing UI or screenshot tests, or from a test the agent writes. Android Studio records the comparison in a visual audit report. If differences remain, the agent reports what differs instead of marking the migration complete.

This gives concrete evidence rather than a pure code diff to review.

![Developer coding on a laptop](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## Review the plan and control rollout

You decide scope and rollout:

- Plan first: comment and approve before any edits.
- Feature flag: the agent detects an existing flag framework and can place the new Compose screen behind it. The original XML stays as fallback.
- Direct replace: the agent removes the old XML and references at the end.

Progress appears in the agent window as a timeline of six stages with status and duration. It collapses to a slim bar while you work, flags when input is needed, and saves progress with the conversation so you can resume later.

## Step-by-step first migration

1. Download and install Android Studio Rabbit 3 (2026.2.3). It supports AGP 7.1–9.5.
2. Open Settings > Tools > AI > Agents. Select or add Antigravity, Claude, Codex, or another supported agent. Sign in or provide an API key as required.
3. Right-click a self-contained layout (settings or about screen works well for a first try) and choose Migrate to Compose.
4. Review the proposed plan. Add comments if you want adjustments to theming, state handling, or specific interactions.
5. Approve. Track stages in the agent window. Inspect the visual audit report when screenshots finish.
6. Run the adapted tests and Compose previews. Adjust any remaining differences.
7. Optionally wrap the new screen behind a feature flag before full rollout.

Start with two or three isolated screens. Check output against your design system and Compose conventions, then expand.

## Tips for reliable results

- Prefer modules that already use Compose so theme reuse is straightforward.
- Keep custom drawing and complex animations in mind; review those sections of the plan carefully.
- Use the interoperability APIs to keep mixed screens running during incremental migration.
- File issues for any agent or Studio bugs through the standard Android Studio report channel.
- Combine with adaptive techniques such as mediaQuery for foldables and larger screens once the Compose version is in place.

## Conclusion

Rabbit 3 turns a high-friction manual rewrite into an agent-assisted workflow with plan approval, screenshot verification, and controlled rollout. Update Studio, pick your agent, start with a single layout, and review the evidence the tool produces. Incremental migration keeps shipping velocity high while you move the codebase to Compose-first.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/8Lmv7LGgL4E"
    title="Android Dev Summit 2026 keynote"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- [Migrate your Views UI to Jetpack Compose with Android Studio](https://developer.android.com/blog/posts/migrate-views-ui-to-jetpack-compose) — Android Developers Blog, December 9, 2026
- [Android Studio Rabbit 3 release notes](https://developer.android.com/studio/releases) — Android Developers
- [Android Dev Summit 2026 keynote](https://www.youtube.com/watch?v=8Lmv7LGgL4E) — Android Developers (preview of the migration feature)
