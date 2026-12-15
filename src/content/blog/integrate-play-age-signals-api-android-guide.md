---
title: "Integrate Play Age Signals API for Age-Appropriate Android Apps"
description: "Step-by-step guide to add the Play Age Signals API (beta) so your Android app receives privacy-preserving age ranges and delivers safer experiences."
pubDate: 2026-12-15T10:00:00
heroImage: "https://images.unsplash.com/photo-1714646793447-9f0e28f74837?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "how-to", "developer", "security"]
noindex: false
---

Parents and developers both want apps that stay appropriate for the person using them. The Play Age Signals API (beta) lets your Android app request an age range directly from Google Play without collecting exact birth dates or storing sensitive personal data. Version 0.0.6 is available globally now, with responses rolling out for all users by 11 December 2026.

This guide shows how to add the library, request access, read the signals, and adapt your UI. You keep control of the final experience while Play handles the prompt and parental controls in Family Link.

## Why Use Age Signals Instead of Asking for Birth Dates

Collecting exact ages creates compliance overhead and privacy risk. The API returns one of the default bands (0-12, 13-15, 16-17, or 18+) or a custom range you configure in Play Console. Adults can choose to share; parents decide for supervised children. Your app receives only the range and a status, never a full date of birth.

Google expanded the API so every Play developer can use it. In regulated regions the sharing may be mandatory; elsewhere it stays optional. This keeps the same code path working worldwide while respecting local rules.

![Parent and child taking a selfie with a smartphone](https://images.unsplash.com/photo-1714646793447-9f0e28f74837?auto=format&fit=crop&w=800&q=80)

## Add the Dependency and Request Access

Open your app-level `build.gradle` (or `build.gradle.kts`) and add the current client library:

```
implementation 'com.google.android.play:age-signals:0.0.6'
```

Sync the project. The API supports phones, foldables, and tablets on Android 6.0 (API 23) and higher.

Create the manager once, usually in your Application class or the Activity that starts the flow:

```kotlin
val ageSignalsManager = AgeSignalsManagerFactory.create(applicationContext)
```

Optionally check whether mandatory sharing applies:

```kotlin
ageSignalsManager.getApplicableAgeFeatures(
    ApplicableAgeFeaturesRequest.builder().build()
).addOnSuccessListener { featuresResult ->
    if (featuresResult.features().contains(ApplicableAgeFeature.MANDATORY_SHARING)) {
        // User is in a region that requires age signals
    }
}
```

Then request access. Pass the current Activity so Play can show its built-in prompt when needed:

```kotlin
val accessRequest = AgeSignalsAccessRequest.builder()
    .setActivity(this)
    .build()

ageSignalsManager.requestAgeSignalsAccess(accessRequest)
    .addOnSuccessListener { accessResult ->
        when (accessResult.ageSignalsStatus()) {
            AgeSignalsStatus.SHARED -> retrieveAgeSignals(ageSignalsManager)
            AgeSignalsStatus.NOT_SHARED -> {
                // User or parent declined; fall back to default experience
            }
            AgeSignalsStatus.VERIFICATION_REQUIRED -> {
                // Direct the user to the Play Store to complete verification
            }
        }
    }
    .addOnFailureListener { exception ->
        // Handle Play Store connection or system errors
    }
```

If the status is `SHARED`, call `checkAgeSignals` to read the values.

## Read the Response and Adapt Your Experience

```kotlin
private fun retrieveAgeSignals(manager: AgeSignalsManager) {
    manager.checkAgeSignals(AgeSignalsRequest.builder().build())
        .addOnSuccessListener { result ->
            val ageLower = result.ageLower()
            val ageUpper = result.ageUpper()
            val source = result.ageRangeSource()
            val installId = result.installId()

            when {
                ageLower != null && ageUpper != null -> {
                    // Closed range, e.g. 13-15
                    applyContentForRange(ageLower, ageUpper)
                }
                ageLower != null && ageUpper == null -> {
                    // Open upper bound, e.g. 18+
                    applyAdultExperience()
                }
                else -> {
                    // No age shared
                    applyDefaultExperience()
                }
            }
        }
}
```

Use the range to gate features, adjust recommendations, or show age-appropriate content. A weather app can stay open for everyone; a media or social app can hide certain sections for younger bands. Store only the install ID if you need to detect later changes; do not persist the age numbers longer than necessary.

![Developer reviewing code on a laptop](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/ZASwbrEVs9g"
    title="Simpler, privacy-friendly way to build age-appropriate experiences"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for Production

Request signals when the user opens a gated feature, not on every cold start. Cache the status for the session so you avoid repeated prompts. Handle `VERIFICATION_REQUIRED` by guiding the user to the Play Store rather than blocking the whole app. Test with a supervised account in Family Link and with an adult account that has sharing set to “Ask before sharing.”

Custom age ranges live in Play Console. Set them once if your content rating or feature gates do not match the default bands. The API still returns only a range, keeping the privacy model intact.

For related compliance work, review the [Android developer verification steps](/blog/android-developer-verification-2027-global-prep/) so your package names stay registered before the next regional deadlines.

## Conclusion

The Play Age Signals API removes the need to collect birth dates while giving you reliable ranges to build safer experiences. Add the dependency, request access with the current Activity, and branch on the returned lower and upper bounds. Most users see no change; those who share (or whose parents share) get content matched to their band.

Start with one feature that already has an age gate, wire the API, and expand from there. The same integration works across regions as Google continues the global rollout.

## Sources

- [Request age signals](https://developer.android.com/google/play/age-signals/request-age-signals) — Android Developers
- [Use Play Age Signals API (beta)](https://developer.android.com/google/play/age-signals/v4/use-age-signals-api) — Android Developers
- [Delivering safer, age-appropriate experiences on Google Play](https://android-developers.googleblog.com/2026/07/google-play-age-signals-api-safer-experiences.html) — Android Developers Blog
- [Build age-appropriate experiences on Google Play](https://developer.android.com/distribute/age-appropriate-experiences) — Android Developers
- Official short video: Simpler, privacy-friendly way to build age-appropriate experiences (YouTube)
