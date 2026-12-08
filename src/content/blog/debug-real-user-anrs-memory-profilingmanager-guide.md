---
title: "Debug Real-User ANRs and Memory Leaks with ProfilingManager"
description: "How Porter cut user-perceived ANRs by 56% and P99 memory by 35% using ProfilingManager. Practical Android guide for API 35+ field profiling."
pubDate: 2026-12-08T14:00:00
heroImage: "https://images.unsplash.com/photo-1757165792338-b4e8a88ae1c7?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "developer"]
noindex: false
---

Android developers know the frustration. ANRs and memory leaks that only appear after hours of real-user activity on low-end devices. Local repros fail. Crash logs show nothing useful. Weeks of trial and error follow.

ProfilingManager changes that. Available on Android 15 (API 35) and higher, it lets apps request system traces and Java heap dumps directly from production devices. Rate limiting and privacy redaction are built in. Porter, one of India’s largest digital goods transport platforms, used it to cut user-perceived ANRs by 56%, fatal OOM crashes by 71.5%, and P99 memory footprint by 35.5%.

This guide shows how they did it and how you can apply the same approach.

## Why Field Profiling Beats Local Guesswork

Porter’s driver-partner app runs for long continuous shifts on low-end hardware. Gradual memory creep and GC pressure produced ANRs and OutOfMemoryError crashes that never appeared in short test sessions. Standard logs and Android Vitals gave no clear pattern. One third-party library leak took weeks of manual investigation.

ProfilingManager solved the visibility problem. Apps can collect:

- System traces (Perfetto) for jank, latency, and main-thread blocks
- Java heap dumps for retained objects and leak chains
- Heap profiles for native or Java allocation tracking
- Stack samples for CPU hotspots

Collection is app-driven on API 35+ and trigger-based on API 36+. The system handles capture overhead and enforces rate limits.

![Android developer analyzing performance traces on a phone](https://images.unsplash.com/photo-1564931768730-7e4d8e240044?auto=format&fit=crop&w=800&q=80)

## Porter’s Results and Safeguards

Porter compared Android Vitals data from late June to early September 2026 after deploying fixes guided by ProfilingManager data.

| Metric | Reduction |
|--------|-----------|
| P99 Memory Footprint (Anon RSS + Swap) | 35.5% |
| User-Perceived ANR Rate | 56.0% |
| Overall ANR Rate | 28.4% |
| Fatal OOM Crashes / Week | 71.5% |
| Excessive Frozen Frames | 37.3% |
| Slow Cold Starts | 36.0% |

Leadership worried about CPU, battery, and cellular data costs. Porter added safeguards before full rollout:

- Shadow-mode validation of file size and frequency
- Gzip compression (3.5–4x reduction)
- WorkManager uploads only on unmetered Wi-Fi (optional charging/idle constraints)
- Server-configurable daily caps, cooldowns, kill switch, and minimum battery/storage thresholds
- Initial testing restricted to background flows

These controls kept user impact near zero while delivering high-value traces.

## System Triggers for ANRs and Cold Starts

On Android 16 (API 36) and higher, register interest in system events. Porter used TRIGGER_TYPE_APP_FULLY_DRAWN for slow cold starts and TRIGGER_TYPE_ANR for freezes.

```kotlin
val anrTrigger = ProfilingTrigger.Builder(
    ProfilingTrigger.TRIGGER_TYPE_ANR
).setRateLimitingPeriodHours(1).build()

val startupTrigger = ProfilingTrigger.Builder(
    ProfilingTrigger.TRIGGER_TYPE_APP_FULLY_DRAWN
).setRateLimitingPeriodHours(1).build()

profilingManager.addProfilingTriggers(listOf(anrTrigger, startupTrigger))
```

Startup traces revealed synchronous WorkManager.initialize() blocking the main thread inside Application.onCreate(). ANR traces showed device-level CPU starvation on low-end hardware, so they supplemented with targeted app-driven captures.

## App-Driven Captures for High-Memory and UI Journeys

Porter built an internal JVM monitor that polled Runtime.totalMemory(), freeMemory(), and maxMemory() every 10–15 seconds. When Java heap usage stayed above a configurable threshold, the app requested a heap dump.

Leaked Activity, MapView, and WebView instances on the Java heap held large native allocations (Maps OpenGL textures, HardwareRenderer surfaces, Chromium memory). Freeing the Java roots reclaimed hundreds of megabytes of native memory as well. This contributed to the 220 MB drop in P99 Android Vitals memory.

For UI journeys they used AndroidX Tracing to emit custom slices and SystemTraceRequestBuilder with CancellationSignal. Traces started on screen attach and stopped on detach or after a fixed duration.

```kotlin
val builder = SystemTraceRequestBuilder()
    .setDurationMs(30_000)
    .setBufferSizeKb(8_192)

val signal = CancellationSignal()
Profiling.requestProfiling(
    context,
    ProfilingManager.PROFILING_TYPE_SYSTEM_TRACE,
    builder.build(),
    "high-cpu-journey",
    signal,
    executor,
    resultListener
)
```

## Upload Pipeline and Server Controls

All parameters came from remote configuration: daily caps per cohort, cooldowns, and per-flow sampling percentages using stable per-device hashes. Artifacts landed in Google Cloud Storage under a structured path:

```
v1/<app_version>/<artifact_type>/[<flow_id>/]<uuid>.pftrace.gz
```

Custom GCS object metadata stored device RAM, battery, OS version, and diagnostic tags—no PII. Engineers could filter traces with simple cloud queries. On-device files were deleted after successful upload; failed uploads kept a 3-day retention window in app-private storage.

Each artifact ID was attached as a Crashlytics custom key and stored in DataStore so it could be joined later with ApplicationExitInfo records.

![Developer workspace with code and performance tools](https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?auto=format&fit=crop&w=800&q=80)

## Analysis Workflows That Found the Leaks

Porter automated daily heap analysis. A job pulled the previous day’s dumps, deobfuscated class and field names with trace_processor and R8 mapping files, then generated a Slack digest of top retained classes, instance counts, and LeakCanary-style retention chains extracted with Perfetto SQL. Engineers verified findings in the Perfetto Heap Dump Explorer and with the Perfetto AI skill.

For system traces they used Batch Trace Processor plus Python and Pandas to process hundreds of traces at once. Graphing jank percentage against hardware tiers isolated a single WebView flow with more than 80% janky frames.

### Critical Issues Discovered

**Uncancelled location request retained 25 MainActivity instances.** Heap dumps showed CancellableContinuationImpl dominating the retained graph. A one-shot GMS location request wrapped in suspendCancellableCoroutine used a non-cancelable CancellationToken. When the coroutine was cancelled or timed out, the Task stayed alive and kept the Activity pinned. The fix used a proper CancellationTokenSource and bridged cancellation:

```kotlin
suspendCancellableCoroutine<Location?> { continuation ->
    val tokenSource = CancellationTokenSource()
    continuation.invokeOnCancellation { tokenSource.cancel() }
    fusedLocationProviderClient
        .getCurrentLocation(Priority.PRIORITY_HIGH_ACCURACY, tokenSource.token)
        .addOnSuccessListener { location ->
            if (continuation.isActive) continuation.resume(location)
        }
        .addOnFailureListener { error ->
            if (continuation.isActive) continuation.resumeWithException(error)
        }
}
```

**Third-party SDK re-enqueue loop exhausted the Java heap.** A worker that failed to initialize on startup re-enqueued itself with ExistingWorkPolicy.REPLACE and a zero-second delay. Over 10–12 hours this created millions of internal WorkManager objects. Some dumps contained more than 625,000 objects from two workers, consuming nearly 65% of the Java heap. The fix corrected initialization checks and cancelled failing workers.

These two changes alone drove large portions of the ANR and OOM reductions.

## Practical Tips for Your App

Start small. Register the ANR and APP_FULLY_DRAWN triggers first. Add a simple heap-usage monitor only for internal or staged cohorts. Always compress and upload on Wi-Fi. Set conservative daily caps.

Join traces to Crashlytics and ApplicationExitInfo so you can correlate exits with profiles. Use Perfetto UI for visual inspection and Perfetto SQL or the AI skill for bulk analysis.

Test locally with adb debug commands before shipping. Monitor CPU and battery impact in your own staging cohort. Respect the system’s rate limits—do not fight them.

If you are already dealing with Android 17 per-app memory limits, ProfilingManager heap dumps become even more valuable. See our guide on [Android 17 per-app memory limits](/blog/android-17-per-app-memory-limits-guide/) for the enforcement details.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/xdBDaTs9mng"
    title="Deep-Diving Android Performance with Perfetto"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

ProfilingManager turns hard-to-reproduce production issues into concrete, analyzable artifacts. Porter moved from weeks of trial and error to data-driven fixes and measured double-digit reductions across ANRs, OOMs, memory, jank, and startup. The same pipeline—system triggers, targeted app-driven captures, safe uploads, and automated Perfetto analysis—works for any app that needs real-user evidence on API 35+ devices.

Start with the official docs, add the safeguards Porter used, and instrument your highest-risk journeys first.

### Sources

- [How Porter cut user-perceived ANRs by 56% and memory use by 35% with ProfilingManager](https://developer.android.com/blog/posts/porter-cut-anrs-memory-use-profiling-manager)
- [ProfilingManager overview](https://developer.android.com/topic/performance/tracing/profiling-manager/overview)
- [ProfilingManager API reference](https://developer.android.com/reference/kotlin/android/os/ProfilingManager)
- [App-driven profiling guide](https://developer.android.com/topic/performance/tracing/profiling-manager/how-to-capture)
- [Trigger-based capture](https://developer.android.com/topic/performance/tracing/profiling-manager/trigger-based-capture)
