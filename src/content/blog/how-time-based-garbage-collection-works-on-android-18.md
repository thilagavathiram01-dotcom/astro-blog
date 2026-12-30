---
title: "How Time-Based Garbage Collection Works on Android 18"
description: "Guide to Android 18's time-based garbage collection triggering in ART. Learn the balance of CPU and memory, developer takeaways, and testing steps."
pubDate: 2026-12-30T18:00:00
heroImage: "https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "developer"]
noindex: false
---

Android is changing how the Android Runtime decides when to clean up unused objects. Time-based garbage collection triggering replaces older utilization-based rules with a system that balances CPU time spent collecting against memory used by unreachable objects.

This change is planned as the default on devices running Android 18 and higher. It applies to all apps no matter which target SDK they declare. Developers can already test it on physical Pixel devices running Android 17 or on Android 18 Beta devices and emulators.

![Android developer coding on a laptop](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## Why the Old Approach Needed an Update

ART has long used a utilization-based strategy. It tries to keep the total size of unreachable objects below a fixed fraction of live objects. Seven tuning knobs control the behavior: heapsize, heapgrowthlimit, heapstartsize, heaptargetutilization, heapminfree, heapmaxfree, and a foreground growth multiplier.

These knobs are not intuitive. Device makers struggle to pick values that work well across different RAM sizes and workloads. Poor tuning leads to either too many collections that burn CPU or too few that let memory pressure build and cause stalls.

Time-based triggering was added as an optional feature for manufacturers in Android 17. Pixel devices on Android 17 already have it enabled. The Android 18 plan turns it on by default for everyone.

In early testing on Pixel devices in the Android 17 Beta, the change reduced CPU time spent compressing inactive memory. Devices with less RAM saw fewer low-memory app kills and fewer cold starts. The most constrained devices also showed smoother UI performance. Results vary by hardware and workload.

## How Time-Based Triggering Works

The core idea is to balance the fraction of CPU time that garbage collection runs against the fraction of device memory taken by unreachable objects. The longer the time since the last collection, the smaller the allowed fraction of memory for those unreachable objects before the next collection starts.

In practice, ART sets a threshold on the area under the curve of potentially unreachable objects over time. The next collection triggers when that area reaches roughly 0.5 times the CPU cost of a collection times total device memory. This automatically gives more heap space during heavy allocation bursts and shrinks the heap when the app becomes quiet.

The old knobs for min/max free space and the foreground multiplier go away. Only the hard limits (heapsize for large-heap apps and heapgrowthlimit for normal apps) remain. Collections can now start simply because enough time has passed, not only because a new object was allocated.

![Abstract visualization of data and memory management](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Practical Steps for Developers

Most apps need no code changes. The runtime handles the new logic. Still, three actions help you get the best results and avoid surprises.

### 1. Reduce allocation churn

Garbage collection work scales with bytes allocated. Cutting unnecessary allocations remains the strongest lever for fewer collections. Use Perfetto's ART Allocation Profiling to find hot spots. With time-based triggering, less churn also raises heap utilization and lowers total heap size. During heavy allocation periods you will see the opposite: larger heaps and lower utilization while the runtime absorbs the burst.

### 2. Stop calling System.gc() or Runtime.gc()

These calls force full, compacting collections. They are meant for testing. Calling them in production wastes CPU and works against the device-wide balance the new trigger tries to achieve. Normal concurrent collections are far cheaper.

### 3. Do not rely on Runtime.totalMemory() or freeMemory() for predictions

Under the new system, totalMemory() reports the growth limit rather than a target footprint. freeMemory() changes with it. You can still subtract the two to measure currently allocated objects. The trigger now depends on both bytes allocated and time elapsed, so the old heuristic no longer predicts the next collection accurately. The same fields in dumpsys meminfo are affected. Prefer other memory metrics from the platform overview.

## Testing the Change Today

Install Android 18 Beta on a supported device or emulator through the Android Beta program. Or use a physical Pixel running Android 17 (the emulator for Android 17 does not have the feature enabled). Profile a background service and a high-allocation flow. Watch heap size and collection frequency in Perfetto or system traces.

For the earlier Android 18 Beta 1 details and soft memory limits, see our [Android 18 Beta 1 guide](/blog/android-18-beta-1-guide/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/V9gsIO0VzgQ"
    title="Android Internals 11 art gc"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for Smoother Performance

- Profile allocation rates with Perfetto before and after the switch. High-allocation screens will show larger temporary heaps.
- Remove any timers or lifecycle hooks that call System.gc().
- Keep large object graphs short-lived where possible so the runtime can reclaim them quickly once activity drops.
- Test on both high-RAM and constrained devices. The system-wide savings show up most clearly on lower-memory hardware.
- Watch for the January 2027 timeline on related network stack updates if you also manage TLS configuration.

## Conclusion

Time-based garbage collection triggering gives ART a clearer way to trade CPU effort for memory savings without a pile of device-specific knobs. On Android 18 it becomes the default for every app. Developers who cut allocation churn, avoid forced collections, and stop using the old memory APIs as predictors will see the benefits automatically. Test on Pixel Android 17 or Android 18 Beta devices now so you know how your workloads behave before the stable release.

## Sources

- How it works: time-based garbage collection triggering — Android Developers Blog, 17 December 2026: https://developer.android.com/blog/posts/time-based-garbage-collection-triggering
- Android 18 Beta program: https://developer.android.com/preview
- Overview of memory management: https://developer.android.com/topic/performance/memory
