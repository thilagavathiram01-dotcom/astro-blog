---
title: "How to Declare App Memory Budgets in Android 17 QPR2"
description: "Step-by-step guide to declaring and using App Memory Budgets with MemoryBudgetManager in Android 17 QPR2 for stable, efficient apps."
pubDate: 2026-12-03T14:00:00
heroImage: "https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "how-to", "developer"]
noindex: false
---

Android 17 QPR2, released to AOSP on December 3, 2026 as SDK 37.2, introduces App Memory Budgets. These soft working-set targets help your app keep its active memory resident while the system reclaims cold pages. Exceeding a budget does not kill your process. Instead, the OS focuses reclaim on your app to protect overall device stability.

This guide shows how to declare budgets in the manifest, inspect them at runtime with MemoryBudgetManager, and respond to pressure. For related context on Android 17 memory limits, see our earlier post on [Android 17 per-app memory limits](/blog/android-17-per-app-memory-limits-guide/).

![Android smartphone on a wooden surface](https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?auto=format&fit=crop&w=800&q=80)

## Why App Memory Budgets Matter

Device RAM remains a scarce resource. Android 17 already enforces hard app memory limits based on total device RAM. Memory Budgets add a softer layer that targets your working set—the pages your current user flow actually touches.

When you stay under the budget, the system leaves your hot code, heaps, and assets in place. When you exceed it, the kernel evicts clean file-backed pages, writes dirty pages, and swaps inactive anonymous memory to zRAM. Your app keeps running; the device stays responsive for other apps.

Apply budgets only to release builds. Debug builds allocate far more memory and will skew your numbers.

## Declare Budgets in the Manifest

The recommended approach is declarative. Add `<memory-budget>` elements inside the `<application>` tag (or inside individual `<process>` entries). Declare separate values for foreground, perceptible, and background states.

Here is a practical example for a typical app:

```xml
<!-- AndroidManifest.xml (release builds only) -->
<application>
    <!-- Foreground baseline with density scaling -->
    <memory-budget
        android:maxMb="180"
        android:state="foreground"
        android:additionalMbPerDensity="16" />
    <memory-budget
        android:maxMb="120"
        android:state="perceptible" />
    <memory-budget
        android:maxMb="48"
        android:state="background" />
</application>
```

Pick either `android:additionalMbPerDensity` or `android:additionalBytesPerDisplayPixel` for high-density screens. Do not combine both in the same element. These declarations take effect at process start and require no runtime code.

## Inspect and Adjust Budgets at Runtime

Use `android.app.MemoryBudgetManager` to read live usage, check the effective ceiling, tighten the budget dynamically, and receive over-budget callbacks.

Register the listener on a background `HandlerThread` so cleanup work never runs on the main thread.

```kotlin
import android.app.MemoryBudgetManager
import android.os.Build
import android.os.HandlerThread

if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.BAKLAVA &&
    Build.VERSION.SDK_INT_FULL >= Build.VERSION_CODES_FULL.CINNAMON_BUN_2) {

    val memoryBudgetManager = context.getSystemService(MemoryBudgetManager::class.java)

    val cleanupThread = HandlerThread("MemoryBudgetCleanup").apply { start() }
    val listener = MemoryBudgetManager.OnOverBudgetListener { budgetCeilingBytes ->
        // Keep this fast and lock-free
        trimInMemoryCaches(budgetCeilingBytes)
    }
    memoryBudgetManager.registerProcessOverBudgetListener(cleanupThread.looper, listener)

    val usageBytes = memoryBudgetManager.processCurrentUsageBytes
    val ceilingBytes = memoryBudgetManager.processBudgetBytes

    try {
        memoryBudgetManager.setProcessBudgetBytes(96L * 1024L * 1024L)
    } catch (e: IllegalArgumentException) {
        // A tighter manifest or system limit already applies
    }

    // Later: unregister and quitSafely() the thread
}
```

Call `setProcessBudgetBytes` only when you need a temporary tighter limit. The method throws if the new value violates a higher-priority constraint.

![Developer working on code on a laptop](https://images.unsplash.com/photo-1551650975-87deedd944c3?auto=format&fit=crop&w=800&q=80)

## Testing and Calibration Tips

Measure your unconstrained peak working set first. Use `adb shell dumpsys meminfo` or Perfetto to capture resident memory during key user flows. Look for the “knee”—the lowest budget that removes only cold pages without increasing frame times or refaults.

Test on devices that match your target RAM tiers. Release builds only. After you settle on numbers, ship them in the manifest so they apply from the first process start.

Monitor production exits. QPR2 adds `ApplicationExitInfo.REASON_MEMORY_LIMITER` so you can distinguish hard Memory Limiter kills from other terminations. On earlier Android 17 builds the same events appeared under `REASON_OTHER` with “MemoryLimiter:AnonSwap” in the description.

## Related Platform Changes in QPR2

QPR2 also improves self-broadcast delivery, Picture-in-Picture primary actions, and jank reporting on SurfaceView. None of these are target-SDK breaking, but they reward verification on current devices.

## Sources

- [Android 17 QPR2 is live in AOSP](https://developer.android.google.cn/blog/posts/android-17-qpr-2-is-live-in-aosp) — Android Developers Blog, December 3, 2026
- [Set app memory budgets](https://developer.android.com/topic/performance/memory/app-memory-budgets) — Android Developers documentation

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/4BlGtrTeCMU"
    title="Optimize your app performance for the next generation of Android (I/O Connect ‘26)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

By declaring realistic memory budgets you keep your working set resident, reduce system pressure, and give users a more stable experience across Android 17 devices.
