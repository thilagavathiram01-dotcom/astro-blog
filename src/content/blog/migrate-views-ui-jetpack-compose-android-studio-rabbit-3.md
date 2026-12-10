---
title: "Migrate Views UI to Jetpack Compose with Android Studio Rabbit 3"
description: "Step-by-step guide to using the AI agent in Android Studio Rabbit 3 for Views-to-Compose migration with screenshot checks and feature flags."
pubDate: 2026-12-10T15:00:00
heroImage: "https://images.unsplash.com/photo-1730130054404-c2bd8e7038c2?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "ai-tools", "developer"]
noindex: false
---

Android is Compose-first. More than 72% of the top 1,000 apps already ship Jetpack Compose in production. Views remains in maintenance mode. New screens are straightforward in Compose. Existing XML layouts are the harder problem. They still work, so teams delay migration while shipping features.

Android Studio Rabbit 3, released on 9 December 2026, adds an AI-powered Views-to-Compose migration agent. The agent converts XML layouts and surrounding code into idiomatic Compose. It then takes screenshots before and after and compares them so the result matches what users already see. You choose the coding agent: Antigravity, Claude, Codex, or another one you have added.

This guide shows how to run your first migration, review the plan, roll out behind a feature flag, and verify the visual result.

![Developer working at dual-monitor coding setup](https://images.unsplash.com/photo-1730130054404-c2bd8e7038c2?auto=format&fit=crop&w=800&q=80)

## Why the migration agent matters

Manual migration from imperative Views to declarative Compose changes how state flows. You rewrite layouts, view binding, click handlers, and tests. The agent handles the mechanical work and produces Kotlin you review like any other change.

It covers:

- XML layouts, styles, and themes mapped to @Composable functions and your Compose theme
- Hosting code in Activities, Fragments, RecyclerView adapters, or custom Views
- View binding and interaction logic
- Existing unit and UI tests, adapted rather than discarded
- Build setup: Compose dependencies are added if the module lacks them

You do not have to convert the whole app at once. Compose and Views interoperate. Migrate one screen, keep shipping, then expand.

## Prerequisites

Update to Android Studio Rabbit 3. Open Settings > Tools > AI > Agents and confirm your preferred agent is connected. The migration runs on the agent you select.

After 17 December 2026 the built-in Gemini model provider is removed from the built-in agent. Developers move to the Antigravity agent for latest Gemini models and higher quota, or continue using the built-in agent with local models such as Gemma.

## Start a single-layout migration

1. Right-click a layout XML file in the Project view.
2. Choose **Migrate to Compose**. The same action appears under the editor context menu AI section and as a gutter icon at the top of the layout file.
3. The agent analyzes the layout and the code that hosts it. It writes a migration plan that covers state, interactions, custom drawing, and animations.
4. Comment on the plan if you want adjustments. The agent waits for your approval before it changes files.
5. Approve. The agent rewrites the layout into composables, updates the hosting code, adapts tests, and adds Compose dependencies if needed.

You can also start from **Code > Migrate Project to Compose** (or Find Action). The agent surveys all layouts, builds a prioritized roadmap, and recommends where to begin.

## Screenshot verification

The agent does not stop at code generation. It captures screenshots of the original UI and the new Compose screen, then compares them. Android Studio records the comparison in a visual audit report.

Screenshots come from your existing UI and screenshot tests when available. Otherwise the agent writes a test. If the screens still differ, the agent reports the differences instead of marking the migration complete.

Review the report before you merge. The visual evidence is stronger than a pure code diff.

![Person holding smartphone next to laptop during a coding session](https://images.unsplash.com/photo-1778146448308-149ff6244135?auto=format&fit=crop&w=800&q=80)

## Roll out behind a feature flag

You control how the Compose screen goes live:

- Put the new screen behind a feature flag. The agent uses your project's existing flag framework when it finds one. The original XML layout stays as a fallback.
- Or replace the layout directly. The agent cleans up the old XML and its references at the end.

A live timeline in the agent window shows the six migration stages, their status, and duration. It collapses to a slim bar while you work and flags when the agent needs input. Progress is saved with the conversation so you can resume later.

## Example of the transformation

A typical XML layout that inflates a button and sets a click listener becomes a composable. The agent produces something like this pattern (exact output depends on your layout and theme):

```kotlin
@Composable
fun LoginScreen(
    onLoginClick: () -> Unit,
    modifier: Modifier = Modifier
) {
    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(16.dp),
        verticalArrangement = Arrangement.Center
    ) {
        Button(onClick = onLoginClick) {
            Text("Log in")
        }
    }
}
```

The hosting Fragment or Activity is updated to call `setContent { LoginScreen(...) }` or to embed the composable via interoperability APIs. Tests are rewritten to use Compose testing APIs.

Always review the generated code against your design system and team conventions. The agent aims for idiomatic Compose; you still own the final quality.

## Practical tips for safe rollout

Start with two or three self-contained screens such as Settings or About. Check the output against your Compose theme and component library.

Keep the original XML until the feature flag is fully ramped and you have production metrics. Use the visual audit report as part of code review.

Because the result is ordinary Kotlin in your repository, it goes through the same CI, code review, and testing as every other change.

If you are already building agent-driven UI, the migration agent pairs well with A2UI. See our guide to [rendering agent UI with A2UI in Jetpack Compose](/blog/a2ui-jetpack-compose-agent-ui-guide/) for the complementary path where agents describe interactive surfaces.

## Watch the preview from Android Dev Summit

The feature was previewed at Android Dev Summit 2026. The keynote covers the agentic tooling direction that includes this migration capability.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/8Lmv7LGgL4E"
    title="Android Dev Summit 2026 keynote"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Android Studio Rabbit 3 turns Views-to-Compose migration into an agent-assisted workflow with plan review, screenshot verification, and controlled rollout. Update to Rabbit 3, select your agent, start with a single layout, approve the plan, and inspect the visual audit report.

Migrate one screen, ship behind a flag, and expand. The mechanical work is reduced; the review and ownership stay with you.

## Sources

- [Migrate your Views UI to Jetpack Compose with Android Studio](https://developer.android.com/blog/posts/migrate-views-ui-to-jetpack-compose) — Android Developers Blog
- [Android Studio Rabbit 3](https://developer.android.com/studio) — Android Developers
- [Android Dev Summit 2026 keynote](https://www.youtube.com/watch?v=8Lmv7LGgL4E) — Android Developers (YouTube)
- [Compose and Views interoperability](https://developer.android.com/develop/ui/compose/migrate/interoperability-apis) — Android Developers
