---
title: "Gemini Decision 2: Fast Multimodal Scoring Guide"
description: "Step-by-step guide to Gemini Decision 2 and the Decisions API. Score text, images, audio, video, and PDFs with zero output tokens in one pass."
pubDate: 2027-01-01T10:00:00
heroImage: "https://images.unsplash.com/photo-1677442136019-21780ecad995?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to"]
noindex: false
---

Most generative models write answers token by token. Gemini Decision 2 skips the writing. It reads your input once and returns calibrated probability scores for yes/no, multiple-choice, and rubric questions in a single forward pass.

Google released Gemini Decision 2 on 15 December 2026. It scores 79 on the Artificial Analysis Decision Index, a 13-point gain over Gemini Decision 1, and delivers end-to-end latency of 120-170 ms. Pricing stays at $0.10 per million input tokens with $0 for output tokens. The model works on text, images, audio, video, and PDFs up to 262,144 tokens.

You can ask up to 1,000 independent questions against one shared input. The shared input is billed once per request. This makes the Decisions API useful for routing, policy checks, content scoring, and agent tool selection without paying for generated text.

![Abstract visualization of artificial intelligence neural networks](https://images.unsplash.com/photo-1620712943543-bcc4688e7485?auto=format&fit=crop&w=800&q=80)

## Why Use a Decision Model Instead of a Generative One

Generative models excel at open-ended responses. When your code needs a branch, a score, or a classification, generating and then parsing text adds latency and failure points.

A decision model evaluates fixed questions and returns numbers you can act on directly. Gemini Decision 2 supports three question types:

- **noul** (yes/no): Returns a probability from 0 to 1 and a confidence score. Decision 2 covers the full range, unlike the narrower band in Decision 1.
- **choice**: Selects one option from 2 to 255 candidates and returns per-option probabilities plus confidence.
- **score**: Rates against an ordered rubric of 2 to 255 levels and returns a probability-weighted expected score, per-level probabilities, and spread-aware confidence.

Because the model generates zero output tokens, you avoid both the cost and the variability of text generation. Teams at Google already use it for YouTube content quality signals and Google Shopping offer ranking.

## Get Access and Set Up

1. Open [Google AI Studio](https://aistudio.google.com) and create an API key on the free tier.
2. Install the Google GenAI SDK: `pip install -U google-genai` (version 3.2 or later) or the equivalent for JavaScript.
3. Set the API version to v1beta when you create the client. Decision models run only on the Decisions API endpoint.

The free tier supports prototyping. Paid tiers raise rate limits. Enterprise users can try the model in public preview through Gemini for business on Google Cloud.

Existing Decision 1 users should update the model ID to `gemini-decision-2` and review the calibration migration notes in the docs, because probability ranges and confidence behavior have changed.

## Step-by-Step: Make Your First Decision Request

Create a client, pass the model, one shared input, and a map of questions.

```python
from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})

result = client.decisions.create(
    model="gemini-decision-2",
    input="Customer message: I was charged twice for my monthly subscription. Can you refund the duplicate?",
    questions={
        "is_refund_request": {
            "type": "noul",
            "instructions": "Does the message request a refund?",
        },
        "category": {
            "type": "choice",
            "instructions": "Route this message to the correct team.",
            "criteria": {
                "billing": "Payment, invoice, or charge issues.",
                "shipping": "Delivery or tracking questions.",
                "other": "Anything else.",
            },
        },
    },
)

print(result.answers["is_refund_request"].noul)
print(result.answers["category"].choice)
```

The response contains one answer per question ID. You read the probability or selected choice directly. No text parsing is required.

For multimodal input, pass a list of content blocks. The example in Google’s announcement evaluates a video for fire, format, and action intensity in one call:

```python
result = client.decisions.create(
    model="gemini-decision-2",
    input=[{
        "type": "video",
        "uri": "https://storage.googleapis.com/generativeai-downloads/videos/ForBiggerBlazes.mp4",
        "mime_type": "video/mp4",
        "resolution": "low",
    }],
    questions={
        "has_fire": {
            "type": "noul",
            "instructions": "Does the video show fire or flames?",
        },
        # additional choice and score questions
    },
)
```

You can mix text, images, audio, video, and PDFs in the same input. The model processes them in one prefill pass.

![Close-up of a digital security interface with abstract elements](https://images.unsplash.com/photo-1550751827-4bd374c3f58b?auto=format&fit=crop&w=800&q=80)

## Practical Patterns for Production

**Policy and compliance checks.** Send a long document or chat history once. Ask dozens of yes/no questions in parallel: Does it mention sensitive data? Is the tone professional? Does it violate a specific rule? High-confidence negatives can be auto-cleared; low-confidence cases go to review.

**Agent tool selection.** Before calling an expensive tool or a slower generative model, ask a choice question: which tool (or none) should run next? The low latency keeps the agent loop responsive.

**Visual and audio scoring.** Score product photos for quality, or rate call recordings for compliance, without a separate OCR or transcription step. Google’s early adopters already run quality and routing checks directly on audio and images.

**Ranking.** Present candidate documents or products as options in a choice or score question. The model returns calibrated probabilities you can sort on.

Always include a catch-all option such as “other” on choice questions so the model is not forced into a bad fit.

## Tips and Limitations

- Test thresholds on your own data. Decision 2 probabilities span the full 0–1 range, so older client-side clipping logic from Decision 1 may need adjustment.
- Prefer short, clear instructions and criteria. The model evaluates the question text along with the shared input.
- Context caching, the Batch API, and Flex/Priority inference are not supported. Repeated identical inputs are billed in full each time.
- Rate limits apply. Check the current free and paid tier numbers in the AI Studio documentation before scaling.
- For agent workflows that need open-ended reasoning after a decision, pair Decision 2 with a generative Gemini model. See our guide on [agentic Gemini Live](/blog/agentic-gemini-live-android-ios-guide/) for complementary patterns.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/UEAH--23bSs"
    title="Multimodal snap decisions with Gemini Decision 2"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Decision 2 gives developers a fast, low-cost way to turn multimodal inputs into actionable scores. One shared input, up to a thousand questions, zero output tokens, and 120-170 ms latency make it practical for routing, filtering, and grading at scale.

Start in the Decisions API Playground inside Google AI Studio, export the code, and wire the probabilities into your existing logic. The same endpoint that powers internal Google systems for recommendations and shopping is available to you today.

## Sources

- Gemini Decision 2: A frontier decision model — Google Blog, 15 December 2026: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/
- Gemini Decisions API documentation — Google AI Studio: https://aistudio.google.com/docs/decisions-api
- Gemini Decision 2 model card — Google AI Studio: https://aistudio.google.com/docs/models/gemini-decision-2
- Getting started with the Gemini Decisions API — Google AI Studio: https://aistudio.google.com/learn/getting-started-with-gemini-decisions-api
- Multimodal snap decisions with Gemini Decision 2 — Google for Developers, YouTube: https://www.youtube.com/watch?v=UEAH--23bSs
