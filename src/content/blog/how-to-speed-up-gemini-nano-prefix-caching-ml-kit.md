---
title: "How to Speed Up Gemini Nano with ML Kit Prefix Caching"
description: "Cut Gemini Nano on-device inference time with ML Kit prefix caching. Official Pixel 9 numbers show up to 4x faster responses. Full Kotlin guide."
pubDate: 2026-11-30T14:00:00
heroImage: "https://images.unsplash.com/photo-1650234083227-74c0700b295a?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "ai-tools", "tutorials", "gemini"]
noindex: false
---

On-device Gemini Nano already keeps user data private. Prefix caching makes it fast enough for repeated real-time features.

When your app sends the same long system instructions or few-shot examples on every request, Gemini Nano reprocesses that prefix from scratch. Prefix caching stores the intermediate state of the shared prefix and reuses it. Official ML Kit documentation shows the difference on a Pixel 9: a 1,000-token prefix plus a 100-token suffix drops from 2.11 seconds to 0.5 seconds on a cache hit.<grok type="render_inline_citation" citation_id="207" />

This guide shows how to add both implicit and explicit prefix caching with the ML Kit GenAI Prompt API.

## What prefix caching actually does

Prefix caching splits your prompt into two parts:

- A static prefix that stays the same across many requests (system instructions, schemas, examples).
- A dynamic suffix that changes every time (the user message or new data).

The API caches the LLM intermediate state of the prefix. Subsequent requests that share the same prefix skip the expensive prefix processing.

The feature currently supports text-only input. If your request includes an ImagePart, skip prefix caching.

![Android phone showing code on screen](https://images.unsplash.com/photo-1595079676339-1534801ad6cf?auto=format&fit=crop&w=800&q=80)

## Add the dependency and check availability

First confirm your project meets the requirements. Add the Prompt API:

```kotlin
implementation("com.google.mlkit:genai-prompt:1.0.0-beta4")
```

Prefix caching is available on a subset of devices that support the Prompt API. Test on a Pixel device when possible. Check model status the same way you do for any GenAI feature:

```kotlin
val generativeModel = Generation.getClient()
val status = generativeModel.checkStatus()
when (status) {
    FeatureStatus.AVAILABLE -> { /* ready */ }
    FeatureStatus.DOWNLOADABLE -> { generativeModel.download() }
    else -> { /* not supported */ }
}
```

If you already use the Prompt API for summarization or speech, the same client works here. See our earlier guide on [on-device speech recognition with ML Kit GenAI](/blog/add-on-device-speech-recognition-ml-kit-genai/).

## Implicit prefix caching (recommended starting point)

Implicit caching is the simplest path. You pass the static text once via `PromptPrefix` and the dynamic part as a normal `TextPart`.

```kotlin
val promptPrefix = """
You are a helpful assistant that extracts key facts from meeting notes.
Always return a short bullet list of action items and decisions.
""".trimIndent()

val dynamicSuffix = "Today we decided to ship the new onboarding flow by Friday. Alice will update the designs."

val result = generativeModel.generateContent(
    generateContentRequest(TextPart(dynamicSuffix)) {
        promptPrefix = PromptPrefix(promptPrefix)
    }
)

val text = result.candidates.firstOrNull()?.text
```

The first request with a new prefix pays the full cost (cache miss). Later requests with the identical prefix hit the cache and return faster.

Official numbers on Pixel 9:

| Prefix size | Without cache | Cache hit |
|-------------|---------------|-----------|
| 300 tokens + 50-token suffix | 0.82 s | 0.45 s |
| 1,000 tokens + 100-token suffix | 2.11 s | 0.5 s |

Caches are stored in your app’s private storage and managed with an LRU policy. Call `generativeModel.clearImplicitCaches()` if you need to free space.

## Explicit cache management for more control

When you need to create, list, or delete caches yourself, use the explicit API.

```kotlin
val cacheName = "meeting_notes_extractor"
val promptPrefix = PromptPrefix("You extract action items from meeting notes...")

// Create once
val cacheRequest = createCachedContextRequest(cacheName, promptPrefix)
val cache = generativeModel.caches.create(cacheRequest)

// Use on later requests
val response = generativeModel.generateContent(
    generateContentRequest(TextPart(userNotes)) {
        cachedContextName = cache.name
    }
)

// Later: list, get, or delete
generativeModel.caches.list()
generativeModel.caches.get(cacheName)
generativeModel.caches.delete(cacheName)
```

Explicit management is useful when you have several long, reusable prompts (for example, different system instructions for different features) and want deterministic control over cache lifetime.

![Developer workspace with multiple screens](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Practical tips for production

- Keep the prefix truly static. Even a single character change creates a new cache.
- Prefer prefixes longer than roughly 200 tokens. Short prefixes rarely justify the overhead.
- Combine with structured output when you need reliable typed results. The schema instructions can live in the cached prefix.
- Monitor storage. Long prefixes create larger cache files. Clear unused ones in low-storage situations.
- Test on the actual devices you ship to. Support is not universal across the Gemini Nano device list.
- Measure real latency in your app. The Pixel 9 numbers are a guide, not a guarantee.

## Limitations to know

Prefix caching is text-only. Multimodal requests that include images must run without it.

It is still an experimental feature of the Prompt API. Behavior and device coverage can change.

The first request with a new prefix always incurs a cache miss and full latency.

## Conclusion

Prefix caching turns repeated long prompts from a latency problem into a speed advantage. With a few lines of Kotlin you can cut Gemini Nano response times dramatically on supported devices while keeping all processing on-device.

Start with implicit caching for your most common system prompt. Measure the difference, then move to explicit management if you need finer control.

## Sources

- [Optimize inference speed with prefix caching | ML Kit](https://developers.google.com/ml-kit/genai/prompt/android/prefix-caching)
- [Get started with direct model access | ML Kit](https://developers.google.com/ml-kit/genai/prompt/android/get-started)
- [Overview of the ML Kit GenAI APIs](https://developers.google.com/ml-kit/genai)

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/PoqJh_60Wrw"
    title="ML Kit's GenAI Prompt API"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
