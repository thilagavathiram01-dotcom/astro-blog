---
title: "How to Use ML Kit Decisions API for Fast On-Device Checks"
description: "Add the ML Kit Decisions API (Alpha) to run fast calibrated yes/no, choice, and score checks on Gemini Nano 4 without decoding text."
pubDate: 2026-12-15T11:30:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "ai-tools", "gemini"]
noindex: false
---

Your Android app often needs a simple answer: is this message urgent, does the photo look like a receipt, or which category fits best. Waiting for a full language model to generate text wastes battery and time when a calibrated probability is enough.

Google released the ML Kit Decisions API in Alpha on December 8, 2026. It runs on Gemini Nano 4 (built on Gemma 4) through Android AICore. The API scores text or images in a single forward pass without autoregressive decoding. Warm single-question text decisions finish in under several hundred milliseconds on most supported devices, with a 3.8x to 5.5x speedup and roughly 50% lower energy use versus decoding an equivalent response.

This guide shows how to add the dependency, prepare the model, ask boolean, choice, and score questions, and handle multimodal input. It follows the official Android Developers Blog announcement and the ML Kit Decisions API reference.

## Why Use Decisions Instead of Generation

Decoding tokens is the expensive part of on-device inference. Decisions skips it and returns structured results with calibrated probabilities (0.0 to 1.0) plus a confidence score that measures how decisive the answer is (0.0 for a tie, 1.0 when one option holds all probability).

Use it for:

- Gating cloud calls so you only pay for a full Prompt API generation when needed
- Validating camera frames for receipt legibility or ID framing
- Routing local intents or categories offline

When confidence is low or the input is video or a PDF, escalate to the cloud Gemini Decisions API. For open-ended generation or extraction, stay with the ML Kit Prompt API. See our earlier guide on [Gemini Nano 4 and the ML Kit Prompt API](/blog/gemini-nano-4-ml-kit-prompt-api/) for the generation path.

![Android phone showing a coding app on a desk](https://images.unsplash.com/photo-1551650975-87deedd944c3?auto=format&fit=crop&w=800&q=80)

## Set Up the Project

The API requires minSdk 26 or higher and a device that supports Gemini Nano 4. Call `checkStatus()` at runtime because support is not universal. The first use needs a network connection so AICore can download the decision model; after that everything runs offline.

Add the dependency in your module-level `build.gradle.kts`:

```kotlin
dependencies {
    implementation("com.google.mlkit:genai-decision:1.0.0-alpha1")
    // Optional if you gate then generate
    implementation("com.google.mlkit:genai-prompt:1.0.0")
}
```

Set `minSdk = 26` in the same file. Ensure `google()` and `mavenCentral()` are available in your project repositories.

Update Android AICore from the Play Store on the test device so the latest model configuration is present.

## Prepare the Client and Model

Create a `DecisionMaker` and check status. Download if needed, then optionally warm up so the first real call is faster.

```kotlin
import com.google.mlkit.genai.common.FeatureStatus
import com.google.mlkit.genai.decision.DecisionMaker
import com.google.mlkit.genai.decision.DecisionMaking

val decisionMaker: DecisionMaker = DecisionMaking.getClient()

suspend fun prepareModel(): Boolean {
    when (decisionMaker.checkStatus()) {
        FeatureStatus.AVAILABLE -> Unit
        FeatureStatus.DOWNLOADABLE, FeatureStatus.DOWNLOADING -> {
            decisionMaker.download().collect { status ->
                // Log progress or update UI
            }
        }
        else -> return false // UNAVAILABLE
    }
    decisionMaker.warmup() // Optional
    return true
}
```

Close the client in `onDestroy` or `onCleared` with `decisionMaker.close()`. The API currently runs only while your app is in the foreground.

## Ask a Single Boolean Question

The simplest path is the convenience overload that takes state text and one question. It returns the typed result directly.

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

`threshold` defaults to 0.5. Raise it to demand higher probability before treating the answer as true. Optional `trueDescription` and `falseDescription` fields give the model clearer boundaries.

## Choice and Score Questions

ChoiceQuestion covers 2–26 mutually exclusive options. ScoreQuestion uses an ordered scale of 2–10 levels.

```kotlin
val category = decisionMaker.decide(
    state = receiptNote,
    question = ChoiceQuestion(
        id = "expense_category",
        question = "Which expense category best matches this receipt?",
        options = listOf(
            ChoiceQuestion.Option("meals", "Restaurants, coffee shops, or groceries"),
            ChoiceQuestion.Option("travel", "Flights, transit, hotels, or mileage"),
            ChoiceQuestion.Option("supplies", "Office gear, hardware, or software"),
            ChoiceQuestion.Option("other", "None of the above or unclear"),
        ),
    ),
)

val clarity = decisionMaker.decide(
    state = receiptNote,
    question = ScoreQuestion(
        id = "capture_clarity",
        question = "How legible is the text on this receipt?",
        levels = listOf(
            ScoreQuestion.Level("Unreadable: blurred, cut off, or too dark"),
            ScoreQuestion.Level("Partial: some amounts visible, key fields unclear"),
            ScoreQuestion.Level("Crisp: merchant, date, and total are sharp"),
        ),
    ),
)
```

Always include an explicit “other” or “none” option for open-world inputs so the model does not force a bad match. Check `confidence` before acting; low confidence means escalate or ask the user.

![Close-up of a circuit board representing on-device processing](https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=800&q=80)

## Multiple Questions and Multimodal State

Bundle several questions about the same state into one `DecisionRequest`. The state is processed once, which is faster and more efficient. The state can be a `Content` containing `TextPart` and `ImagePart` objects. Images are automatically downscaled so the shorter edge is at most 768 px.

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

There is no batch API in the Alpha release. Call `decide` once per independent state and catch `GenAiException` on each call so one failure does not stop the others.

## Gate-Then-Generate Pattern

Use Decisions as a cheap first filter, then call the Prompt API only when the gate passes. Both APIs must run in the foreground because AICore blocks background use.

```kotlin
suspend fun maybeDraftReply(incomingMessage: String, generativeModel: GenerativeModel): String? {
    val gate = decisionMaker.decide(
        state = incomingMessage,
        question = BooleanQuestion(
            id = "is_reply_worthy",
            question = "The sender is expecting a reply.",
            threshold = 0.75f,
        ),
    )
    if (!gate.value) return null
    // Only now call generativeModel.generateContent(...)
    return "drafted reply"
}
```

## Runtime Constraints and Error Handling

- Foreground only for the current Alpha.
- Catch `GenAiException` and handle `NOT_AVAILABLE`, `BUSY`, `REQUEST_TOO_LARGE`, and `NOT_SUPPORTED`.
- Fall back to rules or the cloud Gemini Decisions API on unsupported devices.
- Pre-scale large camera frames if you want tighter control; the SDK already downsizes to 768 px on the shorter edge.

Test with Decision Lab inside the Google AI Edge Gallery app on a Gemini Nano 4 device. It demonstrates Photo Check (multi-rule live camera compliance) and AI Dino Run (real-time action scoring) with zero code.

## Tips for Production

- Warm the model during screen setup so the first user-facing call is snappy.
- Raise thresholds for high-stakes decisions (scam detection, payment routing) and lower them for soft UI hints.
- Always expose confidence to your own logic so ambiguous cases escalate instead of guessing.
- Monitor download progress on first launch and keep the device online until status becomes AVAILABLE.
- Combine with the Prompt API or Agentic Workflows only after the decision gate passes.

The Decisions API is still Alpha, so expect possible breaking changes and no SLA. Start with a single boolean gate, measure latency on your target devices, then expand to multi-question multimodal requests.

## Sources

- [Fast, trusted calibrated on-device decisions with the new ML Kit Decisions API](https://developer.android.com/blog/posts/fast-calibrated-on-device-decisions-ml-kit-decisions-api) — Android Developers Blog, December 8, 2026
- [GenAI Decisions API](https://developers.google.com/ml-kit/genai/decision/android) — Google for Developers
- [Overview of the ML Kit GenAI APIs](https://developers.google.com/ml-kit/genai)
- [Gemini Nano documentation](https://developer.android.com/ai/gemini-nano)

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/mP9QESmEDls"
    title="Gemini Nano on Android: Building with on-device gen AI"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
