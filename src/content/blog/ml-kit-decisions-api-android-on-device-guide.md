---
title: "How to Use ML Kit Decisions API for Fast On-Device Choices"
description: "Step-by-step guide to the ML Kit Decisions API alpha on Android with Gemini Nano 4 for boolean, choice, and score decisions on text and images."
pubDate: 2026-12-20T14:00:00
heroImage: "https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "ai-tools", "tutorials", "how-to", "gemini", "developer"]
noindex: false
---

Android apps often need a quick yes-or-no answer, a category pick, or a score. Full language model generation is slower and uses more battery than necessary for these tasks. The ML Kit Decisions API (alpha) solves this by scoring text and images in a single forward pass on-device with Gemini Nano 4.

This guide shows how to add the dependency, check device support, ask single or multiple questions, and handle image inputs. All patterns come from the official Android Developers documentation and blog post.

![Android smartphone displaying a mobile application interface](https://images.unsplash.com/photo-1551650975-87deedd944c3?auto=format&fit=crop&w=800&q=80)

## What the ML Kit Decisions API Does

The API (`com.google.mlkit:genai-decision:1.0.0-alpha1`) runs on Gemini Nano 4 via Android AICore. It returns calibrated probabilities instead of free-form text. Three question types exist:

- BooleanQuestion: true or false with an optional threshold.
- ChoiceQuestion: pick one option from 2 to 26 labels.
- ScoreQuestion: rate on an ordered scale of 2 to 10 levels.

Every result includes probabilities and a confidence score from 0.0 (even tie) to 1.0 (one answer holds all probability). The model processes the input once, even for multiple questions. Model weights stay outside your APK. Inference stays on-device after the first download.

Support is limited to devices with Gemini Nano 4. Calls must run while the app is in the foreground. The alpha has no SLA and may change.

For related on-device image generation, see our guide to [adding Gemini Nano Banana 3 with Firebase AI Logic](/blog/add-gemini-nano-banana-3-android-firebase-ai-logic/).

## Add the Dependency and Set Requirements

In your module-level `build.gradle.kts`, set `minSdk` to 26 or higher and add the library:

```kotlin
android {
    defaultConfig {
        minSdk = 26
    }
}

dependencies {
    implementation("com.google.mlkit:genai-decision:1.0.0-alpha1")
}
```

Ensure `google()` and `mavenCentral()` are available in your project repositories. Update Android AICore from the Play Store on the test device. The device must be online for the first model download.

## Prepare the Client and Check Status

Create a `DecisionMaker` and handle the four possible statuses before the first call:

```kotlin
import com.google.mlkit.genai.common.FeatureStatus
import com.google.mlkit.genai.decision.DecisionMaking

val decisionMaker = DecisionMaking.getClient()

suspend fun prepareModel(): Boolean {
    when (decisionMaker.checkStatus()) {
        FeatureStatus.AVAILABLE -> Unit
        FeatureStatus.DOWNLOADABLE, FeatureStatus.DOWNLOADING -> {
            decisionMaker.download().collect { /* log progress */ }
        }
        else -> return false // UNAVAILABLE
    }
    decisionMaker.warmup() // optional, reduces first-call latency
    return true
}
```

Close the client when the activity or ViewModel is destroyed. Catch `GenAiException` on all decide calls.

## Ask a Single Boolean Question

The simplest path uses the convenience overload. Supply the text state and a `BooleanQuestion`:

```kotlin
val urgent = decisionMaker.decide(
    state = messageText,
    question = BooleanQuestion(
        id = "is_urgent",
        question = "Does this message need a reply today?",
        threshold = 0.85f
    )
)
if (urgent.value) showPriorityBadge()
```

The `value` is true only when the probability meets or exceeds the threshold (default 0.5). Use confidence to decide whether to act or escalate.

## Ask Multiple Questions About the Same State

Bundle questions in one request so the input is processed once:

```kotlin
val response = decisionMaker.decide(
    decisionRequest(state = messageText) {
        booleanQuestion("needs_reply", "The sender expects a reply.")
        choiceQuestion("topic", "What is the message about?") {
            option("scheduling", "Meeting time change")
            option("payment", "Bills or refunds")
            option("social", "Casual chat")
            option("none", "None of the above")
        }
        scoreQuestion("sentiment", "How positive is the message?") {
            level("Negative")
            level("Neutral")
            level("Positive")
        }
    }
)

val topic = response.choiceResult("topic")
if (topic != null && topic.confidence >= 0.5f) {
    when (topic.selectedLabel) {
        "scheduling" -> offerAddToCalendar()
        else -> Unit
    }
}
```

Low confidence means the model is unsure. Skip the action or fall back to a rule or the cloud Gemini Decisions API.

![Developer working on a laptop with code visible on screen](https://images.unsplash.com/photo-1486312338219-ce68d2c6f44d?auto=format&fit=crop&w=800&q=80)

## Use an Image as Input

Pass a `Bitmap` via `ImagePart`. The SDK downsizes images so the shorter edge is at most 768 px. You own the Bitmap lifecycle.

```kotlin
val request = decisionRequest(
    Content(ImagePart(receiptBitmap), TextPart(userNote))
) {
    booleanQuestion(
        id = "is_valid_receipt",
        question = "Does this image show a readable purchase receipt?",
        trueDescription = "Merchant, date, or line items visible",
        falseDescription = "Blurry or not a receipt",
        threshold = 0.8f
    )
    scoreQuestion("capture_clarity", "How legible is the text?") {
        level("Unreadable")
        level("Partial")
        level("Crisp")
    }
}

val response = decisionMaker.decide(request)
val isReceipt = response.booleanResult("is_valid_receipt")?.value == true
```

This pattern works well for live camera checks such as receipt validation or photo quality gates. Try the Decision Lab demos in the Google AI Edge Gallery app on a supported device to see Photo Check and AI Dino Run in action.

## Tips for Production Use

Handle all four feature statuses and common exceptions (`NOT_AVAILABLE`, `BUSY`, `REQUEST_TOO_LARGE`, `NOT_SUPPORTED`). Provide a cloud or rule-based fallback on unsupported devices.

Call `warmup()` once during screen setup if the first decide must feel instant. Keep the app in the foreground for all inference.

Thresholds and confidence scores let you trade precision for recall. Start conservative (0.8–0.85) for high-stakes gates and lower them for softer routing.

There is no batch API in the alpha. Call `decide` once per independent state and catch exceptions per call so one failure does not stop the rest.

Pair the Decisions API with the Prompt API for a gate-then-generate pattern: use a fast boolean check first, then generate open-ended text only when the gate passes.

## Conclusion

The ML Kit Decisions API gives Android apps a fast, battery-friendly way to make structured decisions on text and images without waiting for token generation. Add the alpha dependency, check status, and start with a single BooleanQuestion. Expand to multi-question requests and image inputs once the basic path works.

Test on a Gemini Nano 4 device, try the Decision Lab demos, and fall back gracefully on other hardware. The official quickstart sample on GitHub contains a complete DecisionActivity you can adapt.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/mP9QESmEDls"
    title="Gemini Nano on Android: Building with on-device gen AI"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- Android Developers Blog: Fast, trusted calibrated on-device decisions with the new ML Kit Decisions API — https://developer.android.com/blog/posts/fast-calibrated-on-device-decisions-ml-kit-decisions-api
- ML Kit GenAI Decisions API documentation — https://developers.google.com/ml-kit/genai/decision/android
- Google AI Edge Gallery on Play Store — https://play.google.com/store/apps/details?id=com.google.ai.edge.gallery
- ML Kit GenAI quickstart samples — https://github.com/googlesamples/mlkit/tree/master/android/genai
