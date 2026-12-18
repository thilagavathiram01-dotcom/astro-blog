---
title: "Build On-Device Features with Gemini Nano 4 and ML Kit"
description: "Step-by-step guide to add privacy-first on-device AI with Gemini Nano 4 via ML Kit Prompt API for summaries, receipt parsing, and more on Android."
pubDate: 2026-12-18T14:00:00
heroImage: "https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "gemini", "ai", "developer"]
noindex: false
---

Android developers can now ship intelligent features that run entirely on the device. Gemini Nano 4, built on the Gemma 4 architecture, powers these experiences through ML Kit's Prompt API. The result is low-latency, private, and cost-free inference for tasks that do not need the cloud.

This guide shows how to implement three practical on-device features inspired by Google's Jetpacker demo app: trip itinerary summaries, receipt parsing, and voice note categorization. All processing stays on the device.

## Why On-Device Inference Matters

On-device models keep sensitive data local. Receipts with payment details never leave the phone. Itinerary summaries work without a network connection. There is no per-request cloud cost, which makes the features scalable to millions of users.

Gemini Nano has been available on over 140 million devices. Gemini Nano 4 adds stronger multimodal understanding, especially for images, and better efficiency for battery and speed. It pairs with ML Kit's Prompt API for custom prompts and Structured Output for typed Kotlin objects.

![Android developer testing app features on a smartphone](https://images.unsplash.com/photo-1551650975-87deedd944c3?auto=format&fit=crop&w=800&q=80)

## Set Up the ML Kit Prompt API

Add the dependency in your app-level `build.gradle.kts`:

```kotlin
implementation("com.google.mlkit:genai-prompt:1.0.0")
```

For structured output, also add the schema compiler and enable KSP:

```kotlin
ksp("com.google.mlkit:genai-schema-compiler:1.0.0")
```

Check model status before the first call. Gemini Nano may need a download through AICore. Call `checkStatus()` and handle `AVAILABLE`, `DOWNLOADABLE`, or `UNAVAILABLE`.

For preview models during development, opt into the AICore Developer Preview and select a `ModelConfig` with `ModelReleaseStage.PREVIEW` and either `ModelPreference.FAST` or `ModelPreference.FULL`.

Warm up the model with `warmup()` to reduce first-inference latency.

## Summarize Trip Itineraries

A short itinerary summary with packing tips and useful phrases is a strong on-device use case. Input and output are both brief, so quality stays high and latency stays low.

Create a client configured for the fast preview model:

```kotlin
val previewFastConfig = generationConfig {
    modelConfig = modelConfig {
        releaseStage = ModelReleaseStage.PREVIEW
        preference = ModelPreference.FAST
    }
}
val model = Generation.getClient(previewFastConfig)

val itinerary = "Day 1: Arrive Paris, Louvre. Day 2: Versailles. Day 3: Montmartre."
val prompt = "Given this trip itinerary: $itinerary, generate: overall vibe, preparation tips, and 3 useful local phrases."

val response = model.generateContent(prompt)
```

Iterate on the prompt in the AICore app. Shorter, more constrained prompts cut response time from many seconds to under two seconds. The final output appears instantly even offline.

## Parse Receipts with Structured Output

Receipt images contain sensitive data. Processing them on-device with Gemini Nano 4's improved image understanding keeps credit card numbers and addresses private.

Define a data class with guides:

```kotlin
@Generable("Information extracted from an expense receipt")
data class ParsedReceipt(
    @Guide("Generated title under 6 words based on merchant")
    val title: String,
    @Guide("Total amount; look for total or balance due")
    val amount: Double,
    @Guide("Expense type", enumValues = ["travel", "food", "shopping", "entertainment", "other"])
    val category: String
)
```

Build a multimodal request:

```kotlin
val prompt = "Is this a receipt? If not, reply NOT_A_RECEIPT. Otherwise parse the details."
val request = generateContentRequest(ImagePart(bitmap), TextPart(prompt)) {}
val typedRequest = generateTypedContentRequest(request, ParsedReceipt::class)

val fullConfig = generationConfig {
    modelConfig = modelConfig {
        releaseStage = ModelReleaseStage.PREVIEW
        preference = ModelPreference.FULL
    }
}
val model = Generation.getClient(fullConfig)
val response = model.generateContent(typedRequest)
val parsed: ParsedReceipt? = response.candidates.firstOrNull()?.response
```

Use the fuller model preference when accuracy on visual extraction matters more than raw speed.

![Developer reviewing receipt data extracted by an app](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Categorize Voice Notes

Combine ML Kit Speech Recognition with the Prompt API for fully local voice notes. Basic mode works on most devices with API 31+. Advanced mode uses Gemini Nano for higher quality on supported hardware such as recent Pixels.

```kotlin
implementation("com.google.mlkit:genai-speech-recognition:1.0.0")

val options = speechRecognizerOptions {
    locale = Locale.US
    preferredMode = SpeechRecognizerOptions.Mode.MODE_ADVANCED
}
val recognizer = SpeechRecognition.getClient(options)

// After transcription:
val note = "Loved the museum, need to buy tickets for the tower tomorrow"
val events = listOf("Louvre visit", "Eiffel Tower", "Dinner")
val prompt = "Rewrite this note without filler words, then match it to the closest event from: $events. Note: $note"
Generation.getClient().generateContent(prompt)
```

The transcription stays on-device, and the categorization uses the same Gemini Nano instance already loaded for other features.

## Tips for Production

- Always check `FeatureStatus` and handle the download case gracefully. Show a progress indicator.
- Prefer short, structured prompts. They reduce token count and improve latency.
- Use Structured Output when you need reliable typed results instead of free text.
- Test on real devices that support Gemini Nano 4 (recent Pixels and other flagships listed in ML Kit docs). Emulators do not run the model.
- Monitor battery and thermal impact during extended use. On-device inference is efficient but still consumes resources.
- Fall back to cloud models via Firebase AI Logic when the device lacks Gemini Nano or the task needs longer context.

For related cloud and hybrid patterns, see our guide on [adding Gemini 4 Argon with Firebase AI Logic](/blog/add-gemini-4-argon-android-firebase-ai-logic/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/_iuXykdlTkk"
    title="Build Intelligent Android apps with Google’s AI"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Nano 4 through the ML Kit Prompt API lets you add useful, private, offline-capable features without ongoing inference costs. Start with the dependency, confirm model availability, and prototype prompts in AICore. The Jetpacker sample on GitHub and the official Android Developers Blog posts provide complete reference implementations.

Begin with one feature such as itinerary summarization, measure latency on target devices, then expand to multimodal and speech use cases. Your users gain responsive experiences that respect their data.

## Sources

- Android Developers Blog: Build intelligent Android apps: On-device inference (July 2026)
- ML Kit Prompt API documentation on developers.google.com
- Jetpacker sample code on GitHub (android/ai-samples)
- AICore Developer Preview documentation
