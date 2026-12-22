---
title: "How to Monitor Device Availability for Android XR Eyewear"
description: "Step-by-step guide to using the Device Availability API in Jetpack Projected for handling worn, unworn, and disconnected states on Android XR intelligent eyewear."
pubDate: 2026-12-22T14:00:00
heroImage: "https://images.unsplash.com/photo-1696429175928-793a1cdef1d3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "how-to", "developer"]
noindex: false
---

Android XR intelligent eyewear from partners like Warby Parker and Gentle Monster connects to a host phone. Users put the glasses on and take them off throughout the day. Your app must respond to those changes without draining the battery or processing audio when no one is listening.

The Jetpack Projected library provides the Device Availability API for this. It maps connection and wear state into standard Android Lifecycle.State values. You observe the flow and adapt your app behavior.

![Person holding smart glasses against a blurred city background](https://images.unsplash.com/photo-1518558406542-3dc7f0e69a40?auto=format&fit=crop&w=800&q=80)

## Understand the Lifecycle States

The API consolidates signals into these Lifecycle.State values:

| Lifecycle state | Device status | Description |
|-----------------|---------------|-------------|
| INITIALIZED     | Created       | Lifecycle object exists but is not yet observed. |
| CREATED         | Inactive      | Service connected, but the user is not wearing the glasses. |
| STARTED         | Active        | User is wearing the device. |
| DESTROYED       | Disconnected  | Device disconnected or service connection lost. |

RESUMED is not currently emitted. Use STARTED as the signal that the glasses are available for input and audio.

## Check Connection Before Creating Context

Always verify the projected device is connected before you create a ProjectedContext or read the lifecycle. A new device ID is generated on each connection. Once the state reaches DESTROYED the previous context becomes invalid.

Here is the recommended flow from the official documentation:

```kotlin
ProjectedContext.isProjectedDeviceConnected(context, currentCoroutineContext())
    .flatMapLatest { isConnected ->
        if (isConnected) {
            try {
                val projectedContext = ProjectedContext.createProjectedDeviceContext(context)
                val xrDevice = XrDevice.getCurrentDevice(projectedContext)
                xrDevice.getLifecycle().currentStateFlow
            } catch (e: IllegalStateException) {
                flowOf(Lifecycle.State.DESTROYED)
            }
        } else {
            flowOf(Lifecycle.State.DESTROYED)
        }
    }
    .collect { state ->
        when (state) {
            Lifecycle.State.STARTED -> { /* Device is available (worn) */ }
            Lifecycle.State.CREATED -> { /* Device is unavailable (not worn) */ }
            Lifecycle.State.DESTROYED -> { /* Device is disconnected from host phone */ }
            else -> { /* Handle other states */ }
        }
    }
```

Call `isProjectedDeviceConnected` first. Only create the projected context after it returns true. Pass that context to `XrDevice.getCurrentDevice`. Collect the `currentStateFlow` and react to the states.

![Developer working at a desk with multiple screens and headphones](https://images.unsplash.com/photo-1730130054404-c2bd8e7038c2?auto=format&fit=crop&w=800&q=80)

## Release Resources on State Changes

Treat STARTED as the moment to start glasses-specific work. Release those resources when the state moves back to CREATED.

Examples:
- Stop a CameraX stream from the glasses camera when the user removes the frames.
- Pause speech recognition or hotword detection.
- Route audio back to the phone speaker or stop open-ear playback.
- Disable touchpad input handling.

This saves battery and respects user privacy. The CREATED state means the device is still paired but not on the user’s face.

Handle DESTROYED by tearing down the projected context and waiting for a fresh connection. Do not reuse the old context.

## Integrate with a Projected Activity

If you already have a projected activity (declared with `android.hardware.display.category.XR_PROJECTED`), the activity context is projected. You can still observe the device lifecycle from a phone-side component to control when the activity should be active.

See the companion guide on [creating your first projected activity for Android XR intelligent eyewear](/blog/create-first-projected-activity-android-xr-intelligent-eyewear/) for the manifest and launch setup.

From the phone side you can enable or disable a launch button based on the STARTED state. From inside the projected activity you can use the same flow if you need to coordinate with other phone services.

## Test with ProjectedTestRule

The projected-testing artifact includes `ProjectedTestRule`. It creates a virtual projected device, sets connection state, and lets you simulate wear and capability changes without physical hardware.

Add the dependency:

```groovy
testImplementation "androidx.xr.projected:projected-testing:1.0.0-alpha16"
```

Annotate a rule in your test class. By default it connects a device and enables visual capabilities. You can configure the capabilities set for display versus audio-only testing.

This makes it practical to verify that your resource release logic fires on the CREATED transition.

## Tips for Production Apps

Observe the flow inside a lifecycle-aware coroutine so collection stops when the host component is destroyed.

Combine the availability state with capability checks. Audio-only glasses and future display glasses expose different features.

Prefer short earcons over long spoken prompts when the device becomes available. Users should not hear a full greeting every time they put the glasses on.

Test on the Android XR Emulator as well as real hardware. The emulator supports the projected device lifecycle.

Watch the official overview of intelligent eyewear from Google I/O 2026:

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/xxY0yuzxzLY"
    title="Intelligent Eyewear | I/O 2026 Keynote"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The Device Availability API gives you a single, lifecycle-based signal for whether intelligent eyewear is connected and worn. Check connection first, create a projected context only when connected, collect the state flow, and release glasses-specific resources as soon as the state leaves STARTED.

This keeps battery use low and avoids processing data when the user is not wearing the frames. Pair it with a projected activity and the testing rules to build reliable experiences that work across the day.

Start with the official documentation samples and iterate on the emulator before you move to physical glasses.

## Sources

- [Check device availability at runtime for intelligent eyewear – Android Developers](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/check-availability)
- [Updates to the Android XR SDK: Introducing Developer Preview 4 – Android Developers Blog](https://android-developers.googleblog.com/2026/05/android-xr-sdk-developer-preview-4-updates.html)
- [XR Projected library release notes](https://developer.android.com/jetpack/androidx/releases/xr-projected)
- [Create your first activity for intelligent eyewear](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/first-activity)
- Intelligent Eyewear | I/O 2026 Keynote (YouTube)
