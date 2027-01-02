---
title: "How to Call Gemini Decision 2 from Android Apps"
description: "Integrate Gemini Decision 2 into Android for fast yes/no routing, scoring, and gating with the Decisions API and zero output tokens."
pubDate: 2027-01-02T09:00:00
heroImage: "https://images.unsplash.com/photo-1677442136019-21780ecad995?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "android", "tutorials", "how-to", "ai-tools"]
noindex: false
---

Android apps that need quick yes-or-no checks, category routing, or rubric scores often waste time and tokens on full generative responses. Gemini Decision 2 solves this by returning calibrated probabilities in a single pass. Google released the model on December 15, 2026. It scores up to 1,000 questions against shared text, image, audio, video, or PDF input in 120-170 ms end-to-end, at $0.10 per million input tokens with zero output cost.

This guide shows how to call the Gemini Decisions API from an Android app. You get an API key from Google AI Studio, send a REST request, parse the probabilities, and apply thresholds for routing or gating. For on-device alternatives that skip the network entirely, see our post on [adding on-device decisions with ML Kit GenAI](/blog/add-on-device-decisions-ml-kit-genai/).

## Why Gemini Decision 2 fits Android workflows

Generative models produce text token by token. Decision models score fixed options in one forward pass. The result is structured probabilities you can act on without parsing free-form text. Shared input is billed once, no matter how many questions you attach.

Common Android uses include gating expensive cloud calls, routing support tickets, scoring camera frames for receipt legibility, or selecting which tool an agent should call next. The model supports noul (yes/no), choice (pick one of 2-255 options), and score (ordered rubric) questions. Probabilities range from 0 to 1. A confidence score near 1.0 means one answer dominates; near 0.0 signals a tie.

![Developer coding on a laptop with code on the screen](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Get access and an API key

1. Open [Google AI Studio](https://aistudio.google.com) and sign in.
2. Create or copy an API key from the API keys page. The free tier supports prototyping.
3. Confirm the model ID is `gemini-decision-2`. It only works on the Decisions endpoint. Calling generateContent returns an error.
4. Store the key securely. Do not hard-code it in client apps for production. Prefer a backend proxy or Firebase App Check plus a server function.

The API lives at `https://generativelanguage.googleapis.com/v1beta/models/gemini-decision-2:decisions` for the Developer API path, or the Vertex-style endpoint on Google Cloud for enterprise use. Official samples use the Google Gen AI SDK with `api_version="v1beta"` and `client.decisions.create`.

## Call the API from Android with OkHttp

Add OkHttp to your app module if it is not already present:

```kotlin
implementation("com.squareup.okhttp3:okhttp:4.12.0")
implementation("org.json:json:20240303")
```

Create a simple suspend function that posts a decision request. The example below asks one noul question and one choice question about a user message:

```kotlin
suspend fun decideMessage(message: String): DecisionResult = withContext(Dispatchers.IO) {
    val client = OkHttpClient()
    val json = JSONObject().apply {
        put("model", "gemini-decision-2")
        put("input", message)
        put("questions", JSONObject().apply {
            put("urgent", JSONObject().apply {
                put("type", "noul")
                put("instructions", "Does this message need a reply today?")
            })
            put("category", JSONObject().apply {
                put("type", "choice")
                put("instructions", "Which support queue fits best?")
                put("options", JSONArray().apply {
                    put("billing")
                    put("technical")
                    put("general")
                })
            })
        })
    }

    val request = Request.Builder()
        .url("https://generativelanguage.googleapis.com/v1beta/models/gemini-decision-2:decisions?key=$API_KEY")
        .post(json.toString().toRequestBody("application/json".toMediaType()))
        .build()

    val response = client.newCall(request).execute()
    val body = response.body?.string() ?: throw IOException("Empty response")
    // Parse the JSON for noul probability, confidence, and choice probabilities
    parseDecision(body)
}
```

Handle the response by reading the probability fields. For a noul question, check whether the returned value exceeds your threshold (for example 0.85). For choice questions, pick the option with the highest probability and verify the confidence is high enough to act automatically. Escalate low-confidence results to a human or a full generative call.

## Handle multimodal input

The same endpoint accepts images, audio, video, and PDFs. Encode an image as base64 and include it in the input content blocks. The shared input limit is 262,144 tokens. One request can evaluate up to 1,000 independent questions against that single input.

For camera-based checks, capture a frame, downscale it, and ask a noul question such as “Does this image show a readable receipt?” plus a score question for clarity. The model returns calibrated scores without generating any text.

![Smartphone showing an AI interface on a desk](https://images.unsplash.com/photo-1555949963-aa79dcee981c?auto=format&fit=crop&w=800&q=80)

## Production tips and limits

Keep the API key off the client for production builds. Route calls through a Firebase Cloud Function or your own backend so you can add rate limiting, logging, and App Check. Monitor input token usage because every question adds to the billed input.

Decision 2 improved calibration over Decision 1. noul probabilities now span the full 0-to-1 range instead of being clipped. Retune any thresholds you copied from Decision 1. Latency stays in the 120-170 ms range for most requests, making it practical for interactive UI.

On unsupported devices or offline scenarios, fall back to the on-device ML Kit Decisions API (alpha) that runs Gemini Nano 4 via AICore. That path covers text and images only and requires the app to be in the foreground.

## Watch the official demo

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/UEAH--23bSs"
    title="Multimodal snap decisions with Gemini Decision 2"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Decision 2 gives Android developers a fast, low-cost way to make structured judgments without generating text. Start with a single noul gate on sample messages, measure the probabilities against your labels, then add choice and score questions. Combine it with on-device decisions for offline paths and with full generative models only when open-ended responses are required. The API surface is small, so the path from prototype in AI Studio to production remains short.

## Sources

- [Gemini Decision 2: A frontier decision model](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) — Google Blog, December 15, 2026
- [Decisions API documentation](https://aistudio.google.com/docs/decisions-api) — Google AI Studio
- [Getting started with the Gemini Decisions API](https://aistudio.google.com/learn/getting-started-with-gemini-decisions-api) — Google AI Studio
- [Decisions API developer guide](https://docs.cloud.google.com/gemini/platform/models/capabilities/decisions/developer-guide) — Google Cloud
- [ML Kit GenAI Decisions API](https://developers.google.com/ml-kit/genai/decision/android) — Google for Developers
