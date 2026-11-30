---
title: "How to Build On-Device AI with Gemini Nano ML Kit"
description: "Step-by-step guide to add private on-device text summarization and custom prompts using Gemini Nano via ML Kit Prompt API on Android."
pubDate: 2026-11-30T14:00:00
heroImage: "https://images.unsplash.com/photo-1757165792338-b4e8a88ae1c7?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "ai-tools", "tutorials", "gemini"]
noindex: false
---

Android developers can now run Gemini Nano entirely on-device through ML Kit GenAI APIs. This keeps user data local, removes network latency, and eliminates per-request cloud costs. The Prompt API gives you direct access for custom text and multimodal prompts.

This guide shows how to add a simple on-device text summarizer using the ML Kit Prompt API. We follow official Android Developers documentation and the Get started guide for direct model access.

![Android phone showing code on screen](https://images.unsplash.com/photo-1650234083227-74c0700b295a?auto=format&fit=crop&w=800&q=80)

## Why choose on-device Gemini Nano

Gemini Nano runs inside Android’s AICore system service. It uses device hardware for low-latency inference and receives automatic model updates. Apps share the same base model, so storage stays efficient once the model is present.

Key benefits include local processing of inputs and outputs, offline functionality, and zero additional server cost per call. Safety filters evaluate inputs and outputs. Device support covers recent Pixel, Samsung Galaxy, and other flagship phones running Gemini Nano variants. Check the current supported devices list on the ML Kit GenAI overview page before shipping.

For standard tasks like basic summarization or image description, task-specific APIs exist. Use the Prompt API when you need custom prompts, multi-turn chat, or structured output.

## Prerequisites

You need an Android project with minSdk 26 or higher. Add the dependency in your module-level build.gradle:

```
implementation("com.google.mlkit:genai-prompt:1.0.0-beta4")
```

Kotlin is preferred for the examples. Ensure your device or emulator supports Gemini Nano. Feature status can be AVAILABLE, DOWNLOADABLE, or UNAVAILABLE. Download the model if needed before generating content.

If you also want typed structured outputs, add the schema compiler and configure KSP. See the structured output docs for details.

## Step 1: Create the GenerativeModel client

Obtain a client instance:

```kotlin
val generativeModel = Generation.getClient()
```

This uses the default Gemini Nano model available on the device. For preview models such as Gemini Nano 4 Fast during AICore Developer Preview, you can pass a generationConfig with ModelReleaseStage.PREVIEW and ModelPreference.FAST.

## Step 2: Check status and download if needed

Always verify availability:

```kotlin
val status = generativeModel.checkStatus()
when (status) {
    FeatureStatus.UNAVAILABLE -> {
        // Device does not support Gemini Nano or config not yet fetched
    }
    FeatureStatus.DOWNLOADABLE -> {
        generativeModel.download()
        // Handle download progress or completion
    }
    FeatureStatus.AVAILABLE -> {
        // Ready to generate
    }
}
```

Handle errors with try-catch. Users may need to accept download prompts on first use.

## Step 3: Generate a text summary

Send a prompt and receive the response:

```kotlin
val prompt = "Summarize the following trip itinerary in three short bullet points: Day 1 arrive in Paris, visit Louvre. Day 2 Seine cruise and dinner. Day 3 day trip to Versailles."
val response = generativeModel.generateContent(prompt)
val summary = response.text
```

The call is suspendable in Kotlin. Run it from a coroutine. Display the result in your UI once complete. For longer text, keep prompts focused to stay within practical limits.

You can also pass generation parameters such as temperature, topK, candidateCount, or maxOutputTokens inside a generateContentRequest builder for finer control.

## Step 4: Add multimodal input (optional)

The Prompt API accepts images alongside text. Convert a Bitmap to ImagePart:

```kotlin
val request = generateContentRequest(
    ImagePart(bitmap),
    TextPart("Describe the main objects in this photo and suggest a caption.")
)
val response = generativeModel.generateContent(request)
```

This works well for receipt parsing, photo tagging, or visual question answering. Gemini Nano 4 improves multimodal understanding on supported devices.

## Tips for production use

- Always check FeatureStatus before showing AI UI.
- Provide a clear fallback message when the feature is unavailable.
- Release resources when the feature is no longer needed by calling close() on the client if required by your lifecycle.
- Test on real supported devices. Emulators may not fully replicate AICore behavior.
- Combine with other ML Kit APIs such as Speech Recognition for voice-to-summary flows. See our guide on [adding on-device speech recognition with ML Kit GenAI](/blog/add-on-device-speech-recognition-ml-kit-genai/).
- For multi-step agent loops, explore the Agent API in the AICore Developer Preview.

Monitor model performance. Later Nano versions (including Nano 4 on newer flagships) offer better speed and lower battery use. Prototype with Gemma 4 locally if you lack a supported device.

![Developer testing Android app on phone](https://images.unsplash.com/photo-1595079676339-1534801ad6cf?auto=format&fit=crop&w=800&q=80)

## Watch the official overview

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/PoqJh_60Wrw"
    title="ML Kit's GenAI Prompt API"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Adding Gemini Nano through the ML Kit Prompt API takes only a few lines once the dependency and status check are in place. You gain private, offline generative features without managing model files yourself. Start with a simple summarizer, then expand to multimodal or structured outputs as needed.

Official sources:
- [ML Kit GenAI overview](https://developers.google.com/ml-kit/genai)
- [Get started with direct model access](https://developers.google.com/ml-kit/genai/prompt/android/get-started)
- [Android Developers: On-device inference with Gemini Nano](https://android-developers.googleblog.com/2026/07/android-on-device-inference.html)
- [Gemini Nano documentation](https://developer.android.com/ai/gemini-nano)
