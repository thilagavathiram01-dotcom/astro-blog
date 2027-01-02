---
title: "Implement Android Age Signals API Guide"
description: "Add the Android Age Signals Jetpack API to request privacy-safe age ranges for non-Play or dual-distribution apps."
pubDate: 2027-01-02T14:00:00
heroImage: "https://images.unsplash.com/photo-1555949963-ff9fe0c870eb?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "security", "tutorials", "how-to"]
noindex: false
---

Android apps that ship outside Google Play or through multiple stores need a reliable way to deliver age-appropriate experiences without collecting exact birth dates. The Android Age Signals API fills that gap with a privacy-safe, device-level signal based on the primary Google Account.

This guide shows how to add the Jetpack library, request an age range from a foreground Activity, interpret the response, and handle the common exceptions. It works on Android 7.0 (API 24) and higher with Google Play services 26.44 or later.

If your app is Play-only, start with the [Play Age Signals API guide](/blog/integrate-play-age-signals-api-android-guide/). For dual distribution, combine both APIs carefully.

## Why Use Android Age Signals

The API returns an inclusive lower age bound, an upper bound (or null for open-ended ranges such as 18+), and an assurance tier. It does not require your app to store or transmit a full date of birth.

Default ranges are 0–12, 13–15, 16–17, and 18+. Because jurisdictions can return custom bands, always compare the numeric bounds against your feature thresholds instead of hard-coding the default labels.

Assurance tiers indicate how the age was established:

- Tier A: User-provided (may or may not be confirmed).
- Tier B: Managed by a parent or guardian.
- Unspecified: Not shared, often due to local rules.

The signal is a helpful input, not a complete compliance solution. Pair it with your own policies and Play Integrity when appropriate.

![Android phone showing a secure lock screen](https://images.unsplash.com/photo-1563986768494-4dee2763ff3f?auto=format&fit=crop&w=800&q=80)

## Add the Dependencies

Declare the two Jetpack artifacts in your module-level `build.gradle.kts` (or Groovy equivalent):

```kotlin
dependencies {
    implementation("androidx.credentials.agesignals:agesignals:1.0.0-alpha01")
    implementation("androidx.credentials.agesignals:agesignals-provider-play-services:1.0.0-alpha01")
}
```

Sync the project. The provider artifact supplies the Play services implementation that queries the device-level signal.

## Create the Manager and Request the Range

Instantiate `AgeSignalManager` once with the application context:

```kotlin
val manager = AgeSignalManager.create(applicationContext)
```

Call `getAgeRange` only from a UI-scoped coroutine while a foreground Activity is available. Do not launch it from `viewModelScope` or inside `onResume` / `repeatOnLifecycle(RESUMED)`. A system UI shown by the provider can pause and resume the Activity and cancel or retrigger the request.

In Compose:

```kotlin
val activity = checkNotNull(LocalActivity.current)
val scope = rememberCoroutineScope()

Button(onClick = {
    scope.launch {
        viewModel.resolveAgeRange(activity)
    }
}) {
    Text("Continue")
}
```

In the ViewModel:

```kotlin
suspend fun resolveAgeRange(activityContext: Context) {
    try {
        val response = ageSignalManager.getAgeRange(
            context = activityContext,
            request = GetAgeRangeRequest()
        )
        // Update UI state with response.lowerAgeBound,
        // response.upperAgeBound, and response.assuranceTier
    } catch (e: GetAgeRangeException) {
        // Map to unavailable or retryable error
    }
}
```

Java callers use `getAgeRangeAsync` with an `OutcomeReceiverCompat`.

## Interpret the Response and Handle Errors

Treat a null `upperAgeBound` as open-ended. Compare the bounds to your feature minimums. Unknown assurance tier values should degrade safely.

Common exceptions:

| Exception | Retry? | Typical cause |
|-----------|--------|---------------|
| GetAgeRangeUnavailableException | No | No Google Account, unsupported jurisdiction, no birth date on file, or app not in foreground |
| GetAgeRangeInterruptedException | Yes | Temporary service interruption |
| GetAgeRangeProviderConfigurationException | No | Missing provider dependency or outdated Play services |
| GetAgeRangeUnknownException | No | Unexpected error |

Retry only the interrupted case with bounded backoff. For all others, fall back to your own age-verification flow.

![Developer reviewing security settings on a laptop](https://images.unsplash.com/photo-1550751827-4bd374c3f58b?auto=format&fit=crop&w=800&q=80)

## Dual-Distribution Pattern

When you ship both on Play and elsewhere, call the Play Age Signals API first. If it returns a valid response (including `NOT_SHARED`), treat that as final. Fall back to the Android Age Signals API only on errors such as `APP_NOT_OWNED`, `PLAY_STORE_NOT_FOUND`, or `API_NOT_AVAILABLE`.

You can implement this with product flavors (separate libraries per variant) or a single universal APK that checks Play first at runtime. Never query both APIs for the same user in the same session.

## Testing Tips

- Test on a physical device with a signed-in Google Account that has a birth date.
- Cover the unavailable and interrupted paths with unit tests that mock the manager.
- Verify that your gating logic uses the numeric bounds rather than string labels.
- Confirm the request is launched only while the Activity is in the foreground.

## Conclusion

The Android Age Signals API gives non-Play and dual-distribution apps a lightweight, privacy-preserving way to obtain an age range. Add the two dependencies, request from a UI-scoped coroutine on a foreground Activity, and map the bounds and exceptions into your feature gates. Combine it with the Play Age Signals API when your app is available on multiple stores, and always keep your own compliance checks in place.

## Sources

- [Implement age signals with Android](https://developer.android.com/identity/age-signals/implement) — Android Developers
- [Android Age Signals overview](https://developer.android.com/identity/age-signals) — Android Developers
- [Use Android Age Signals with Play Age Signals](https://developer.android.com/identity/age-signals/use-with-play) — Android Developers
- [Delivering safer, age-appropriate experiences on Google Play](https://android-developers.googleblog.com/2026/07/google-play-age-signals-api-safer-experiences.html) — Android Developers Blog

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/ZASwbrEVs9g"
    title="Simpler, privacy-friendly way to build age-appropriate experiences"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
