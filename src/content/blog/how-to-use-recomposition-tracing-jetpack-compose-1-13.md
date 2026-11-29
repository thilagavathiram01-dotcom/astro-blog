---
title: "How to Use Recomposition Tracing in Jetpack Compose 1.13"
description: "Step-by-step guide to setting up and reading recomposition traces in Jetpack Compose 1.13 to identify which state changes cause extra UI updates."
pubDate: 2026-11-29T16:00:00
heroImage: "https://images.unsplash.com/photo-1587620962725-abab7fe55159?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "how-to", "developer"]
noindex: false
---

Jetpack Compose 1.13, stable since 18 November 2026, adds recomposition tracing. Layout Inspector shows how often a composable runs again. It does not show which state write caused the run. Recomposition tracing fills that gap inside a Perfetto system trace.

You add one dependency, run an official Python script, and open the resulting zip in Perfetto. A state write then displays its call stack and an arrow that points to the recomposition it triggered. Use this when counts look high and you need the exact line that changed the value.

![Developer analyzing code on a laptop](https://images.unsplash.com/photo-1555099962-4199c345e5dd?auto=format&fit=crop&w=800&q=80)

## What recomposition tracing adds

Composition tracing already puts individual composable functions into system traces. Recomposition tracing adds the state reads and writes that schedule those functions. For every relevant read or write it records the state’s string form and the stack trace of the line that touched it.

Official docs note the higher overhead. Capture these traces only while you debug. Turn the feature off before you measure frame times or jank. The same 1.13 release also ships computedStateOf and a static performance skill; tracing shows you whether those changes actually reduce work.

## Requirements and setup

You need three things.

1. Compose BOM 2026.11.01 or later (this pulls runtime-tracing 1.13.0+).
2. A device or emulator on API 29 or higher.
3. The record_recomposition_trace.py script from the Android performance-samples repository.

In your app module’s build.gradle.kts:

```kotlin
implementation(platform("androidx.compose:compose-bom:2026.11.01"))
implementation("androidx.compose.runtime:runtime-tracing")
```

Sync the project. No further code changes are required; the tracer discovers existing compositions automatically.

## Capture a recomposition trace

Follow these steps from the official tracing guide.

1. Launch the app and navigate to the screen that recomposes too often.
2. In a terminal, start the script:

```bash
./record_recomposition_trace.py -p com.your.package
```

3. Interact with the UI (scroll, type, animate). Press Control+C to stop. For a fixed window use -t 10.

The script enables both composition and recomposition tracing, records a system trace, disables the tracers, and writes a single zip file named <package>-recompose-<timestamp>.zip. Open that zip in Perfetto (ui.perfetto.dev).

Run the script with --help for options such as custom Perfetto config or larger buffer size.

![Close-up of code and debugging tools on a screen](https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=800&q=80)

## Read the trace in Perfetto

In Perfetto expand the main thread. You see the usual composition slices plus new state-write and state-read events. Select a state write. The right-hand pane shows the call stack that performed the write. A flow arrow links that write to the recomposition slice it caused.

This is the key view. Counts alone tell you a list item ran 40 times. The arrow and stack tell you it was listState.firstVisibleItemIndex written from the scroll callback on line 87. You can then move that read into a lambda modifier or wrap it with computedStateOf.

Double-clicking a composable slice still jumps to source, exactly as composition tracing does. The extra data simply adds the “why”.

## Practical tips

Start with Layout Inspector. Confirm the recomposition counts first. Only then capture a recomposition trace. The higher overhead can change timing, so treat the trace as a diagnostic, not a benchmark.

Pair the results with the official Jetpack Compose performance skill. After you identify the hot state, ask an agent that has the skill installed to suggest the matching fix (phase deferral, computedStateOf, skippable parameters). The skill covers seven categories and is available through Android CLI.

Keep the recording short. A 10-second window is usually enough. Longer captures produce large zips and make the flow arrows harder to follow.

If you already profile with Macrobenchmark, note that full tracing instrumentation arguments still work for composition tracing. Recomposition tracing currently relies on the Python script or the RecompositionTracingReceiver broadcast intents.

For related state techniques see our guide on [using computedStateOf in Compose 1.13](/blog/use-computedstateof-jetpack-compose-1-13-guide/).

## Common pitfalls

Leaving the tracer enabled while you measure. Overhead from stack traces and stringification will inflate times. Disable it before any benchmark run.

Expecting the feature on API levels below 29. The docs require 29 or higher.

Looking only at composition slices. The new value is the state-write events and the arrows that connect them. Without those you still have only “what”, not “why”.

## Conclusion

Recomposition tracing in Jetpack Compose 1.13 turns high recomposition counts into concrete state writes and call stacks. Add the runtime-tracing dependency, run the official script, and open the zip in Perfetto. The flow arrows show exactly which line caused the extra work. Combine the finding with computedStateOf or lambda phase deferral and you remove the unnecessary updates. Profile first, fix second, and measure again with the tracer turned off.

## Sources

- Android Developers: Composition tracing – Recomposition tracing section
- Android Developers Blog: What’s new in the Jetpack Compose November ’26 release (18 November 2026)
- Android Developers YouTube: Outperform yourself in Compose (Android Dev Summit 2026)
- Android performance-samples: record_recomposition_trace.py

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/t5ujT_o8qj0"
    title="Outperform yourself in Compose"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
