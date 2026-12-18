---
title: "Android 18 Time-Based GC: Developer Tuning Guide"
description: "How time-based garbage collection in Android 18 ART changes heap behavior. Reduce churn, avoid System.gc(), and profile correctly."
pubDate: 2026-12-18T10:00:00
heroImage: "https://images.unsplash.com/photo-1516321497487-e288fb19713f?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "developer", "tutorials", "how-to"]
noindex: false
---

Android 18 makes time-based garbage collection the default in the Android Runtime (ART). The change applies to every app on Android 18 and higher, regardless of target SDK. Pixel devices on Android 17 already run it.

The new trigger balances the fraction of CPU time spent on collections against the fraction of device memory held by unreachable objects. It replaces seven interdependent utilization knobs that were hard to tune and often left idle apps holding temporary garbage.

Developers see larger heaps during allocation bursts and automatic shrinkage once the rate drops. Most apps need no code changes. Profiling and a few habits do.

## Why Time-Based Triggering Matters

Utilization-based triggering limited unreachable objects to a fixed fraction of live heap size. Seven knobs controlled the target footprint: heapsize, heapgrowthlimit, heapstartsize, heaptargetutilization, heapminfree, heapmaxfree, and foreground-heap-growth-multiplier.

Those knobs produced inconsistent results across apps. A small, high-allocation process spent heavy CPU to keep a tight heap. A large, low-allocation process held far more unreachable memory with almost no collection effort. Idle apps that finished a burst just below the target footprint kept garbage indefinitely.

Time-based triggering removes the complex knobs. Only heapsize and heapgrowthlimit remain. The collector adapts to allocation rate and elapsed time since the last collection. Testing on Pixel devices in the Android 17 Beta showed reduced kswapd CPU time, fewer low-memory kills, and fewer cold starts on constrained devices. Battery impact stayed neutral.

![Developer analyzing Android app performance on a laptop](https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=800&q=80)

## Key Takeaways for Developers

### Reduce allocation churn

Garbage collection activity still scales with bytes allocated. Cutting unnecessary allocations remains the highest-impact change.

Under time-based triggering the benefits appear differently. Lower churn raises heap utilization and shrinks total heap size. During heavy allocation the heap grows larger than before because the collector temporarily tolerates more unreachable objects to reduce collection frequency. The size contracts automatically once the rate falls.

Use Perfetto ART Allocation Profiling to find the hottest allocation sites.

### Avoid explicit System.gc() or Runtime.gc()

These calls force full, compacting collections. Normal ART collections run concurrently. Explicit calls raise CPU cost and bypass the device-wide balance the new trigger aims for.

Reserve them for tests. In production let the time-based collector reclaim idle heap.

### Stop predicting GC from Runtime.totalMemory()

Under time-based triggering, Runtime.totalMemory() reports the growth limit rather than a utilization target. The difference totalMemory() - freeMemory() still shows live objects. Heap Alloc in dumpsys meminfo continues to reflect allocated memory.

Do not use the old Dalvik Heap Size numbers to forecast the next collection. The trigger now depends on both bytes allocated and time elapsed.

## How the Threshold Works

The collector balances CPU fraction against memory fraction. It tracks the area under the curve of potentially unreachable objects over time. The next collection fires when that area reaches a threshold:

threshold = 0.5 × cpu_cost_of_gc × total_device_memory

A pure time path also exists. ART schedules a threshold-check task on the HeapTaskDaemon thread. If the app stops allocating, the task fires when the decaying target footprint reaches the current heap size. New allocations can move the task earlier without constant lock traffic.

Generational collections continue. After a full collection the next one is typically young. Young collections scan a smaller portion of the heap and finish faster, though they may reclaim less.

![Smartphone showing system resource graphs](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Step-by-Step Profiling Adjustments

1. Install the app on a Pixel running Android 17 or any device or emulator on Android 18 Beta.
2. Capture a Perfetto trace with the dalvik tag. Look for HeapTaskDaemon activity and the threshold-check task.
3. Force an idle period of several seconds after a known allocation burst.
4. Record Runtime.totalMemory() and freeMemory() before and after the idle window. Compare the difference against Heap Alloc from dumpsys meminfo.
5. Confirm no System.gc() calls appear in the allocation path or background work.
6. Re-run the same workload on a release build. Debug builds inflate memory use and hide real behavior.

These steps reveal whether the new trigger reclaims temporary objects as expected and whether any remaining explicit collections still fire.

## Tips for Lower-RAM Devices

Devices with 4–8 GB of RAM saw the clearest gains in the Pixel Beta tests: fewer process kills and smoother UI. Keep allocation rates low during screen transitions and startup. Prefer object reuse and pooling for short-lived data that previously triggered frequent collections.

If you previously called System.gc() after background work to free RAM for other apps, remove those calls. The time-based collector now handles the same reclamation with less CPU.

For related memory limits that roll out alongside this change, see our [Android 18 Beta 1 ART Updates guide](/blog/android-18-beta-1-art-updates-messagequeue-gc-guide/).

## Conclusion

Time-based garbage collection removes years of brittle utilization tuning and lets ART balance CPU and memory automatically across every process. Developers focus on reducing allocation churn and avoiding explicit collections. Profile with the new Runtime.totalMemory() semantics and idle-period heap dumps. The result is less swap pressure, fewer cold starts, and smoother performance on constrained devices without code changes for most apps.

## Sources

- [How it works: time-based garbage collection triggering](https://developer.android.com/blog/posts/time-based-garbage-collection-triggering) — Android Developers Blog, December 17, 2026
- [The first beta of Android 18](https://developer.android.com/blog/posts/the-first-beta-of-android-18) — Android Developers Blog, December 4, 2026
- [Overview of memory management](https://developer.android.com/topic/performance/memory) — Android Developers

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/xVcMW5HE5wg"
    title="Android 18 Beta 1 Released EARLY! Everything New & First Impressions"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
