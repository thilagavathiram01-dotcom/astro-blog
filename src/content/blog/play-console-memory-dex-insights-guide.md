---
title: "Monitor Memory and DEX Insights in Play Console"
description: "Use new Android vitals memory metrics and DEX optimization insights in Google Play Console to prepare for February 2027 thresholds."
pubDate: 2026-12-26T12:00:00
heroImage: "https://images.unsplash.com/photo-1778146476147-5f8d4bd03c79?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "developer", "tutorials", "how-to", "google"]
noindex: false
---

Google Play is adding new performance tools and thresholds that start affecting visibility in February 2027. The changes focus on dynamic memory usage, bitmap memory, and DEX code optimization. You can already see the numbers in Play Console today.

This guide shows how to open the new Android vitals memory metrics, read DEX optimization insights after each upload, and act on proactive alerts. It also covers the concrete thresholds so you know what to fix before the deadline.

## Why memory and DEX matter now

Android faces industry-wide memory constraints. Apps that hold too much private data or keep large bitmaps in the background force the system to throttle or kill other processes. Unoptimized DEX code increases startup time, ANRs, and runtime memory.

Google announced the thresholds on 26 August 2026 and began rolling out the monitoring tools in Play Console. Enforcement begins in February 2027. Apps and games that exceed the bad behavior thresholds may see reduced visibility and limited publishing options.

The metrics are already available. Checking them now gives you months to improve before the window closes.

![Laptop and phone showing code on a desk](https://images.unsplash.com/photo-1778146476147-5f8d4bd03c79?auto=format&fit=crop&w=800&q=80)

## Open Android vitals memory metrics

1. Sign in to [Play Console](https://play.google.com/console) and select your app.
2. Go to **Monitor and improve** > **Android vitals** > **Overview**.
3. Look for the new **Memory** section. It shows dynamic memory usage (anonymous RSS + swap) and bitmap memory usage.
4. Switch between the 28-day and 7-day rolling views. Play evaluates daily P90 values over a rolling 7-day period for the thresholds.
5. Drill into percentiles (P50, P75, P90, P95, P99) and RAM buckets. The breakdowns also cover Android version and artifact.

Dynamic memory tracks private data (Java/Kotlin heaps, native allocations, and compressed pages in zRAM). It excludes file-backed pages such as code and assets. Bitmap memory tracks decoded image buffers held across process states.

A new filter in Crashes and ANRs lets you isolate OS-triggered “out of memory” terminations.

## Understand the 2027 thresholds

Thresholds differ by device RAM tier, process state, and whether the title is an app or a game. They use binary units (1 GB = 1,024 MB). Devices under 4 GB and over 16 GB are not assessed. The cached state has no anonymous RSS + swap cap.

For standard apps the foreground P90 limits start at 2.00 GB on 4 GB devices and rise to 4.25 GB on 16 GB devices. Background and user-perceived service limits are lower (1.00–2.00 GB). Games receive higher ceilings.

Bitmap memory is capped at 200 MB for user-perceived services and background states, and 400 MB when cached. These apply on Android 16 and higher.

Play evaluates the last 28 days for most vitals, but uses daily P90 over a rolling 7-day window for the new memory metrics. Exceeding a threshold signals a higher chance of degraded experience and system terminations.

You can also pull the same data through the Google Play Developer Reporting API.

## Review DEX code optimization insights

Every new Android App Bundle you upload now surfaces DEX optimization insights in Play Console.

1. Open **Test and release** > **App bundle explorer**.
2. Select the release.
3. Look at the optimization, shrinking, and obfuscation percentages, plus uncompressed DEX size.

The 25% minimum applies only when uncompressed DEX exceeds 10 MB for apps or 50 MB for games. Play reads the figures from the bundled `r8.json` when you use a patched AGP/R8 release that emits valid metadata (AGP 8.11.2+, 8.12.3+, 8.13.0+, or 9.0.0+). Otherwise it falls back to mapping files or heuristics.

Optimized DEX reduces memory footprint, speeds cold starts, and lowers ANR rates. The insights appear on the vitals overview as proactive alerts when coverage is limited.

![Hand holding smartphone displaying lines of code](https://images.unsplash.com/photo-1757165792338-b4e8a88ae1c7?auto=format&fit=crop&w=800&q=80)

## Act on proactive performance alerts

The Android vitals overview page now flags:

- Unoptimized bitmaps
- Limited DEX optimization
- Limited split-bundle usage

These alerts appear before you hit a formal bad-behavior threshold. Open the alert, review the percentile and RAM-bucket breakdowns, then ship a fix. Play re-evaluates daily. Once the rolling window improves, the warning disappears.

For DEX, the most common fix is enabling R8 on release builds with `minifyEnabled true`, `shrinkResources true`, and the `proguard-android-optimize.txt` rules file. Narrow overly broad keep rules from your own code and from libraries. The R8 Configuration Analyzer helps locate rules that block optimization.

Upload the mapping file with the bundle so crash stacks remain readable.

## Practical steps to improve the numbers

**Memory**

- Release bitmaps and large objects in `onTrimMemory` and when the process moves to background or cached states.
- Avoid holding decoded images longer than needed. Use inBitmap or downsample where appropriate.
- Profile long sessions with Android Studio Memory Profiler or Perfetto to find leaks. A high P99-to-P50 ratio often indicates a leak.
- Test on devices in the 4 GB and 6 GB RAM tiers, where ceilings are tightest.

**DEX**

- Turn on full R8 for release. Debug builds should stay unminified.
- Replace broad `-keep` rules with precise ones. Prefer codegen over reflection.
- Update libraries that ship aggressive consumer keep rules.
- Rebuild, upload a new bundle, and confirm the three percentages in App bundle explorer.

Re-check vitals after the next 7-day window. Compare versions side-by-side in the breakdown tables.

## Related reading and video

See how the 2026 Play updates fit into the larger picture in our guide to [Google Play 2026 notes for reach and revenue](/blog/google-play-2026-notes-reach-revenue-guide/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/bwlRxGJMzWs"
    title="Type safe keep rules and DEX optimization"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The new memory and DEX tools in Play Console give you a clear view of the metrics that will affect visibility in February 2027. Open Android vitals today, note your P90 numbers by RAM tier and process state, and review DEX percentages on every upload. Fix the highest-impact issues first—large bitmaps held in the background and missing R8 optimization—then monitor the rolling window.

Start with the overview page alerts. They surface the problems early so you can ship improvements before the thresholds become binding.

## Sources

- [Elevating app quality: Reducing memory usage and improving device migration](https://android-developers.googleblog.com/2026/08/app-quality-memory-optimization-secure-onboarding.html) – Android Developers Blog, 26 August 2026
- [Android vitals](https://developer.android.com/google/play/vitals) – Android Developers
- [Notes from Google Play 2026](https://developer.android.com/blog/posts/notes-from-google-play-2026) – Android Developers Blog, 16 December 2026
- [DEX code optimization](https://developer.android.com/google/play/vitals/code-optimization) – Android Developers
- Play Console Help: technical quality requirements
