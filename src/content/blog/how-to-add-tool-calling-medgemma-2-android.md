---
title: "How to Add Tool Calling to MedGemma 2 on Android"
description: "Step-by-step guide to implement native tool calling with MedGemma 2 E4B on Android using LiteRT-LM for offline health AI apps and structured clinical workflows."
pubDate: 2026-12-07T12:30:00
heroImage: "https://images.unsplash.com/photo-1758691462848-31a39258dbd8?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "android", "tutorials", "developer", "ai"]
noindex: false
---

Google released MedGemma 2 on December 3, 2026 as its most advanced open model for health AI developers. Built on Gemma 4, it adds native tool calling so apps can query patient records, run clinical calculations, and cite guidelines while staying fully offline on a phone.

This matters for point-of-care tools. Clinicians can retrieve history or evaluate scores without cloud round-trips or sharing sensitive data. The E4B variant fits on devices like the Pixel 11 Pro or Galaxy S26 with a mixed-precision 4/8-bit LiteRT-LM checkpoint that uses roughly 4–5 GB of active RAM.

If you already set up the base model, see our guide to [running MedGemma 2 locally for health AI development](/blog/how-to-run-medgemma-2-locally-for-health-ai-development/). This tutorial focuses on the tool-calling path on Android.

![Doctor reviewing patient data on a laptop with a stethoscope nearby](https://images.unsplash.com/photo-1778918006429-9212a04d2177?auto=format&fit=crop&w=800&q=80)

## What tool calling enables

MedGemma 2 recognizes when it needs extra information, calls a developer-defined function, and folds the result into its answer. Official examples cover FHIR or SQL record retrieval, Python code generation for clinical scores, and grounding against local guideline PDFs with citations.

Thinking mode must be enabled for tool calls. The model produces a bounded reasoning trace before emitting the structured function call. You control the token budget so the phone stays responsive.

LiteRT-LM handles the rest: it registers your Kotlin tools, executes them automatically by default, and returns the result to the model for the final response.

## Prerequisites

- Android device or emulator with 12 GB+ total RAM (Pixel 11 Pro or Galaxy S26 recommended)
- Android Studio with Kotlin support
- LiteRT-LM 0.20.1 or newer
- Accepted Health AI Developer Foundations terms on the Hugging Face LiteRT-LM model page
- Downloaded `medgemma-2-e4b-it.litertlm` checkpoint (about 4.69 GB)

Accept the terms and download the model from the litert-community/medgemma-2-e4b-it-litert-lm repository. Place the file in your app’s files directory or assets.

## Set up the LiteRT-LM engine on Android

Add the LiteRT-LM Android dependency and configure the engine for the quantized checkpoint. Use the GPU backend for text and vision; keep audio on CPU for the pre-converted bundle.

```kotlin
val engineConfig = EngineConfig(
    modelPath = "${context.filesDir.path}/medgemma-2-e4b-it.litertlm",
    backend = Backend.GPU(),
    visionBackend = Backend.GPU(),
    audioBackend = Backend.CPU(),
    maxNumTokens = 8192,
    cacheDir = context.cacheDir.path,
)
```

Initialize the engine and create a conversation. Set thinking mode on and supply a token budget so the model can reason before calling tools.

## Define and register tools

Create a ToolSet class. Annotate methods with `@Tool` and parameters with `@ToolParam`. Return a Map or data class that the model can read.

```kotlin
class ClinicalToolSet : ToolSet {
    @Tool(description = "Retrieve a simplified patient history summary by ID")
    fun getPatientSummary(
        @ToolParam(description = "Patient identifier") patientId: String
    ): Map<String, String> {
        // Replace with your local FHIR or database lookup
        return mapOf(
            "summary" to "Patient has documented hypertension. Last BP 138/86. No recent labs.",
            "source" to "local_ehr"
        )
    }
}
```

Register the tool when you create the conversation:

```kotlin
val toolConfig = ConversationConfig(
    systemInstruction = Contents.of(
        "You are a clinical assistant. Use tools to fetch records or calculate scores. Cite sources."
    ),
    tools = listOf(tool(ClinicalToolSet())),
    thinkingConfig = ThinkingConfig(
        enableThinking = true,
        thinkingTokenBudget = 4096
    )
)
```

By default LiteRT-LM executes the tool automatically and feeds the result back. Set `automaticToolCalling = false` if you need to inspect or modify the call first.

## Run a tool-enabled prompt

Send a message that requires external data. The model will reason, call the tool, and produce a grounded answer.

```kotlin
Engine(engineConfig).use { engine ->
    engine.initialize()
    engine.createConversation(toolConfig).use { conversation ->
        val response = conversation.sendMessage(
            "What is the latest blood pressure for patient P12345 and does it meet target?"
        )
        // Process response content
    }
}
```

Test with synthetic or de-identified data only. Never send real patient identifiers until your app has proper access controls and validation.

## Tips for production health apps

- Keep tools single-turn and deterministic. Validate every return value before the model sees it.
- Use local guideline PDFs with EmbeddingGemma 2 for RAG so the model can cite passages.
- Cap thinking tokens and context length (start at 8192) to protect battery and memory on mid-range phones.
- Log tool calls and responses for audit. Health workflows require clear provenance.
- Fine-tune the E4B checkpoint on your institutional data, then export a new .litertlm bundle if base performance is insufficient.
- Always keep a clinician in the loop. MedGemma 2 is a development foundation, not a medical device.

![Developer testing a mobile health app on an Android phone](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Conclusion

Tool calling turns MedGemma 2 from a question-answer model into a practical offline assistant that can pull records, compute scores, and ground answers in local guidelines. The E4B LiteRT-LM path puts that capability on modern Android phones without a network connection.

Start with the official LiteRT-LM Android examples and the HAI-DEF Cookbook recipes for FHIR and guideline retrieval. Pair this with our local-run guide if you still need to get the base checkpoint running.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/aZBP6Ay8YX4"
    title="Introducing MedGemma 2"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- Google Blog: Introducing MedGemma 2
- Google for Developers: Get started with MedGemma 2
- Google AI Edge: MedGemma 2 on LiteRT-LM
- Google AI Edge: LiteRT-LM Android tool calling
