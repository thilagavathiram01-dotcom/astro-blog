---
title: "How to Render Compose Previews and Query Crashlytics with Android CLI"
description: "Step-by-step guide to Android CLI preview render and signals commands for faster Compose checks and production crash analysis with agents."
pubDate: 2026-12-22T14:00:00
heroImage: "https://images.unsplash.com/photo-1517694712202-14dd9538aa97?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "developer", "tutorials", "how-to"]
noindex: false
---

Android CLI now lets agents and developers render Jetpack Compose Previews to PNG images and pull live Firebase Crashlytics data without opening Android Studio or an emulator. These updates from the December 15, 2026 release cut UI verification time and surface production issues directly in the terminal.<grok type="render_inline_citation" citation_id="464" />

Agents that previously waited on full builds or manual console checks can now complete layout tasks up to 77% faster in internal evaluations. The same workflow brings heap dumps and stack traces into the agent context so fixes start from real user data.<grok type="render_inline_citation" citation_id="464" />

![Android developer workspace with laptop and phone](https://images.unsplash.com/photo-1607252650355-f7fd0460ccdb?auto=format&fit=crop&w=800&q=80)

## Why These Commands Matter for Agent Workflows

Android CLI is built for agents. Commands return structured output that models can parse without guessing. The new `android preview` and `android signals` commands close two common gaps: visual verification of Compose UI and awareness of production crashes.<grok type="render_inline_citation" citation_id="464" />

Without them, agents either request screenshots from a human or ignore field data until a developer pastes logs. With them, an agent can render a Preview, inspect the component tree, then query the top Crashlytics issues for the same module in one session.

For setup of the base skill and agent plugins, see the existing guide on [using Android CLI skills with any agent](/blog/android-cli-agent-skills/).

## Render Compose Previews Headlessly

Start by listing available Previews in your module:

```bash
android preview list :app
```

This returns the fully qualified names of `@Preview` functions. Pick one and render it:

```bash
android preview render :app \
  --fqn=com.example.HomeScreenPreview \
  --component-tree \
  --output=./previews
```

The command builds the target if needed, renders the Preview to a PNG, and writes a component-tree JSON when `--component-tree` is set. No emulator or IDE is required. Agents finish UI tasks up to 77% faster because they skip the full deploy loop.<grok type="render_inline_citation" citation_id="464" />

![Mobile app development on a smartphone](https://images.unsplash.com/photo-1551650975-87deedd944c3?auto=format&fit=crop&w=800&q=80)

You can render multiple Previews from the same function. The output directory contains one PNG per Preview plus the optional JSON with positions, semantics, and source locations. Run `android preview release` when finished to free renderer resources.

## Query Production Crashlytics Signals

Sign in once with `android auth login`. Then list accessible Firebase projects:

```bash
android signals context --firebase-app=1:123456789:android:abcdef
```

Use the returned app ID to list top crashes:

```bash
android signals crashes list \
  --firebase-app=1:123456789:android:abcdef \
  --timeframe=24h \
  --format=json
```

Add facets for device or OS breakdown, samples for example events, and `describe --include=stack` for full traces. For out-of-memory crashes, download heap dumps as Perfetto traces:<grok type="render_inline_citation" citation_id="464" />

```bash
android signals heaps list --firebase-app=1:123456789:android:abcdef
android signals heaps download --id=HEAP_ID --output=./heaps
```

Agents can now investigate field issues without a human opening the Crashlytics console. Pair this with the earlier [Crashlytics signals guide](/blog/query-crashlytics-android-cli-signals/) for more filter examples.

## Combine Both in One Agent Loop

A practical agent prompt looks like this:

1. Run `android preview list :app` and render the changed screen.
2. Inspect the PNG and component tree for layout problems.
3. Run `android signals crashes list` filtered to the last 24 hours.
4. If an OOM appears, download the heap dump and correlate with the Preview state.

This closes the loop between local UI changes and production impact. Official plugins for Antigravity, Claude Code, and Codex install the same commands automatically.<grok type="render_inline_citation" citation_id="464" />

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/8KVg1wWfTVE"
    title="Check out the latest Android CLI commands and Android skills"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for Reliable Results

- Update Android CLI with `android update` before starting so you have the December 2026 commands.
- Use `--format=json` on signals commands so agents can parse results without extra processing.
- Keep Previews simple. Complex ones that load network data or require device features will fail headlessly.
- Test on a physical Pixel running Android 17 or higher if you also want to verify time-based GC behavior alongside signals.<grok type="render_inline_citation" citation_id="506" />

## Conclusion

Android CLI’s preview render and signals commands give agents eyes on Compose layouts and ears on production crashes in the same terminal session. The 77% faster UI tasks and direct heap-dump access remove two common handoffs. Install the latest CLI, add the relevant skills, and run the commands on your next feature branch.

## Sources

- Compose Previews, Crashlytics signals, profiling, and 40+ skills — Android Developers Blog, 15 December 2026: https://developer.android.com/blog/posts/android-cli-skills-compose-previews-crashlytics-profiling
- android preview command reference: https://developer.android.com/tools/agents/android-cli/commands/preview
- Check out the latest Android CLI commands and Android skills (YouTube): https://www.youtube.com/watch?v=8KVg1wWfTVE
- How it works: time-based garbage collection triggering — Android Developers Blog, 17 December 2026: https://developer.android.com/blog/posts/time-based-garbage-collection-triggering
