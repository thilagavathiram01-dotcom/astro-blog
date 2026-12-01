---
title: "How to Check Android Device Security State with AndroidX 1.1.0"
description: "Use AndroidX Security State 1.1.0 to check component-level patch levels, pending updates, and CVEs on Android devices."
pubDate: 2026-12-01T14:00:00
heroImage: "https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "security", "tutorials", "developer"]
noindex: false
---

Android apps that handle payments, health data, or enterprise credentials need more than the single Security Patch Level string. The AndroidX Security State library, stable at version 1.1.0 since September 2026, gives you component-level visibility into the system, Mainline modules, and kernel.

This guide shows how to add the library, query Device SPL, Available SPL, and specific CVEs, then gate sensitive features based on real patch status. It works on Android 11 and higher for full support.

![Android developer coding on laptop with security focus](https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?auto=format&fit=crop&w=800&q=80)

## Why the Single SPL Is No Longer Enough

Project Mainline and independent kernel updates mean different parts of the OS patch on different schedules. A device can show a recent system SPL while Mainline modules or the kernel lag. Banking and MDM apps need to know the true posture before allowing high-value actions.

AndroidX Security State 1.1.0 and the companion Security State Provider 1.0.0 solve this. They expose three patch levels per component:

- **Device SPL (DSPL)**: What is installed and running right now. Queried locally with no network call.
- **Published SPL (PSPL)**: The latest level from the Android Security Bulletin.
- **Available SPL (ASPL)**: What is staged and ready to install, queried via IPC from update clients.

Components tracked are the core system (OTA), system modules (Google Play system updates), and the kernel (via LTS version strings).

## Add the Dependency

Add Google Maven and the library to your app module `build.gradle.kts`:

```kotlin
dependencies {
    implementation("androidx.security:security-state:1.1.0")
}
```

No special permissions are required for local DSPL queries. Internet permission is needed only if you load OSV vulnerability reports for CVE checks.

## Initialize and Query Device Patch Levels

Create a `SecurityPatchState` instance with a `Context`:

```kotlin
import androidx.security.state.SecurityPatchState

val securityPatchState = SecurityPatchState(context)

val systemSpl = securityPatchState.getDeviceSecurityPatchLevel(SecurityPatchState.COMPONENT_SYSTEM)
val modulesSpl = securityPatchState.getDeviceSecurityPatchLevel(SecurityPatchState.COMPONENT_SYSTEM_MODULES)
val kernelVersion = securityPatchState.getDeviceSecurityPatchLevel(SecurityPatchState.COMPONENT_KERNEL)
```

Compare against a baseline. For date-based levels:

```kotlin
val required = SecurityPatchState.DateBasedSecurityPatchLevel.fromString("2026-09-01")
if (systemSpl < required) {
    // Restrict feature or prompt user to update
}
```

These calls are synchronous and work offline. On Android 9 and lower, Mainline queries fall back to the Unix epoch.

![Smartphone showing security interface](https://images.unsplash.com/photo-1595079676339-1534801ad6cf?auto=format&fit=crop&w=800&q=80)

## Check for Pending Updates (ASPL)

Use suspend functions or coroutines to query available updates:

```kotlin
val availableSystem = securityPatchState.fetchAvailableSecurityPatchLevel(
    SecurityPatchState.COMPONENT_SYSTEM
)
if (availableSystem > systemSpl) {
    // Show in-app prompt to open System Settings and install the update
}
```

`queryAllAvailableUpdates()` returns a fuller result including source and freshness. Google Play system updates already expose ASPL on GMS devices. OEM OTA clients are onboarding via the Provider library.

## Verify Specific CVEs

For high-risk flows such as NFC payments or Bluetooth pairing, check individual CVEs against OSV data:

```kotlin
// After loading a vulnerability report (requires INTERNET)
val cves = listOf("CVE-2026-XXXXX") // Replace with real IDs from the bulletin
val allPatched = securityPatchState.areCvesPatched(cves)
if (!allPatched) {
    // Block the operation and explain why
}
```

`isDeviceFullyUpdated()` gives a high-level yes/no once reports are loaded. Android 17 also lets OEMs publish Supplemental Patches XML so backported fixes are credited immediately.

## Practical Tips for Production

- Call DSPL checks on app launch or before sensitive screens. They are cheap and offline.
- Prefer prompting with ASPL over hard-blocking when an update is already staged.
- Cache OSV reports locally after the first download to avoid repeated network hits.
- Test on Android 11+ emulators and real devices. Kernel LTS tracking starts at API 30.
- For MDM or enterprise use, combine with your existing device compliance policy.

If you are already building agent-driven experiences, see our guide on [adding AppFunctions to Android apps](/blog/add-appfunctions-to-android-app/).

## Embed: Android Security Overview

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/RccJYep2v5I"
    title="Safeguarding user security on Android"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

AndroidX Security State 1.1.0 replaces the coarse SPL string with actionable, component-level data. Add the dependency, query DSPL on startup, check ASPL before payments, and verify critical CVEs when needed. The result is fewer false assumptions about device safety and clearer guidance for users who need to update.

Start with the official guide and release notes linked below, then instrument your most sensitive flows first.

## Sources

- Android Developers Blog: Introducing the AndroidX Security State Libraries (17 Sep 2026)
- Android Developers: Understand device security state
- Jetpack Security release notes: security-state 1.1.0 (9 Sep 2026)
- Android Developers: Publish device security state
