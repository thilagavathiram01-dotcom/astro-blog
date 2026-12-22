---
title: "How to Build On-Device AI Features with Gemini Nano on Android"
description: "Step-by-step guide to add privacy-first on-device AI features in Android apps using Gemini Nano and ML Kit Prompt API for summaries, receipt parsing, and more."
pubDate: 2026-12-22T14:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "ai", "tutorials", "how-to", "developer", "gemini"]
noindex: false
---

Android developers can now add smart features that run entirely on the device. Gemini Nano, Google’s efficient on-device model, powers these experiences through ML Kit. You keep user data local, avoid cloud costs, and deliver reliable results even offline.

This guide shows how to implement three practical features: trip itinerary summaries, receipt parsing, and voice notes. All examples come from the official Android Developers series on the Jetpacker demo app.

![Android developer coding on laptop and smartphone](https://images.unsplash.com/photo-1551650975-87deedd944c3?auto=format&fit=crop&w=800&q=80)

## Why choose on-device AI with Gemini Nano

On-device processing offers clear advantages. User data stays on the phone. Features continue working with poor or no internet. You pay nothing extra for inference because everything uses the device’s hardware.

Gemini Nano has run on more than 140 million devices. The latest version, Gemini Nano 4, builds on the Gemma 4 architecture and focuses on speed and battery efficiency. ML Kit’s Prompt API gives you direct access without shipping model weights in your APK.

You can combine this with other Android tools. See our guide on [Bring Your Own Agent in Android Studio](/blog/android-studio-byoa-agents-rabbit-2/) for IDE workflows that pair well with on-device features.

## Set up ML Kit Prompt API

Add the dependency in your app module’s `build.gradle`:

```
implementation("com.google.mlkit:genai-prompt:1.0.0-beta3")
```

For structured output, also add the schema compiler and enable KSP. Then create a client with a generation config. Prefer the FAST model when latency matters and FULL when you need stronger reasoning.

Check device support with `checkStatus()`. Gemini Nano may be AVAILABLE, DOWNLOADABLE, or UNAVAILABLE. Download it if needed so the first user call is fast.

## Summarize trip itineraries

Short text summaries work well on-device. Input and output stay compact, so quality matches larger cloud models while latency stays low.

Create a prompt that includes the itinerary and asks for overall vibe, packing tips, and useful local phrases. Use the preview FAST config for Gemini Nano 4:

```kotlin
val previewFastConfig = generationConfig {
    modelConfig = modelConfig {
        releaseStage = ModelReleaseStage.PREVIEW
        preference = ModelPreference.FAST
    }
}
val geminiNano = Generation.getClient(previewFastConfig)

val summary = geminiNano.generateContent(
    "Given this trip itinerary: $tripItinerary, generate overall vibe, packing tips, and common short phrases."
)
```

Iterate on the prompt in the AICore developer preview. Early versions can produce too many tokens. Tight prompts drop response time from over 10 seconds to under 2 seconds.

## Parse receipts with structured output

Receipts often contain sensitive data such as card numbers or addresses. On-device processing keeps that information local.

Gemini Nano 4 handles multimodal input, including OCR and visual extraction. Define a Kotlin data class with the `@Generable` annotation and guides:

```kotlin
@Generable("Information extracted from an expense receipt")
data class ParsedReceipt(
    @Guide("Generated title less than 6 words")
    val title: String,
    @Guide("Total amount")
    val amount: Double,
    @Guide("Type of expense", enumValues = ["travel", "food", "shopping", "entertainment", "other"])
    val category: String
)
```

Pass the receipt image plus a clear prompt. Request structured output so the model returns a typed object. Use the FULL preference when you need better reasoning on mixed visual content.

![Close-up of smartphone showing app interface during development](https://images.unsplash.com/photo-1581091226825-a6a2a5aee158?auto=format&fit=crop&w=800&q=80)

## Add voice notes with speech recognition

Users can record short memos that stay fully on-device. Combine ML Kit’s Speech Recognition API with the Prompt API.

Basic mode works on most devices with API 31+. Advanced mode uses Gemini Nano for better quality and more languages (currently strongest on Pixel 10). Set up the recognizer, collect partial and final text, then send the transcript to Gemini Nano to clean filler words and match the note to trip activities.

```kotlin
val speechRecognizerOptions = speechRecognizerOptions {
    locale = Locale.US
    preferredMode = SpeechRecognizerOptions.Mode.MODE_ADVANCED
}
val speechRecognizer = SpeechRecognition.getClient(speechRecognizerOptions)

// Collect responses, then process transcription with Prompt API
```

This pattern keeps audio and text on the device while giving users a clean, tagged note.

## Practical tips for production

Call `warmup()` early so the first real inference feels instant. Test on real devices that support Gemini Nano 4; availability varies by hardware. Handle the DOWNLOADABLE state so users can fetch the model before they need the feature.

Keep prompts focused. Shorter, specific instructions reduce token use and latency. Monitor battery impact during testing. On-device models are efficient, but continuous background work still costs power.

For features that need web or Maps data, move to hybrid inference with Firebase AI Logic in a later step of the series.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/_iuXykdlTkk"
    title="Build Intelligent Android apps with Google’s AI"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Nano and ML Kit let you ship privacy-first, offline-capable AI features without managing model weights or cloud bills. Start with the Prompt API for summaries and structured extraction, then layer speech recognition for multimodal flows.

The Jetpacker sample on GitHub shows the full implementation. Explore the rest of the Android Developers series for hybrid reasoning and system integration. On-device AI is ready for production apps today.

## Sources

- [Android Developers Blog: Build intelligent Android apps: On-device inference](https://android-developers.googleblog.com/2026/07/android-on-device-inference.html)
- [ML Kit Prompt API documentation](https://developers.google.com/ml-kit/genai/prompt/android)
- [Gemini Nano overview](https://developer.android.com/ai/gemini-nano)
