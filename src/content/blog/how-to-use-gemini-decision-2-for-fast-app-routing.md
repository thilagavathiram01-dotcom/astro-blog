---
title: "How to Use Gemini Decision 2 for Fast App Routing"
description: "Practical steps to call the Gemini Decisions API with Decision 2 for yes/no, choice, and scoring questions. Includes Kotlin examples for Android routing."
pubDate: 2027-01-02T09:00:00
heroImage: "https://images.unsplash.com/photo-1750365919878-2735d30fa3d8?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "android", "tutorials", "gemini"]
noindex: false
---

Android apps need fast answers to closed questions: route this ticket, is the photo valid, score the urgency. Generative models write long text. Gemini Decision 2 scores fixed options in one pass and returns calibrated probabilities.

The Decisions API evaluates up to 1,000 independent questions against one shared input. Latency lands between 120 and 170 ms. You pay $0.10 per million input tokens and nothing for output. The model is `gemini-decision-2`. It accepts text, images, audio, video, and PDFs up to 256K tokens.

![AI chip concept in a lightbulb](https://images.unsplash.com/photo-1750365919878-2735d30fa3d8?auto=format&fit=crop&w=800&q=80)

## Why Decision 2 fits Android routing

Generative calls cost output tokens and can drift. Decision models do not generate text. They return a probability for each allowed option. You set a confidence threshold in your app and escalate low-confidence cases to a human or a full Gemini model.

Google reports Decision 2 ties for the top score of 79 on the Artificial Analysis Decision Index. It improves on long-context checks, visual grounding, and tool selection over Decision 1. YouTube uses similar scoring for content quality. Shopping teams use it to prefer better offers.

For Android, common patterns include:

- Intent routing for in-app support chats
- Photo or screenshot validation before an upload
- Policy checks on user text before it hits a cloud model
- Urgency scoring for notifications

The API lives on the Gemini Developer API (`v1beta`) and is available through Google AI Studio. An on-device path exists via ML Kit GenAI Decisions, but the cloud Decisions API handles multimodal inputs that stay off the device.

## Watch the official walkthrough

<div class="video-embed">
<iframe src="https://www.youtube.com/embed/UEAH--23bSs" title="Multimodal snap decisions with Gemini Decision 2" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen loading="lazy"></iframe>
</div>

## Three question types

Every request sends one shared `input` and a map of named questions. Three types exist:

- **noul**: yes/no. Returns a probability the statement is true.
- **choice**: mutually exclusive options. Returns the winner plus probabilities for every option.
- **score**: ordered rubric. Returns an expected level and confidence.

You can mix all three in one call. The shared input is billed once.

## Call the API from Android with Kotlin

Use the Google GenAI SDK or a simple OkHttp call. The example below uses OkHttp for a clear REST shape. Add the dependency and create an API key in Google AI Studio.

### 1. Add the dependency

In `app/build.gradle.kts`:

```kotlin
implementation("com.squareup.okhttp3:okhttp:4.12.0")
implementation("org.json:json:20240303")
```

### 2. Build the request

```kotlin
suspend fun decideSupportTicket(ticketText: String): DecisionResult {
    val client = OkHttpClient()
    val json = JSONObject().apply {
        put("model", "gemini-decision-2")
        put("input", JSONArray().put(JSONObject().apply {
            put("type", "text")
            put("text", ticketText)
        }))
        put("questions", JSONObject().apply {
            put("team", JSONObject().apply {
                put("type", "choice")
                put("instructions", "Which team should own this ticket?")
                put("criteria", JSONObject().apply {
                    put("billing", "Payment, refund, or invoice issue")
                    put("shipping", "Delivery, tracking, or address")
                    put("tech", "Bug, crash, or feature request")
                    put("other", "Everything else")
                })
            })
            put("refund", JSONObject().apply {
                put("type", "noul")
                put("instructions", "Does the customer request a refund?")
            })
            put("urgency", JSONObject().apply {
                put("type", "score")
                put("instructions", "How urgent is this ticket?")
                put("criteria", JSONArray().apply {
                    put("Low - can wait")
                    put("Normal")
                    put("High - same day")
                })
            })
        })
    }

    val request = Request.Builder()
        .url("https://generativelanguage.googleapis.com/v1beta/decisions")
        .addHeader("x-goog-api-key", BuildConfig.GEMINI_API_KEY)
        .post(json.toString().toRequestBody("application/json".toMediaType()))
        .build()

    client.newCall(request).execute().use { response ->
        if (!response.isSuccessful) error("API error ${response.code}")
        val body = response.body!!.string()
        return parseDecision(JSONObject(body))
    }
}
```

Parse the answers map. Each key matches your question name. Check `.confidence` before you act. A threshold of 0.75 works for many routing cases. Below that, fall back to a human or a generative model.

### 3. Route in your UI

Call the function from a ViewModel coroutine. Show a progress indicator. On success, update the ticket status or open the right screen. Log the confidence so you can tune thresholds later.

For images, replace the text block with an image block that holds a base64 string or a public URL. The same call works for screenshots from CameraX or the Photo Picker.

## Practical tips

Keep the shared input small when latency matters. A short ticket plus three questions stays well under 120 ms in most regions. Do not put secrets or full chat histories in the prompt if you can summarize them first.

Calibrated probabilities let you set hard rules. Route only when confidence exceeds 0.8. Otherwise escalate. This reduces bad handoffs compared with parsing free-form text.

Test with the Decisions API Playground in Google AI Studio before you ship. Update the model name to `gemini-decision-2` if you started with Decision 1. Follow the migration notes for any calibration shifts.

If you already expose tools via AppFunctions, Decision 2 can decide which tool to call before you invoke the agent. See the existing guide on [adding AppFunctions to an Android app](/blog/add-appfunctions-to-android-app/).

![Smartphone showing AI assistant options](https://images.unsplash.com/photo-1762330467572-5199bc772a20?auto=format&fit=crop&w=800&q=80)

## Limits to plan for

The endpoint is preview. Expect occasional changes to the request schema. Output tokens are always zero, so you cannot ask it to explain itself. Multimodal files must stay within the published size limits (roughly 100 MB inline for most types). App Check is required for production Firebase AI Logic calls after the November 2026 deadline; the raw Gemini API key path still needs your own auth layer.

On-device Decisions via ML Kit GenAI cover simpler text cases without a network round-trip. Use the cloud Decisions API when the input is a photo, audio clip, or long document.

## Conclusion

Gemini Decision 2 turns closed questions into a single fast call. You send one input and many scored questions. You get calibrated probabilities you can threshold in your Android code. Start with a three-question support router. Measure confidence on real tickets. Expand to photo checks or policy gates once the thresholds hold.

The same pattern works for any Android app that needs a quick, auditable decision before it spends a more expensive generative call.

## Sources

- [Gemini Decision 2 announcement](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) — Google Blog, 15 December 2026
- [Decisions API overview](https://docs.cloud.google.com/gemini/platform/models/capabilities/decisions) — Google Cloud documentation
- [Evaluate structured decisions](https://docs.cloud.google.com/gemini/platform/models/capabilities/decisions/developer-guide) — Google Cloud documentation
- [Gemini Decisions API launch](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/) — Google Blog, 11 November 2026
