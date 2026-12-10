---
title: "How to Try Decision Lab and Build On-Device Decisions with ML Kit"
description: "Explore Decision Lab in Google AI Edge Gallery and integrate the ML Kit GenAI Decisions API for fast on-device Boolean, Choice, and Score checks with Gemini Nano 4."
pubDate: 2026-12-10T12:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "ai-tools", "tutorials", "gemini"]
noindex: false
---

Google released the ML Kit Decisions API in Alpha on December 8, 2026. It lets apps score text and images for Boolean, Choice, or Score answers in one pass using Gemini Nano 4. No token decoding means lower latency and less battery use than generating text.

You can try the behavior today in Decision Lab inside the Google AI Edge Gallery app. Then add the same checks to your own Android app.

## Why Structured On-Device Decisions Matter

Many app flows only need a yes/no, a category, or a rating. Generating a full sentence wastes time and power. The Decisions API scores candidates directly and returns calibrated probabilities between 0.0 and 1.0 plus a confidence score.

Google reports warm single-question text decisions finish in under several hundred milliseconds on most Gemini Nano 4 devices. That is a 3.8x to 5.5x speedup and about 50% less energy than decoding an equivalent text response.

Use it to gate cloud calls, validate camera frames, or route local intents. Fall back to the cloud Gemini Decisions API or rules when the device does not support Gemini Nano 4.

![Smartphone showing an app interface on a desk](https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?auto=format&fit=crop&w=800&q=80)

## Try Decision Lab in Google AI Edge Gallery

Install Google AI Edge Gallery from the Play Store on a device that supports Gemini Nano 4. Open Decision Lab and select Gemma 4 E2B (Gemini Nano via AICore).

Two demos run entirely on-device:

**Photo Check** evaluates live camera frames against a checklist. It scores rules such as head framing, eyes open, frontal pose, no glasses, uncovered face, and distance. When every rule passes and stability guards clear, it auto-captures. You can add custom natural-language Yes/No, Choice, or Score rules.

**AI Dino Run** scores four actions (Jump, Duck, Sprint, Wait) from text state or live vision frames. It runs at interactive speeds so the game stays responsive. Switch between text and vision modes and inspect the JSON request plus probability breakdown.

Both demos use the same ML Kit Decisions API path you will call from your app. They show single-pass scoring without leaving the device.

## Add the ML Kit Decisions API to Your App

Set minSdk to 26. Add the dependency:

```
implementation("com.google.mlkit:genai-decision:1.0.0-alpha1")
```

Create a client and check status at runtime. The first call may download the model via Android AICore.

```
val decisionMaker = DecisionMaking.getClient()

when (decisionMaker.checkStatus()) {
    FeatureStatus.UNAVAILABLE -> { /* fall back */ }
    FeatureStatus.DOWNLOADABLE, FeatureStatus.DOWNLOADING ->
        decisionMaker.download().collect()
    FeatureStatus.AVAILABLE -> Unit
}
decisionMaker.warmup()
```

Close the client when the activity or ViewModel is destroyed.

### Single Boolean Question

For a quick gate:

```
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

The threshold controls how high the probability must be before the result is true.

### Multimodal Multi-Question Request

Bundle text and images. One forward pass answers several questions.

```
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

Use the confidence score to decide whether to trust the result or escalate. Google notes the API currently runs only in the foreground.

![Close-up of a smartphone camera lens](https://images.unsplash.com/photo-1556656793-08538906a9f8?auto=format&fit=crop&w=800&q=80)

## Practical Tips

- Pre-scale camera frames. The SDK downsizes images so the shorter edge is at most 768 px.
- Call warmup() during screen setup so the first decide() is faster.
- Handle FeatureStatus and GenAiException. Unsupported devices return UNAVAILABLE.
- Pair with the Prompt API for open-ended generation and the Agentic API for multi-step tool use.
- For testing without quotas, follow the AICore Developer Preview guide.

See the official quickstart in the ML Kit GenAI samples repository for a full DecisionActivity example.

Related reading: our guide to [adding on-device decisions with ML Kit GenAI](/blog/add-on-device-decisions-ml-kit-genai/).

## Watch the Context

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/ekS4_gV6Ojc"
    title="Inside Gemini Nano and Gemma 4 powering on-device intelligence"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Decision Lab lets you experience single-pass on-device scoring before writing code. The ML Kit Decisions API then gives the same Boolean, Choice, and Score primitives inside your app, powered by Gemini Nano 4 through Android AICore. Model weights stay out of the APK.

Start with a simple urgency gate or receipt validator. Measure latency and battery on your target devices. Escalate low-confidence cases to the cloud only when needed. The Alpha is available now for devices that support Gemini Nano 4.

## Sources

- [Fast, trusted calibrated on-device decisions with the new ML Kit Decisions API](https://developer.android.com/blog/posts/fast-calibrated-on-device-decisions-ml-kit-decisions-api) — Android Developers Blog, December 8, 2026
- [GenAI Decisions API](https://developers.google.com/ml-kit/genai/decision/android) — Google for Developers
- [On-device structured decisions in Google AI Edge Gallery](https://developers.googleblog.com/on-device-structured-decisions-in-google-ai-edge-gallery/) — Google Developers Blog, December 8, 2026
- [Google AI Edge Gallery on Play Store](https://play.google.com/store/apps/details?id=com.google.ai.edge.gallery)
