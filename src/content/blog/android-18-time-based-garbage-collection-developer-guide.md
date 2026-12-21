---
title: "Android 18 Time-Based GC: What Developers Must Know"
description: "Android 18 enables time-based garbage collection by default in ART. Learn how it balances CPU and memory, key changes from utilization-based triggering, and practical tips for reducing allocation churn."
pubDate: 2026-12-21T15:00:00
heroImage: "https://images.unsplash.com/photo-1517694712202-14dd9538aa97?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "developer", "tutorials"]
noindex: false
---

Android 18 changes how the Android Runtime (ART) decides when to run garbage collection. Time-based triggering replaces the older utilization-based system and becomes the default for all apps on Android 18 and higher, regardless of target SDK.

This shift aims to balance CPU time spent on collections against memory held by unreachable objects. Pixel testing showed reduced CPU spent on memory compression, fewer low-memory kills, and fewer cold starts on constrained devices.

Developers can already test the behavior on physical Pixel devices running Android 17 or any Android 18 Beta device or emulator.

![Android phone showing code on screen](https://images.unsplash.com/photo-1607252650355-f7fd0460ccdb?auto=format&fit=crop&w=800&q=80)

## Why Time-Based Triggering Matters

ART previously used seven tuning knobs to keep unreachable objects to a fixed fraction of live heap size. Those knobs (heapminfree, heapmaxfree, heaptargetutilization, and others) were hard for device makers to set correctly. Aggressive settings caused jank. Relaxed settings increased memory pressure and slower app switches.

Time-based triggering considers both bytes allocated since the last collection and elapsed time. The longer an app has gone without a collection, the lower the threshold for the next one. This automatically adapts to allocation rate and idle periods.

The core balance is:

```
cpu_cost_of_gc / time_since_gc = bytes_allocated_since_gc / total_device_memory
```

The threshold that triggers the next collection is:

```
threshold = 0.5 × cpu_cost_of_gc × total_device_memory
```

When the area under the curve of potentially unreachable objects reaches this threshold, ART starts a collection. During high allocation rates the heap can grow larger temporarily to reduce collection frequency. When allocation slows or the app idles, the heap shrinks.

## Key Takeaways for App Developers

Three practical changes stand out.

### Reduce allocation churn

Collections still scale with bytes allocated. Cutting unnecessary allocations remains the most effective way to lower GC activity. With time-based triggering, lower churn also raises heap utilization and reduces total heap size once the rate drops.

Use Perfetto's ART Allocation Profiling to find hot spots. Focus on short-lived objects created during scrolling, transitions, or parsing.

### Avoid System.gc() and Runtime.gc()

These calls force full, compacting collections. They are expensive and bypass the concurrent, adaptive scheduling that time-based triggering provides. They can hurt the system-wide efficiency gains Google measured on Pixel devices.

Reserve them for tests only.

### Do not use Runtime.totalMemory() to predict GC

Under time-based triggering, `Runtime.totalMemory()` reports the heap growth limit rather than a shrinking target footprint. `Runtime.freeMemory()` is affected the same way. The difference between the two still reflects currently allocated objects, but neither value reliably predicts the next collection.

The Heap Size and Heap Free fields in `dumpsys meminfo` show the same values. Prefer Heap Alloc and other memory metrics for profiling.

## How to Test Today

1. Use a physical Pixel running Android 17 (emulator images do not enable it) or any Android 18 Beta device/emulator.
2. Profile allocation rates with Android Studio Memory Profiler or Perfetto.
3. Watch for larger temporary heaps during bursts and automatic shrinkage on idle.
4. Confirm no reliance on explicit `System.gc()` calls in production code.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/fOXJR5qLq54"
    title="Engineering memory-performant Android apps"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Relationship to Other Android 18 Memory Changes

Time-based GC works alongside the per-process soft memory limits for background services introduced in Android 18 Beta 1. Soft limits reclaim cold pages and compress idle heap into zRAM without killing the process. Time-based triggering helps keep the active working set smaller so fewer pages need reclaiming.

For details on soft limits and ADB testing commands, see our [Android 18 soft memory limits developer guide](/blog/android-18-soft-memory-limits-developer-guide/).

## Tips for Lower Memory Pressure

- Decode bitmaps to exact display size and release caches in `onStop()`.
- Move long-running background work to WorkManager or a separate lightweight process.
- Enable R8 shrinking to reduce code and resource footprint loaded into RAM.
- Profile on release builds; debug builds inflate residency.

![Developer workspace with Android device](https://images.unsplash.com/photo-1551650975-87deedd944c3?auto=format&fit=crop&w=800&q=80)

## Conclusion

Time-based garbage collection triggering removes complex tuning knobs and automatically balances CPU effort against memory use. Most apps need no code changes. The main actions are reducing allocation churn, avoiding manual GC calls, and updating any profiling that relied on the old `Runtime.totalMemory()` behavior.

Test on supported devices now so your apps stay responsive when Android 18 reaches more users.

## Sources

- [How it works: time-based garbage collection triggering](https://developer.android.com/blog/posts/time-based-garbage-collection-triggering) — Android Developers Blog, December 17, 2026
- [The first beta of Android 18](https://developer.android.com/blog/posts/the-first-beta-of-android-18) — Android Developers Blog, December 4, 2026
- [Overview of memory management](https://developer.android.com/topic/performance/memory) — Android Developers
