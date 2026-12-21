---
title: "Add Gemini Helium to Android with Firebase AI Logic"
description: "Step-by-step guide to integrate Gemini Helium into Android apps using Firebase AI Logic for fast, efficient coding and hybrid on-device fallback."
pubDate: 2026-12-21T14:00:00
heroImage: "https://images.unsplash.com/photo-1551650975-87deedd944c3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["firebase", "android", "gemini", "tutorials", "ai-tools", "developer"]
noindex: false
---

Android developers can now call Gemini Helium directly from client apps with Firebase AI Logic. Helium is Google's latest efficient model for high-volume coding, parallel subagents, and everyday tasks. It launched on December 18, 2026, as the successor to Hydrogen, matching or exceeding its intelligence while using over 40% fewer output tokens at the default thinking level.

Helium is available on both free and paid Gemini API tiers. It costs the same $1.50 per million input tokens and $7.50 per million output tokens as Hydrogen, but practical costs drop because it generates fewer tokens. Firebase AI Logic client SDKs support it immediately. You do not need a custom backend. The SDK handles authentication, App Check, and routing, including hybrid on-device options where available.

This guide walks through adding Gemini Helium to an existing Android project, running your first prompt, and setting up hybrid inference.

## Prerequisites

Your Android project must already use Firebase and target API level 24 or higher. Create a Firebase project if needed, register your Android app, and download google-services.json. In the Firebase console, open AI Logic, enable it, and select the Gemini Developer API provider. App Check enforcement has been required since November 2, 2026.

Helium works on the free tier with rate limits. Paid usage follows Gemini API rates. Thinking tokens count toward output costs. The model supports a 1 million-token context window that covers input, thinking, and output.

If you already integrated earlier models, see our guide on [adding Gemini 4 Hydrogen to Android with Firebase AI Logic](/blog/add-gemini-4-hydrogen-android-firebase-ai-logic/).

![Android developer coding on laptop with smartphone](https://images.unsplash.com/photo-1551650975-87deedd944c3?auto=format&fit=crop&w=800&q=80)

## Add the Firebase AI Logic dependency

Open your app-level build.gradle.kts. Add the latest Firebase BOM and the AI Logic library:

```kotlin
dependencies {
    implementation(platform("com.google.firebase:firebase-bom:35.3.0"))
    implementation("com.google.firebase:firebase-ai")
    implementation("com.google.firebase:firebase-appcheck-debug")
}
```

Sync the project. The BOM keeps versions compatible. Include the App Check debug provider for local testing. Switch to a production provider (Play Integrity) before release.

For hybrid on-device support, also add the on-device SDK (not yet in the BoM):

```kotlin
implementation("com.google.firebase:firebase-ai-ondevice:16.0.0-beta09")
```

## Initialize the model

Create a GenerativeModel instance that targets Gemini Helium:

```kotlin
import com.google.firebase.Firebase
import com.google.firebase.ai.ai
import com.google.firebase.ai.type.GenerativeBackend

val model = Firebase.ai(backend = GenerativeBackend.googleAI())
    .generativeModel("gemini-helium")
```

The model name string must be exactly `gemini-helium`. Helium supports five thinking levels: minimal (for low-latency high-volume calls), low, medium, high (default), and xhigh.

## Generate content

Call generateContent with a prompt. Helium handles text, images, video, audio, and PDFs:

```kotlin
val response = model.generateContent(
    "Write a clean Kotlin function that retries an HTTP call with exponential backoff. " +
    "Include proper logging and a maximum retry limit of five attempts."
)
val output = response.text
```

Use streaming for longer outputs. Always check safety ratings before showing results to users. Wrap calls in try-catch for network or blocked-prompt failures.

![Smartphone showing mobile app interface](https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?auto=format&fit=crop&w=800&q=80)

## Set up hybrid inference

Hybrid inference lets your app prefer the on-device Gemini Nano model (via ML Kit / AICore) when available and fall back to Helium in the cloud otherwise. This improves privacy, latency, and offline support while keeping the feature working on all devices.

```kotlin
import com.google.firebase.ai.type.InferenceMode
import com.google.firebase.ai.type.OnDeviceConfig
import com.google.firebase.ai.PublicPreviewAPI

@OptIn(PublicPreviewAPI::class)
val model = Firebase.ai(backend = GenerativeBackend.googleAI())
    .generativeModel(
        modelName = "gemini-helium",
        onDeviceConfig = OnDeviceConfig(mode = InferenceMode.PREFER_ON_DEVICE)
    )
```

Check model status and download if needed using the onDeviceExtension. On-device support is limited to specific devices and single-turn text generation (with or without a single image). Chat and full multimodal features stay in the cloud.

## Configure thinking levels

Helium restores the minimal thinking level for routing and high-volume labeling. Raise the level for deeper multi-step reasoning:

```kotlin
import com.google.firebase.ai.type.generationConfig
import com.google.firebase.ai.type.thinkingConfig
import com.google.firebase.ai.type.ThinkingLevel

val model = Firebase.ai(backend = GenerativeBackend.googleAI())
    .generativeModel(
        modelName = "gemini-helium",
        generationConfig = generationConfig {
            thinkingConfig = thinkingConfig {
                thinkingLevel = ThinkingLevel.MEDIUM
            }
        }
    )
```

Medium thinking often cuts estimated coding costs 20-30% versus higher settings while remaining fast. Start with the default high and adjust based on measured token use and latency.

## Production checklist

Enable App Check with a production provider before shipping. Requests fail without it after the November 2 enforcement date.

Monitor token usage in the Firebase console. Set budget alerts on your Google Cloud project if you move beyond the free tier. Helium is billed at Gemini API rates when you exceed free quotas.

Test edge cases: empty responses, safety blocks, and timeouts. Provide clear user messages for failures. For hybrid, test both on-device-capable and non-capable devices.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/0UoReIOwC-Q"
    title="Get Started with Firebase AI Logic on Android"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for better results

Write specific prompts that describe the desired output format and constraints. For agentic workflows, use Helium as a parallel subagent while a larger model such as Neon handles planning.

Use system instructions or few-shot examples for consistent style. Combine Helium with function calling for tool use inside your app. Prefer medium or minimal thinking for high-volume everyday tasks to control cost and latency.

Helium finishes many coding and multi-step tasks faster than Hydrogen while reducing fabricated claims. It pairs well with frontier models for multi-model workflows.

## Conclusion

Gemini Helium is available today through Firebase AI Logic for Android apps on both free and paid Gemini API tiers. Integration usually requires only a dependency update and a model name change from `gemini-4-hydrogen` to `gemini-helium`. Enable App Check, monitor costs, consider hybrid inference for privacy and offline use, and start with the default thinking level before adjusting for your use case.

Check the official Firebase AI Logic models page and Gemini Helium developer guide for the latest details and pricing.

**Sources**

- Blog.google: Introducing Gemini Helium (December 18, 2026)
- Firebase documentation: Learn about supported models (Gemini Helium)
- Firebase AI Logic getting started guide for Android
- Firebase AI Logic hybrid inference guide for Android
- Google Cloud: Developer's guide to Gemini Helium
