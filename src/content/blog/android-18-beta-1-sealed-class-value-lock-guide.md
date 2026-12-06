---
title: "Android 18 Beta 1: Fix Sealed Class VerifyError and Value Locks"
description: "Practical guide to ART sealed class verification and value-based class sync restrictions in Android 18 Beta 1 (API 38). Fix VerifyError and migrate locks."
pubDate: 2026-12-06T14:00:00
heroImage: "https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "developer", "tutorials", "how-to"]
noindex: false
---

Android 18 Beta 1 enforces OpenJDK 17 sealed class rules at class-load time in ART. It also blocks monitor synchronization on value-based classes for apps targeting API 38.

Apps that dynamically load DEX, use custom ClassLoaders, instrument bytecode, or generate sealed subtypes at runtime can hit VerifyError. Code that locks on Integer, Boolean, or other value-based types will fail when the app runs on and targets Android 18.

Most standard builds that compile the app and its dependencies together stay unaffected. The changes still require a quick audit before you raise targetSdkVersion to 38.

Related runtime work appears in our [Android 18 soft memory limits guide](/blog/android-18-soft-memory-limits-developer-guide/).

## Sealed Class Verification in ART

Previously, javac and D8/R8 checked sealed hierarchies at compile time and stored permitted-subclass metadata in DEX (minSdk 34+). ART did not enforce the constraints at runtime.

On Android 18, ART verifies four rules when it loads a class or interface:

- A sealed class is not also marked final.
- Every direct subclass or subinterface appears in the supertype’s permitted list.
- The sealed supertype and its permitted subtype share the same ClassLoader.
- Subtypes in a different package are declared public.

Failure produces a VerifyError. SDK JARs are now built for Java language level 17, so the rules apply consistently.

Apps that load DEX dynamically, implement custom ClassLoaders, instrument bytecode, or create sealed subtypes at runtime need recompilation of dependent modules together. Tooling must preserve valid permitted-subclass metadata.

![Developer reviewing code on multiple screens](https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=800&q=80)

## How to Reproduce and Fix VerifyError

Install Android 18 Beta 1 on a Pixel 7 or newer, or use the 64-bit emulator image. Build your app against the API 38 SDK and run instrumented tests.

A VerifyError at class load points to a broken sealed hierarchy. Common triggers include:

- Mocking libraries that generate subclasses of sealed types.
- ClassLoader splits where a sealed type and its subtype load from different loaders.
- Bytecode instrumentation that alters the permitted list.
- Dynamic DEX that was compiled separately from the sealed parent.

Fix by recompiling the sealed type and all subtypes in the same build. Update Mockito, MockK, and any bytecode tools. Prefer fakes over mocks for sealed types in tests, matching Google’s own samples.

If you generate subclasses at runtime, list them in the permits clause and ensure they load through the same ClassLoader. Cross-package subtypes must be public.

## Disallowing Synchronization on Value-Based Classes

For apps running on and targeting Android 18 (API 38), ART rejects monitor synchronization on value-based classes. Integer, Boolean, Long, and similar boxed types are no longer valid lock objects.

The runtime prepares for future Java and ART memory-layout optimizations. An attempt surfaces a message similar to “java.lang.Integer is not an identity class.”

In Kotlin, a field declared as Int, Boolean, or Long boxes to the corresponding value class when used in synchronized. Replace the lock with a plain Object or Any.

```
// Before — boxes to Integer
private var lock: Int = 1
fun add(x: Int) = synchronized(lock) { total += x }

// After
private val lock = Any()
fun add(x: Int) = synchronized(lock) { total += x }
```

The same pattern applies in Java:

```
// Before
private Integer lock = new Integer(1);
synchronized (lock) { /* ... */ }

// After
private final Object lock = new Object();
synchronized (lock) { /* ... */ }
```

![Coding session with laptop and mobile device](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Detect Explicit Synchronization Attempts

Push a release APK to the device and run dex2oat while watching logcat.

```
adb push app-release.apk /data/local/tmp/
adb shell dex2oat --dex-file=/data/local/tmp/app-release.apk --oat-file=/data/local/tmp/out.oat
adb logcat -d | grep -i "monitor-enter\|value-based\|identity class"
```

Look for warnings about synchronization on value-based classes. Update every occurrence before you ship with targetSdk 38.

## Testing Checklist

1. Raise compileSdk and targetSdk to 38 in a feature branch.
2. Rebuild all modules and dependencies together.
3. Run unit and instrumented tests on the Android 18 emulator or a Beta 1 Pixel.
4. Search for synchronized blocks on boxed primitives or value classes.
5. Audit custom ClassLoaders, dynamic DEX loading, and bytecode instrumentation.
6. Update Espresso, Robolectric, and any main-thread monitoring libraries.

Most apps that use standard Gradle builds and avoid runtime subclass generation pass without changes. The biweekly Beta cadence gives you repeated chances to catch issues before Platform Stability in February 2027.

## Tips

- Prefer dedicated lock objects (private val lock = Any()) over any boxed value.
- Keep sealed hierarchies closed and compiled together; avoid cross-module runtime generation.
- Document ClassLoader contracts in libraries that expose sealed types.
- Watch logcat for VerifyError during cold starts and background DEX loads.
- Cross-check with the official release notes before each biweekly drop.

## Conclusion

Sealed class verification and the ban on value-based locks are the two ART compatibility items most likely to surface once you target API 38. Standard builds remain safe; dynamic loading, custom loaders, and boxed locks need attention.

Test on Beta 1 now, apply the lock migration and recompilation steps, and keep your app ready for the Q2 2027 stable release.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/l8g9GZj_xXs"
    title="Android 18 is DIFFERENT.."
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- [The first beta of Android 18](https://developer.android.com/blog/posts/the-first-beta-of-android-18) — Android Developers Blog, December 4, 2026
- [Android 18 release notes](https://developer.android.com/about/versions/18/release-notes) — Android Developers
- [OpenJDK 17 sealed classes](https://openjdk.org/jeps/409) — OpenJDK
- [Android Beta Program](https://www.google.com/android/beta) — Google
