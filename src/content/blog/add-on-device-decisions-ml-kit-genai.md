---
title: "Add Fast On-Device Decisions with ML Kit GenAI Decisions API"
description: "Integrate the ML Kit GenAI Decisions API on Android for calibrated yes/no, choice, and score decisions powered by Gemini Nano 4."
pubDate: 2026-12-09T09:00:00
heroImage: "https://images.unsplash.com/photo-1682941664177-7920d0e59418?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "ai-tools", "tutorials", "how-to", "gemini"]
noindex: false
---

Android apps often need a quick yes, a category, or a score. Full language model generation adds latency and battery drain for these simple checks. Google launched the ML Kit GenAI Decisions API in Alpha on December 8, 2026. It scores text and images in a single forward pass using Gemini Nano 4 via Android AICore.

This guide shows how to add the dependency, run single-question and multi-question decisions, handle model status, and apply the results. The API returns calibrated probabilities from 0.0 to 1.0 plus a confidence score that measures how decisive the answer is.

## Why use on-device decisions

Decoding text is the expensive part of on-device generation. The Decisions API skips decoding entirely. On reference devices with Gemini Nano 4, warm single-question text decisions finish in under several hundred milliseconds. Google reports a 3.8x to 5.5x speedup and 50 percent lower energy use compared with generating an equivalent text response.

Three practical patterns stand out. Gate expensive cloud calls by checking whether a message needs a full LLM response. Validate live camera frames for receipt legibility or ID framing. Route local intents to the correct screen or tool and escalate only when confidence is low.

![Person holding a smartphone showing an AI chat interface](https://images.unsplash.com/photo-1682941664177-7920d0e59418?auto=format&fit=crop&w=800&q=80)

## Set up the dependency and client

Add the library to your app-level `build.gradle.kts`. The minimum SDK is 26.

```kotlin
implementation("com.google.mlkit:genai-decision:1.0.0-alpha1")
```

Obtain a client with `DecisionMaking.getClient()`. Reuse the same client across calls and close it in `onDestroy` or `onCleared`.

```kotlin
val decisionMaker = DecisionMaking.getClient()
```

Check availability before the first call. The alpha release supports text and image inputs on devices that run Gemini Nano 4.

```kotlin
when (decisionMaker.checkStatus()) {
    FeatureStatus.UNAVAILABLE -> fallbackToCloud()
    FeatureStatus.DOWNLOADABLE, FeatureStatus.DOWNLOADING ->
        decisionMaker.download().collect()
    FeatureStatus.AVAILABLE -> Unit
}
decisionMaker.warmup()
```

## Run a single boolean question

For a quick gate, pass text state and a `BooleanQuestion`. Set a threshold to control precision.

```kotlin
val urgent = decisionMaker.decide(
    state = messageText,
    question = BooleanQuestion(
        id = "is_urgent",
        question = "Does this message need a reply today?",
        threshold = 0.85f,
    ),
)
if (urgent.value) showPriorityBadge()
```

The result includes the boolean value, the probability, and a confidence score. Confidence near 1.0 means one answer holds nearly all the probability. Confidence near 0.0 signals an even tie.

## Handle multiple questions on images

Bundle image and text parts into a `decisionRequest`. The model scores every question in one pass.

```kotlin
val parts = buildList {
    add(ImagePart(receiptBitmap))
    if (userNote.isNotEmpty()) add(TextPart(userNote))
}
val request = decisionRequest(Content(parts)) {
    booleanQuestion(
        id = "is_valid_receipt",
        question = "Does this image show a readable purchase receipt?",
        trueDescription = "Merchant, date, or line items from a receipt are visible",
        falseDescription = "Blurry photo, blank frame, or not a receipt",
        threshold = 0.8f,
    )
    scoreQuestion(
        id = "capture_clarity",
        question = "How legible is the text on this receipt?",
    ) {
        level("Unreadable: blurred, cut off, or too dark to parse")
        level("Partial: some amounts visible, key fields unclear")
        level("Crisp: merchant, date, and total are sharp")
    }
    choiceQuestion(
        id = "expense_category",
        question = "Which expense category best matches this receipt?",
    ) {
        option("meals", "Restaurants, coffee shops, or groceries")
        option("travel", "Flights, transit, hotels, or mileage")
        option("supplies", "Office gear, hardware, or software")
        option("other", "None of the above or unclear")
    }
}

val response = decisionMaker.decide(request)
val isReceipt = response.booleanResult("is_valid_receipt")?.value == true
val clarity = response.scoreResult("capture_clarity")
val category = response.choiceResult("expense_category")
```

Use the confidence values to decide whether to accept the result, prompt a retake, or fall back to the cloud Gemini Decisions API. The SDK automatically scales images so the shorter edge is at most 768 px.

![Hand holding a smartphone displaying AI application icons](https://images.unsplash.com/photo-1746286720984-72f386e1872e?auto=format&fit=crop&w=800&q=80)

## Try the Decision Lab demos

Google AI Edge Gallery includes a Decision Lab experience that runs the same API locally. Install the app on a supported Gemini Nano 4 device, open Decision Lab, and select Gemma 4 E2B (Gemini Nano via AICore).

Photo Check evaluates a multi-rule portrait checklist on live camera frames and auto-captures when every rule passes. AI Dino Run scores Jump, Duck, Sprint, and Wait actions in a single pass fast enough for interactive gameplay. Both demos keep data on the device.

## Runtime constraints and production tips

The API currently runs only while the app is in the foreground. Handle `GenAiException` cases such as `NOT_AVAILABLE`, `BUSY`, `REQUEST_TOO_LARGE`, and `NOT_SUPPORTED`. On unsupported devices, fall back to simple rules or the cloud Decisions API.

Warm up the client during screen setup to reduce first-call latency. Close the client when the activity or ViewModel is destroyed. Combine decisions with the Prompt API for open-ended generation or the Agent API for multi-step tool use. See our guide on [adding on-device speech recognition with ML Kit GenAI](/blog/add-on-device-speech-recognition-ml-kit-genai/) for another AICore-powered feature.

## Conclusion

The ML Kit GenAI Decisions API gives Android apps fast, calibrated answers for bounded questions without the cost of text generation. Start with a single boolean gate, then expand to multi-question image checks for camera validation or local routing. Check device support, handle download status, and escalate low-confidence results to the cloud when needed.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/O6499i4TFYA"
    title="Gemma 4 and the AI Edge Gallery: On-Device AI Gets an Upgrade"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- [Fast, trusted calibrated on-device decisions with the new ML Kit Decisions API](https://developer.android.com/blog/posts/fast-calibrated-on-device-decisions-ml-kit-decisions-api)
- [ML Kit GenAI Decisions API documentation](https://developers.google.com/ml-kit/genai/decision/android)
- [On-device structured decisions in Google AI Edge Gallery](https://developers.googleblog.com/on-device-structured-decisions-in-google-ai-edge-gallery/)
- [ML Kit GenAI quickstart samples](https://github.com/googlesamples/mlkit/tree/master/android/genai)
